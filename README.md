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

- **`pull` hatası:** GHCR yolu tam küçük harf olmalı. Paket private değilse ek giriş gerekmez.
- **503 / veritabanı:** Dahili Mongo’da `docker compose ps` ile `mongo`’yu kontrol edin. Harici Mongo’da `MONGO_URI`, güvenlik duvarı ve Atlas IP listesini kontrol edin.
- **Loglar:** `docker compose logs -f app`

---

## Not

İmaj içeriği (SvelteKit uygulaması, Dockerfile vb.) ayrı bir private depoda geliştirilir; güvenlik veya özellik talepleri için o projenin sahiplerine başvurun.
