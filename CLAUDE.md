# Ödemeler — çalışma kuralları

Android Chrome'da ana ekrandan açılan, tek kullanıcılı ödeme takip uygulaması (PWA). Sunucu yok; bütün veri
telefonda, localStorage `odemeler.v1` içinde. Kullanıcıyla Türkçe ve sade konuş; teknik terimden kaçın.

## Çalışma şekli
- Önce değerlendir ve öneri sun. **Kullanıcı onaylamadan kod yazma.**
- Bir şeyin nasıl çalıştığını söylemeden önce koda bak, tahmin etme.
- Her uygulama değişikliğinde `index.html` içindeki `APP_VERSION` ile `sw.js` içindeki `VERSION` birlikte artar
  (sürüm ⋯ menüsünün altında görünür).
- Playwright ile telefon görünümünde (360 px genişlik) test et. Testler geçerse doğrudan `main`'e gönder;
  geçmezse yayınlama. Test dosyalarını depoya koyma.
- İş bitince ne değiştiğini, telefonda nerede olduğunu ve sürüm numarasını kısaca yaz.

## Güvenlik
- **Bu depo herkese açık.** Kart, limit, banka, şifre bilgisi ve kullanıcının yüklediği dosyalar depoya girmez;
  gerçek ad ve tutarlar kodda, testte, commit mesajında geçmez.
- Kullanıcıdan bu bilgileri sohbete yazmasını isteme. Veri aktarmak gerekirse telefonda yüklenecek dosya hazırla.

## Yapı
- Tek `index.html` (stil + kod, derleme yok), `sw.js`, `manifest.webmanifest`, `lib/`, `icons/`.
- Durum `S`; `render()` ekranı çizer, `persist()` hepsini kaydeder, `openSheet()` / `closeSheet()` alttan açılan pencere.
- Sekmeler: Yaklaşan, Aylık, Kalemler, Bilgiler (Şubeler, Genel, Kartlar, Banka, Aggregator).
- Kartlar PIN ile şifreli (`S.vault`; açıkken `V`). Kartlar › Ödeme'deki limit, oran seçimi ve ödemeler de kartın
  içinde, şifreli. Parmak izi kilidi açıksa anahtar telefonda (IndexedDB) hatırlanır, yedeğe girmez.
- Kart oranları tek yerde: `S.banka.cards`. Hem Banka'daki hesap hem Kartlar › Ödeme bunu kullanır.
- Eski yedekler ve kayıtlar açılmaya devam etmeli; yeni alanlar `clean…` fonksiyonlarından geçer.

## Görünüm
- Tutarlarda ₺ işareti yok, her zaman 2 hane: 42.000,00. Kopyalanan tutarda binlik nokta yok: 42000,00.
- Kart oranları en çok 4 hane: 3,6806.
- Sade tut: kalıcı açıklama ve gereksiz uyarı ekleme. Dokunma alanı en az 44 px.
- `display` verilen öğede `hidden` çalışmaz; ayrıca `[hidden]{display:none}` yaz.
