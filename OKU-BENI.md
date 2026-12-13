# AerolManage Air — Android projesi

Bu klasör, oyunu Android uygulamasına çeviren hazır bir Capacitor projesidir.
Oyunun kendisi `www/` klasöründedir (index.html, world.json, yazı tipleri).
Bilgisayarına Android Studio kurmadan, GitHub üzerinde ücretsiz derleyebilirsin.

## 1. GitHub'da test APK'si üret (bilgisayar gerekmez)

1. github.com'da hesap aç ve **New repository** ile yeni bir depo oluştur.
   Adı: `aerolmanage-air`. **Private** (gizli) seç.
2. Depoda **Add file → Upload files** ile bu klasörün içindeki her şeyi yükle.
   - Gizli `.github` klasörü de yüklenmeli. Telefondan/tarayıcıdan görünmüyorsa:
     **Add file → Create new file**, adı `.github/workflows/android.yml` yaz,
     içine bu projedeki aynı dosyanın içeriğini yapıştır.
   - `imza` klasörünü ve `.jks` dosyasını ASLA yükleme.
3. **Actions** sekmesine gir. "Android derle" iş akışı kendiliğinden başlar
   (başlamazsa **Run workflow** butonuna bas). Yaklaşık 5–8 dakika sürer.
4. Yeşil tik çıkınca işe tıkla, en altta **Artifacts** bölümünden
   `AerolManage-Air-test-apk` dosyasını indir. ZIP'in içinde APK var.
5. APK'yi telefona at, aç, "bilinmeyen kaynaklara izin ver" de ve kur.

## 2. Play Store paketi (AAB) üret

Play Store APK değil, **imzalı AAB** ister. İmza anahtarı ayrı olarak verildi
(`aerolmanage-upload.jks` + `gizli-bilgiler.txt`). Bunları güvenli bir yerde sakla.

1. Depoda **Settings → Secrets and variables → Actions → New repository secret**.
2. Dört gizli bilgi ekle (adlar birebir aynı olmalı):
   - `KEYSTORE_BASE64` → `keystore-base64.txt` dosyasının içeriğinin tamamı
   - `KEYSTORE_PASSWORD` → gizli-bilgiler.txt'deki şifre
   - `KEY_ALIAS` → `aerolmanage`
   - `KEY_PASSWORD` → gizli-bilgiler.txt'deki şifre
3. **Actions → Android derle → Run workflow**. Bu sefer Artifacts'ta ayrıca
   `AerolManage-Air-playstore-aab` çıkar. Play Console'a bu `.aab` dosyası yüklenir.
4. Her çalıştırmada sürüm numarası (versionCode) otomatik artar.

## 3. Oyunu güncellemek

`www/index.html` dosyasını değiştir, GitHub'a yükle; Actions yeni APK/AAB üretir.

## Mağaza görselleri

`store/` klasöründe 512×512 uygulama simgesi ve 1024×500 öne çıkan görsel var.
Ekran görüntülerini telefonda oyunu oynarken kendin alabilirsin (en az 2 tane).

## Gizlilik politikası

`gizlilik-politikasi.html` Play Console'un istediği gizlilik politikası sayfasıdır.
Bir web adresinde yayınlanması gerekir (ör. GitHub Pages ya da AerolManage sitesi).
