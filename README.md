# argocd-demo

Bir .NET API'yi GitOps ile k3s cluster'ına deploy eden deneme reposu.

- **GitHub Actions** image'ı build edip GHCR'ye gönderir, `manifests/deployment.yaml`'daki
  image etiketini güncelleyip repoya commit'ler. Cluster'a dokunmaz.
- **Argo CD** (cluster içinde) bu repoyu izler ve cluster'ı `manifests/` klasöründeki hale getirir.

```text
git push ──► Actions: build + push ──► ghcr.io/gizemorak/argocd-demo:sha-xxxxxxx
                 │
                 └─► deployment.yaml etiketi güncellenir, commit'lenir
                                       │
                 Argo CD (~3 dk'da bir) ◄┘  ──►  namespace week7: 3 pod
```

## Klasör yapısı

```text
.github/workflows/deploy.yml   # CI: build, push, etiketi commit'le
Week7.API/                     # .NET 10 API ve Dockerfile
manifests/                     # Argo CD'nin izlediği klasör
├── deployment.yaml
├── service.yaml
├── gateway.yaml               # week7.kiteloomstudio.com, port 8000 (Traefik)
└── httproute.yaml             # / → week7-api:80
argocd/application.yaml        # Argo CD Application (bir kez elle uygulanır)
cluster/traefik-config.yaml    # Traefik'in Gateway API desteği + LB ayarları (bir kez elle uygulanır)
```

## Kurulum

Ön koşul: Argo CD kurulu bir k3s cluster'ı ve `kubectl` ile o cluster'a erişim.

### 1. GitHub repo ayarları

- *Settings → Actions → General → Workflow permissions*: **Read and write permissions** seçili olmalı.
  Bot etiket commit'ini bu izinle push eder.
- `main` için branch protection açmayın (ya da bota bypass izni verin), yoksa bot push edemez.

### 2. İlk image'ı oluşturun

Repoyu push edin. Workflow çalışır, image'ı gönderir ve `deployment.yaml`'ı günceller.
Bittiğinde bot commit'ini alın:

```bash
git pull
```

### 3. Image pull secret

GHCR paketleri varsayılan olarak **private** oluşturulur. Cluster'ın image'ı çekebilmesi için
`read:packages` yetkili bir PAT ile secret oluşturun:

```bash
kubectl create namespace week7
kubectl create secret docker-registry ghcr-pull-secret -n week7 \
  --docker-server=ghcr.io --docker-username=gizemorak \
  --docker-password='<read:packages yetkili PAT>'
```

> Alternatif: GitHub'da paketi (*Packages → argocd-demo → Package settings → Change visibility*)
> public yaparsanız secret'a gerek kalmaz. O zaman `deployment.yaml`'daki `imagePullSecrets` bloğunu silin.

### 4. Argo CD Application

```bash
kubectl apply -f argocd/application.yaml
kubectl -n argocd get applications   # SYNC: Synced, HEALTH: Healthy
kubectl -n week7 get pods
```

### 5. Test

```bash
kubectl -n week7 port-forward svc/week7-api 8081:80
curl http://localhost:8081/
```

### 6. Alan adıyla dışarı açma (Gateway API)

Önce Traefik'in Gateway API desteğini açın. Bu dosya cluster seviyesinde bir ayardır
(`kube-system` namespace'i), bu yüzden `manifests/` içinde değil ve Argo CD yönetmez. Bir kez elle uygulanır:

```bash
kubectl apply -f cluster/traefik-config.yaml
```

Traefik kapalıysa (hetzner-k3s varsayılanı) `cluster.yaml` içinde `addons.traefik.enabled: true` yapıp
`hetzner-k3s create --config cluster.yaml` çalıştırın. Ayrıntılar: eğitim reposu, week-6 `GatewayAPI/gateway-api.md` 1. adım.

Doğrulayın: `kubectl get gatewayclass` çıktısında `traefik` `ACCEPTED: True` görünmeli.

**Yeni load balancer gerekmez.** Traefik için açılmış LB, arkasındaki tüm Gateway'lere hizmet eder.
Traefik isteği alan adına (`Host` header'ı) göre doğru Gateway'e ayırır:

```text
                          ┌─► order.kiteloomstudio.com → week6-gateway → week6-api
Hetzner LB "traefik" :80 ─► Traefik :8000
                          └─► week7.kiteloomstudio.com → week7-gateway → week7-api
```

| Dosya | Ne yapar |
|---|---|
| `manifests/gateway.yaml` | `week7` namespace'inde Gateway: `week7.kiteloomstudio.com`, port `8000` |
| `manifests/httproute.yaml` | `/` ile başlayan tüm istekleri `week7-api:80`'e gönderir |

Dosyalar `manifests/` içinde olduğu için `kubectl apply` yapılmaz, **push edilir**, Argo CD uygular.
Bu commit `Week7.API/` değiştirmediği için workflow çalışmaz.

```bash
kubectl -n argocd get applications          # Synced / Healthy
kubectl -n week7 get gateway,httproute      # PROGRAMMED: True, ADDRESS = Traefik LB IP'si
```

DNS kaydı eklemeden test:

```bash
curl -H "Host: week7.kiteloomstudio.com" http://<traefik-LB-IP>/
```

Cloudflare'de `A` kaydı: Name `week7`, IPv4 Traefik LB IP'si, Proxy status **DNS only**. Sonra:

```bash
curl http://week7.kiteloomstudio.com/
```

> Alan adı farklıysa `gateway.yaml` ve `httproute.yaml` içindeki iki `hostname` değerini birlikte değiştirin.
> Uyuşmazlarsa route Gateway'e bağlanmaz (`attachedRoutes=0`).

## Denemeler

**Yeni sürüm:** `Week7.API/Program.cs`'teki mesajı değiştirip push edin. Workflow yeni etiketi
commit'ler, Argo CD en geç ~3 dakika içinde rolling update başlatır (arayüzden **Refresh** ile hemen).

**Self-heal:** Elle değişiklik yapın, Argo CD geri alsın:

```bash
kubectl -n week7 scale deployment week7-api --replicas=1
kubectl -n week7 get pods -w   # kısa süre içinde tekrar 3 pod
```

**Rollback:** Bot commit'ini geri alın:

```bash
git pull
git log --oneline -- manifests/deployment.yaml
git revert <bot commit'inin sha'sı>
git push
```

Revert sadece `manifests/` dosyasını değiştirdiği için workflow tekrar çalışmaz, Argo CD eski sürüme döner.

## Sorun giderme

| Belirti | Sebep / çözüm |
|---|---|
| Pod'lar `ImagePullBackOff` | Pull secret yok ya da token yanlış (3. adım), veya image henüz build edilmedi (2. adım) |
| Workflow push adımında `403` | Workflow permissions "Read and write" değil ya da `main` korumalı (1. adım) |
| Commit geldi ama cluster değişmedi | Argo CD henüz kontrol etmedi, arayüzden **Refresh** yapın |
| Push sonrası yerelde `rejected` | Bot `main`'e commit atmış. Önce `git pull --rebase`, sonra push |

## Temizlik

```bash
kubectl -n argocd delete application week7-api
kubectl delete namespace week7
```
