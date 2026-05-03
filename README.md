# Wecordy Music Bot — Docker kurulumu

Bu depo **yalnızca kurulum dosyaları** içerir; uygulama kaynak kodu burada yoktur. Çalışan imaj [GitHub Container Registry (GHCR)](https://docs.github.com/packages/guides/about-github-container-registry) üzerinde public olarak yayınlanır.

| | |
|---|---|
| **İmaj** | `ghcr.io/sergeant61/wecordy-music-bot-v2:latest` |
| **Paket sayfası** | [github.com/sergeant61?tab=packages](https://github.com/sergeant61?tab=packages) → `wecordy-music-bot-v2` |

Etiketler: `latest`, `main`, ayrıca belirli sürümler için `sha-<commit>` kullanılabilir.

---

## Gereksinimler

- [Docker](https://docs.docker.com/get-docker/) ve Docker Compose v2
- **Wecordy** bot token (`BOT_TOKEN`) — Wecordy geliştirici / bot ayarlarından
- Üretimde API açıkken güçlü **`INTERNAL_API_TOKEN`** ve dashboard için **`SESSION_SECRET`**
- **MongoDB:** ya bu repodaki gömülü `mongo` servisi ya da kendi Atlas / sunucunuz (harici compose dosyası)

---

## Windows (Docker Desktop)

Konteynerler yine **Linux** imajıdır; Windows’ta [Docker Desktop](https://docs.docker.com/desktop/setup/install/windows-install/) kullanın.

1. Kurulumda **WSL 2** arka ucu önerilir (ayarlar: *Use the WSL 2 based engine*).
2. Komutları **PowerShell**, **CMD** veya **WSL** terminalinde çalıştırabilirsiniz.
3. `.env` oluşturma:
   - PowerShell: `Copy-Item .env.example .env`
   - CMD: `copy .env.example .env`
4. `docker compose pull` / `docker compose up -d` adımları macOS / Linux ile aynıdır.
5. Tarayıcı: **http://localhost:3000**

Şirket ağı / güvenlik duvarı `localhost:3000` veya Docker’a engel olursa yöneticiye danışın. Eski Docker Desktop sürümlerinde `docker-compose` (tireli) görürseniz Compose V2 için `docker compose` (boşluklu) kullanın.

---

## Hızlı başlangıç (gömülü MongoDB)

```bash
git clone https://github.com/sergeant61/wecordy-music-bot-docker.git
cd wecordy-music-bot-docker
cp .env.example .env
# .env dosyasını düzenleyin (özellikle BOT_TOKEN, SESSION_SECRET, INTERNAL_API_TOKEN)
docker compose pull
docker compose up -d
```

Uygulama: **http://localhost:3000** — sağlık kontrolü: **http://localhost:3000/health**

### Güncelleme

```bash
docker compose pull
docker compose up -d
```

---

## Harici MongoDB (Atlas / ayrı sunucu)

`.env` içine geçerli **`MONGO_URI`** (ör. `mongodb+srv://...`) yazın ve harici şema ile çalıştırın:

```bash
docker compose -f docker-compose.external-mongo.yml pull
docker compose -f docker-compose.external-mongo.yml up -d
```

Bu modda repodaki `docker-compose.yml` içindeki `mongo` servisi **kullanılmaz**.

---

## Dosyalar

| Dosya | Açıklama |
|--------|-----------|
| [docker-compose.yml](docker-compose.yml) | `mongo` + `app` |
| [docker-compose.external-mongo.yml](docker-compose.external-mongo.yml) | Yalnız `app`; `MONGO_URI` `.env` üzerinden |
| [.env.example](.env.example) | Kopyalayıp `.env` yapın |

Bot komutları: [docs/commands-tr.md](docs/commands-tr.md)

---

## Sorun giderme

- **`no matching manifest for linux/arm64`:** Eski imajlar yalnızca `amd64` için derlenmiş olabilir. Güncel sürüm `amd64` + `arm64` (Apple Silicon) destekler; `main`e yeni push sonrası `docker compose pull` tekrar deneyin. Geçici çözüm: `docker compose pull --platform linux/amd64` (yavaş emülasyon).
- **503 / veritabanı:** Dahili Mongo’da `docker compose ps` ile `mongo`’yu kontrol edin. Harici Mongo’da `MONGO_URI`, güvenlik duvarı ve Atlas IP listesini kontrol edin.
- **Loglar:** `docker compose logs -f app`
- **Windows:** Docker Desktop + WSL 2 önerilir; bkz. yukarıdaki [Windows (Docker Desktop)](#windows-docker-desktop) bölümü.

---

## Not

İmaj içeriği (SvelteKit uygulaması, Dockerfile vb.) ayrı bir private depoda geliştirilir; güvenlik veya özellik talepleri için o projenin sahiplerine başvurun.
