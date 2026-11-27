# EN
# 🇪🇸 BLS Spain Visa Appointment Tracker & Automatic Form Filler
The **Manifest V3 Chrome extension** saves you time when searching for national (Type D / Erasmus / Student) or Schengen visa appointments through BLS Spain Turkey (`turkey.blsspainglobal.com`) and instantly notifies you when an available appointment slot opens.

> ⚠️ **Ethics & Security Note:** This extension does not **solve or bypass** CAPTCHA or OTP verifications. It pauses at verification screens to send notifications to the user. All information is stored exclusively in the user’s own browser (`chrome.storage.local`).

## ✨ Features

- 🚀 **Fast Category Filling (~0.7 sec):** Automatically selects and submits entries in ~1 second by loading the cascading Kendo UI dropdown lists (*Jurisdiction, Category, Location, Visa Type, Visa Sub Type*) on the `VisaType` page in parallel in the background.
- 🔑 **Fast Check-in Flow:** Automatically redirects to *Book Now* on the homepage; auto-fills email and password on the login and CAPTCHA screens (without interacting with honeypot/trap fields).
- 🔄 **Smart Auto-Refresh:** On the *"Currently, no slots are available"* screen, it automatically retries at configurable random intervals (default 4–8 minutes) to prevent the account or IP from being blocked.
- 🔔 **Multi-Notification System:**
  - Desktop notification (focuses directly on the BLS tab when clicked)
  - **Telegram Bot** message (instant notification on your phone)
  - 30-second built-in WebAudio audio alarm
- 🛡️ **Loop & Rate-Limit Protection:** Automatically pauses in case of *Too Many Requests* and applies a cooldown period between button clicks.

## 📦 Setup

1. Download this repo to your computer (or run `git clone`).
2. Go to `chrome://extensions` in Chrome.
3. Enable **Developer mode** in the top-right corner.
4. Click the **Load unpacked** button and select the extension folder.

## 📲 Telegram Notification Setup

1. In Telegram, create a new bot using the `/newbot` command via [@BotFather](https://t.me/BotFather) and copy the **Bot Token**.
2. Send the message `/start` to the bot you created in Telegram.
3. Click the extension icon on the Chrome toolbar, paste the token, and click the **🔎 Find Chat ID** button.
4. Verify the connection by clicking the **🔔 Send Test Notification** button.

## 🛠️ Usage

1. Save your BLS email and password in the extension pop-up.
2. On the category selection page (`VisaType`), make your selection **manually once** and click the **💾 Save Selections** button in the bottom-right panel.
3. On the *"No slots available"* page, leave the tab open; the extension will start a countdown and notify you when a slot becomes available.
   
# TR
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
