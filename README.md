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
├── gateway.yaml               # week7.2.31.217.125.sslip.io, port 8000 (Traefik)
└── httproute.yaml             # / → week7-api:80
argocd/application.yaml        # Argo CD Application (bir kez elle uygulanır)
cluster/traefik-config.yaml    # Traefik'in Gateway API desteği + LB ayarları (bir kez elle uygulanır)
```

## Kurulum

Ön koşul: bir k3s cluster'ı ve `kubectl` ile o cluster'a admin erişimi.

### 1. Argo CD'yi kurun

```bash
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

> `stable` her zaman son sürümü gösterir. Tekrarlanabilir bir kurulum için
> `stable` yerine belirli bir sürüm etiketi (ör. `v3.x.y`) kullanın.
> `--server-side` gerekli: Argo CD'nin CRD'leri client-side apply'ın annotation sınırını aşar.

Pod'ların hazır olmasını bekleyin:

```bash
kubectl -n argocd rollout status deployment/argocd-server
kubectl -n argocd get pods
```

#### Arayüze erişim

```bash
# İlk admin şifresi
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d; echo

# Arayüzü yerel makineye açın, sonra https://localhost:8080 (kullanıcı: admin)
kubectl -n argocd port-forward svc/argocd-server 8080:443
```

Tarayıcı self-signed sertifika uyarısı verir, bu beklenen bir durum. Giriş yaptıktan sonra şifreyi değiştirin
ve `argocd-initial-admin-secret`'ı silin.

#### Repo private ise

Argo CD repoyu okuyamazsa Application `Unknown` durumunda kalır ve "repository not found" hatası verir.
Repo erişimi ekleyin: arayüzde *Settings → Repositories*, ya da:

```bash
argocd repo add https://github.com/gizemorak/argocd-demo.git \
  --username gizemorak --password '<repo okuma yetkili PAT>'
```

### 2. GitHub repo ayarları

- *Settings → Actions → General → Workflow permissions*: **Read and write permissions** seçili olmalı.
  Bot etiket commit'ini bu izinle push eder.
- `main` için branch protection açmayın (ya da bota bypass izni verin), yoksa bot push edemez.

### 3. İlk image'ı oluşturun

Repoyu push edin. Workflow çalışır, image'ı gönderir ve `deployment.yaml`'ı günceller.
Bittiğinde bot commit'ini alın:

```bash
git pull
```

### 4. Image pull secret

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

### 5. Argo CD Application

```bash
kubectl apply -f argocd/application.yaml
kubectl -n argocd get applications   # SYNC: Synced, HEALTH: Healthy
kubectl -n week7 get pods
```

### 6. Test

```bash
kubectl -n week7 port-forward svc/week7-api 8081:80
curl http://localhost:8081/
```

### 7. Alan adıyla dışarı açma (Gateway API)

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
                          └─► week7.2.31.217.125.sslip.io → week7-gateway → week7-api
```

| Dosya | Ne yapar |
|---|---|
| `manifests/gateway.yaml` | `week7` namespace'inde Gateway: `week7.2.31.217.125.sslip.io`, port `8000` |
| `manifests/httproute.yaml` | `/` ile başlayan tüm istekleri `week7-api:80`'e gönderir |

Dosyalar `manifests/` içinde olduğu için `kubectl apply` yapılmaz, **push edilir**, Argo CD uygular.
Bu commit `Week7.API/` değiştirmediği için workflow çalışmaz.

```bash
kubectl -n argocd get applications          # Synced / Healthy
kubectl -n week7 get gateway,httproute      # PROGRAMMED: True, ADDRESS = Traefik LB IP'si
```

Alan adı olarak [sslip.io](https://sslip.io) kullanılır: adın içindeki IP'yi döndüren ücretsiz bir DNS servisidir.
`week7.2.31.217.125.sslip.io` → `2.31.217.125` (Traefik LB IP'si). DNS kaydı açmak ya da alan adı satın almak gerekmez.

```bash
curl http://week7.2.31.217.125.sslip.io/
```

Tarayıcıdan da açılabilir: http://week7.2.31.217.125.sslip.io/

> **LB IP'si değişirse** (ör. cluster yeniden kurulursa) yeni IP'yi bulun ve `gateway.yaml` ile `httproute.yaml`
> içindeki iki `hostname` değerini birlikte güncelleyin. Uyuşmazlarsa route Gateway'e bağlanmaz (`attachedRoutes=0`).
>
> ```bash
> kubectl -n kube-system get svc traefik -o jsonpath='{.status.loadBalancer.ingress[0].ip}'
> ```
>
> Kendi alan adınız olursa aynı iki değeri onunla değiştirip DNS'te Traefik LB IP'sine bir `A` kaydı açmanız yeterli.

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
| Pod'lar `ImagePullBackOff` | Pull secret yok ya da token yanlış (4. adım), veya image henüz build edilmedi (3. adım) |
| Workflow push adımında `403` | Workflow permissions "Read and write" değil ya da `main` korumalı (2. adım) |
| Commit geldi ama cluster değişmedi | Argo CD henüz kontrol etmedi, arayüzden **Refresh** yapın |
| Application `Unknown`, "repository not found" | Repo private, Argo CD'ye repo erişimi ekleyin (1. adım, "Repo private ise") |
| Push sonrası yerelde `rejected` | Bot `main`'e commit atmış. Önce `git pull --rebase`, sonra push |

## Temizlik

```bash
# Application'da finalizer olmadığı için onu silmek week7 kaynaklarını silmez.
# Önce Application'ı (Argo CD geri kurmasın diye), sonra namespace'i silin.
kubectl -n argocd delete application week7-api
kubectl delete namespace week7

# Argo CD'yi de tamamen kaldırmak için:
kubectl delete namespace argocd
```
