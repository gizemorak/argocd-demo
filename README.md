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
└── service.yaml
argocd/application.yaml        # Argo CD Application (bir kez elle uygulanır)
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
