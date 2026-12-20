# track-mi — kod haritası

Aylık alışkanlık takip tablosu ("life tracker"): her gün için alışkanlıkları işaretliyorsun, bir de günün ruh halini seçiyorsun. Altında ayın istatistikleri var. Tek bir HTML dosyası; veriler Supabase'de. GitHub Pages'ten yayınlanıyor: `cherryyux.github.io/track-mi`.

## Dosya haritası

| Dosya | Ne iş yapar |
|---|---|
| `index.html` | Uygulamanın tamamı: görünüm (CSS), sayfa (HTML) ve kod (JS). |

Repoda başka dosya yok. Supabase kütüphanesi internetten (`cdn.jsdelivr.net`) yükleniyor.

## `index.html` içinde ne nerede

| Aranacak | Ne yapıyor |
|---|---|
| `SUPABASE_URL`, `SUPABASE_KEY` | Supabase projesinin adresi ve herkese açık (publishable) anahtarı. |
| `HABITS` | Alışkanlık listesi: her birinin anahtarı (`key`), ikonu ve etiketi, rengi (`cls`). Yeni bir alışkanlık eklemek ya da birini çıkarmak için bakılacak yer. `mood` satırı özel: işaretlenmez, ruh hali seçilir. |
| `loadFromSupabase` | Açılışta `tracker` tablosundaki bütün günleri çeker. |
| `saveToSupabase` | Değişen günü tabloya yazar (o tarihte satır varsa günceller, yoksa ekler). |
| `buildTable` | Seçili ayın tablosunu çizer: satırlar alışkanlıklar, sütunlar günler. |
| `toggleHabit` | Bir kutuya dokununca o günün alışkanlığını açıp kapatır ve kaydeder. |
| `openMoodPicker`, `setMood` | Ruh hali seçici. |
| `buildStats` | Ayın istatistikleri: her alışkanlık bu ay kaç gün yapılmış. |
| `changeMonth` | Önceki/sonraki aya geçiş. |
| `saveData`, `loadData` | Bütün veriyi JSON dosyası olarak indirme ve dosyadan geri yükleme (yedek). |
| `toggleTheme` | Açık/koyu tema; seçim `localStorage`'da (`theme`). |

## Veri nerede duruyor

Supabase'de `tracker` tablosu: her gün için bir satır.

| Sütun | İçinde ne var |
|---|---|
| `date` | Tarih, `2026-05-24` biçiminde (benzersiz) |
| `data` | O günün JSON'u, ör. `{"walk": true, "yoga": false, "mood": 3}` |

Ekranda gösterilen her şey bellekteki `data` nesnesinde; Supabase'den açılışta bir kez doluyor.

## Bilinmesi gerekenler

- **Giriş yok, kullanıcı sütunu yok.** Tabloda kimin verisi olduğunu gösteren bir sütun bulunmuyor, uygulama herkese aynı tabloyu gösteriyor. Siteyi açan birinin bu verileri görüp göremeyeceği Supabase'deki güvenlik kurallarına (RLS) bağlı; tablonun kurulum SQL'i repoda olmadığı için buradan anlaşılmıyor. Kişisel veriler tutuluyorsa Supabase panelinden `tracker` tablosunun RLS ayarını kontrol et.
- Tablonun yapısı (SQL) repoda yok. Yeni bir kurulum gerekirse önce bu tabloyu oluşturan SQL'i bir dosyaya yazmak iyi olur.
- İnternet yoksa açılışta veri gelmez ve yapılan değişiklikler kaydedilmez; çevrimdışı çalışma desteği (service worker) yok.
