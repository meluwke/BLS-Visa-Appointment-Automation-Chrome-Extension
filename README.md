# 🇪🇸 BLS İspanya Vize Randevu Takipçisi & Otomatik Form Doldurucu

BLS Spain Türkiye (`turkey.blsspainglobal.com`) üzerinden ulusal (D tipi / Erasmus / Öğrenci) veya Schengen vize randevusu ararken zaman kazandıran, boş randevu (slot) açıldığında anında haber veren **Manifest V3 Chrome eklentisi**.

> ⚠️ **Etik & Güvenlik Notu:** Bu eklenti CAPTCHA veya OTP doğrulamalarını **çözmez ve atlatmaz**. Doğrulama ekranlarında durarak kullanıcıya bildirim gönderir. Tüm bilgiler yalnızca kullanıcının kendi tarayıcısında (`chrome.storage.local`) saklanır.

## ✨ Özellikler

- 🚀 **Hızlı Kategori Doldurma (~0.7 sn):** `VisaType` sayfasındaki birbirine bağlı (cascading) Kendo UI açılır listelerini (*Jurisdiction, Category, Location, Visa Type, Visa Sub Type*) arka planda paralel yükleyerek ~1 saniye içinde otomatik seçer ve gönderir.
- 🔑 **Hızlı Giriş Akışı:** Ana sayfada otomatik *Book Now* yönlendirmesi yapar; giriş ve CAPTCHA ekranlarında e-posta ile şifreyi (honeypot/tuzak alanlara dokunmadan) otomatik doldurur.
- 🔄 **Akıllı Otomatik Yenileme:** *"Currently, no slots are available"* ekranında hesabın veya IP'nin engellenmemesi için ayarlanabilir rastgele aralıklarla (varsayılan 4–8 dk) otomatik tekrar dener.
- 🔔 **Çoklu Bildirim Sistemi:**
  - Masaüstü bildirimi (tıklayınca doğrudan BLS sekmesine odaklar)
  - **Telegram Bot** mesajı (telefonunuza anında bildirim)
  - 30 saniyelik yerleşik WebAudio sesli alarm
- 🛡️ **Döngü & Rate-Limit Koruması:** *Too Many Requests* durumunda otomatik durur, buton tıklamalarında soğuma süresi (cooldown) uygular.

## 📦 Kurulum

1. Bu repoyu bilgisayarınıza indirin (veya `git clone` yapın).
2. Chrome'da `chrome://extensions` adresine gidin.
3. Sağ üstten **Geliştirici modu**'nu (Developer mode) açın.
4. **Paketlenmemiş öğe yükle** (Load unpacked) butonuna tıklayıp eklenti klasörünü seçin.

## 📲 Telegram Bildirimi Kurulumu

1. Telegram'da [@BotFather](https://t.me/BotFather) üzerinden `/newbot` komutuyla yeni bir bot oluşturun ve **Bot Token**'ı kopyalayın.
2. Oluşturduğunuz bota Telegram'dan `/start` mesajı gönderin.
3. Chrome araç çubuğundan eklenti simgesine tıklayın, token'ı yapıştırıp **🔎 Chat ID'yi bul** butonuna basın.
4. **🔔 Test bildirimi gönder** butonuyla bağlantıyı doğrulayın.

## 🛠️ Kullanım

1. Eklenti popup'ından BLS e-posta ve şifrenizi kaydedin.
2. Kategori seçim sayfasında (`VisaType`) seçiminizi **bir kez** elle yapıp sağ alttaki panelden **💾 Seçimleri kaydet** butonuna basın.
3. *"No slots available"* sayfasında sekmeyi açık bırakın; eklenti geri sayımı başlatacak ve boş slot açıldığında sizi uyaracaktır.
