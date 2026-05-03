# Wecordy Music Bot — Slash komutları (TR)

Wecordy arayüzü alt komutları tek seçenek katmanında gösterdiği için komutlar düz isimlerdedir (`playlist-create`, `play-url`, …). Bazı ortamlarda slash etkileşimi mesaj içinde özel etiket olarak gelir; bot bu etiketi ayrıştırıp aynı mantığı çalıştırır.

## Gereksinimler

- **Playlist URL çözümleme**: `play-dl` ile YouTube / YouTube Music (tek video veya liste); diğer HTTP(S) bağlantıları yer imi olarak saklanır.
- **Ses çalma**: Docker imajında **`yt-dlp`** ve **ffmpeg** kuruludur.
- **Ses komutları**: Yalnızca **sunucu** kanallarında kullanılabilir; kullanıcı önce bir ses kanalına girmelidir.

---

## Playlist komutları

Ön ek: `playlist-`

| Komut | Açıklama | Parametreler |
|-------|-----------|----------------|
| `playlist-create` | Yeni çalma listesi oluşturur (varsayılan görünürlük: özel). | `name` (zorunlu), `visibility` — `public` veya `private` (isteğe bağlı). |
| `playlist-list` | Kendi çalma listelerinizi sayfalar. | `page` — sayfa numarası (isteğe bağlı, varsayılan 1). Sayfa başına 10 öğe. |
| `playlist-public` | Herkese açık çalma listelerini sayfalar. | `page` (isteğe bağlı). |
| `playlist-show` | Kimliğe göre çalma listesi özeti ve ilk parça sayfasını gösterir. | `id` — playlist kimliği (zorunlu). |
| `playlist-edit` | Başlık veya görünürlük günceller. | `id` (zorunlu), `name` (isteğe bağlı), `visibility` (isteğe bağlı). |
| `playlist-delete` | Çalma listesini siler. | `id` (zorunlu). |
| `playlist-track-add` | URL’den parça(lar) ekler (YouTube / YouTube Music tek veya liste; diğerleri yer imi). | `id` (zorunlu), `url` (zorunlu), `title` — yalnızca tek parça için başlık geçersiz kılma (isteğe bağlı). |
| `playlist-track-remove` | Parçayı **0-tabanlı indeks** ile siler. | `id` (zorunlu), `index` (zorunlu). |
| `playlist-track-list` | Çalma listesi parçalarını sayfalar (sayfa başına 10). | `id` (zorunlu), `page` (isteğe bağlı). |

---

## Müzik komutları

| Komut | Açıklama | Parametreler |
|-------|-----------|----------------|
| `play-url` | YouTube veya uyumlu akış URL’sini çalar veya kuyruğa ekler. | `url` (zorunlu). |
| `play-playlist` | Kayıtlı bir playlistteki parçaları (URL’si olanlar) sıraya ekler. | `id` — playlist kimliği (zorunlu), `start` — başlangıç indeksi 0-tabanlı (isteğe bağlı). |
| `queue` | Çalma kuyruğunu sayfalar. | `page` (isteğe bağlı). |
| `skip` | Çalan parçayı atlar. | — |
| `pause` | Oynatmayı duraklatır. | — |
| `resume` | Oynatmayı sürdürür. | — |
| `stop` | Durdurur ve kuyruğu temizler. | — |
| `now` | Şu an çalan parçayı gösterir. | — |
| `loop` | Döngü modunu ayarlar. | `mode` — `off`, `track` veya `queue` (zorunlu). |
| `shuffle` | Bekleyen kuyruğu karıştırır (çalan parça değişmez). | — |

---

## Ek notlar

- Boştayken belirli süre sonra ses kanalından ayrılma: ortam değişkeni `MUSIC_IDLE_DISCONNECT_MINUTES` (varsayılan 10).

