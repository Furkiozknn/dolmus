# Değişiklik günlüğü

## v2.3 · Aralık 2026

Yenilikler
- **Hızlı tekrar (R):** vardiya özetinde `R` hemen tekrar dener; duraklatma menüsünde 3 sn içinde iki kez `R` vardiyayı baştan başlatır (yanlışlıkla basmaya karşı).
- **Rekor temposu:** rekoru olan kampanya seviyesinde, ilk 20 sn'den sonra ücret göstergesinin yanında ▲/▼ ile en iyi vardiyana göre farkın görünür. Yalnızca okur; ilk gösterimde tek seferlik ipucu çıkar.
- **Sonraki yıldız:** vardiya özeti bir sonraki yıldıza kaç TL kaldığını söyler.

Değişmeyenler
- Simülasyon, puanlama, zorluk ve kayıt biçimi aynı; yalnızca HUD ve bitiş ekranı katmanına ekleme yapıldı.

## v2.2 · Aralık 2026

Yenilikler
- **Bağlamsal ipuçları:** ilk yolcu bindiğinde, ilk yolcu sabırsızlandığında ve ilk ücret zincirinde birer kez kısa ipucu gösterilir (TR/EN). Görüldü bilgisi `arena.dolmus.ipucu` anahtarında tutulur.
- **Yıldız geri bildirimi:** ücret çubuğundaki üç yıldız çentiği ulaşılınca yanar; yeni yıldızda çubuk kısa parlar, bildirim, kısa ses ve titreşim gelir. Azaltılmış harekette parlama kapalıdır.
- **Titreşim kalıpları:** biniş, ücret, bahşişli ücret, sabırsız yolcu, yeni yıldız ve vardiya sonu için ayrı titreşim. Azaltılmış hareket ya da titreşim kapalıyken titremez.

Değişmeyenler
- Oynanış simülasyonu, puanlama, zorluk ve mevcut kayıt anahtarları aynı; yalnızca HUD ve geri bildirim katmanına ekleme yapıldı.

## v2.1 · Kasım 2026

Yenilikler
- **Yenilikler penceresi ve sürüm etiketi:** açılış ekranında `v2.1 · Kasım 2026` ve "Yenilikler" düğmesi. Pencere güncelleme notlarını, rekor tablosunu ve rozetleri gösterir (TR/EN).
- **Yerel rekor tablosu:** bitirdiğin en iyi 5 vardiya (net TL, yıldız, seviye, tarih) bu cihazda `arena.dolmus.board` anahtarında saklanır.
- **Rozetler:** Kusursuz vardiya (çarpışma, kırmızıda geçme ve sert fren yok), Üç yıldız, Islak yol ustası (3, 5 ya da 8. seviyeyi çarpmadan bitir), Günün vardiyası, Hat veteranı (10 vardiya). Yeni rozet vardiya özetinde görünür. Anahtar: `arena.dolmus.rozet`.
- **Diğer oyunlar:** açılış ekranının altında https://furkiozknn.github.io/ bağlantısı.

Sayfa
- Türkçe sayfa açıklaması, `og:locale`, Twitter kartı (başlık, açıklama, görsel), canonical bağlantı, paylaşım görseli için alternatif metin.
- Türkçe `404.html` (oyuna ve diğer oyunlara dönüş düğmeleri).

Kod ve test
- `test/duman.mjs`: hızlı duman testi (sayfa açılıyor, konsol hatası yok, oyun başlıyor, gaz/duraklatma, bot bir vardiya bitiriyor, telefonda taşma yok).
- Mevcut kayıt anahtarları (`arena.dolmus.save`, `arena.dolmus.settings`) ve oynanış değişmedi; eski kayıtla açılış çalışır.

## v2.0 · Ekim 2026
- Üç-iki-bir başlangıç, koçlu ilk durak, "Müsait bir yerde" inişleri, ücret zinciri, yolcu çeşitliliği (ayrıntı: README, "v2 update").
