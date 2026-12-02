# Corp Gizlilik Politikası

Corp, Micup üzerinde çalışan bağımsız bir bottur; Micup'ın resmî botu değildir. Bu politika yalnız Corp'un işlediği
verileri kapsar. Micup hesabınız ve mesajlarınız için Micup'ın kendi gizlilik politikası geçerlidir.

## 1. Veri sorumlusu ve iletişim

- **Veri sorumlusu:** Aquinas
- **İletişim / başvuru:** aquherdaim@gmail.com
- **Destek sunucusu:** https://micup.gg/invite/FWq5beSF

## 2. Hangi verileri topluyoruz ve neden

Corp yalnız sunucu yönetiminin açtığı özellikler için gereken verileri işler. Bütün kayıtlar **sunucu bazında** tutulur.

| Veri | Neden | Ne kadar süre |
| --- | --- | --- |
| Micup kullanıcı, sunucu, kanal ve rol numaraları; sunucu ayarları (prefix, dil, roller, kanallar) | Botun sunucuda çalışması ve ayarların hatırlanması | Sunucu Corp'u kullandığı sürece |
| **Kayıt:** kayıt adı, kadın/erkek kayıt grubu, verilen ve alınan roller, kaydı yapan yetkili, tarih | Kayıt sistemi, kayıt logu ve yetkili istatistikleri | Sunucu Corp'u kullandığı sürece (silme talebiyle kimliksizleştirilir) |
| **AFK:** sebep, başlangıç zamanı, sizi etiketleyen son 5 kişi ve etiket sayısı | Sizi etiketleyenlere AFK olduğunuzu bildirmek | Mesaj yazdığınızda veya sunucudan ayrıldığınızda silinir |
| **Özel oda ve loca:** sahip, eklenen/engellenen üyeler, oda adı ve kayıtlı oda şablonları | Özel ses odalarının yönetimi | Oda/loca durdukça; şablonlar silinene kadar |
| **Özel komut, ses kilidi, rol menüsü:** yetkili/izinli kişi listeleri | Kimin hangi rolü verebileceğini veya hangi kanala girebileceğini belirlemek | Sunucu yönetimi değiştirene kadar |
| **Hoş geldin teslim kayıtları** (kime, hangi kanalda, ne zaman) | Aynı karşılama mesajının iki kez gönderilmemesi | 30 gün |
| **Hayalet etiket iş kayıtları** | Etiket mesajının gönderilip silindiğini doğrulamak | 7 gün |
| **Komut kullanım kayıtları:** komut adı, kullanıcı, sunucu ve kanal numarası. **Komut içeriği ve argümanları kaydedilmez.** | Kötüye kullanımın ve hataların tespiti, hizmet güvenliği | [SAKLAMA SÜRESİ, ör. 90 gün] |
| Kısa bekleme (cooldown) kayıtları | Aynı komutun art arda çalıştırılmasını önlemek | Birkaç saniye |

### Mesaj içeriği, üye listesi ve ses verileri

- **Mesaj içeriği:** Önekli komutları (ör. `.yardim`) tanımak, AFK kişiyi etiketleyen mesajları ve AFK'dan dönüşü
  algılamak ve sunucu yöneticisi açtıysa mesaj düzenleme/silme logu için okunur. Mesaj içeriği **veritabanına yazılmaz**.
  Silinen mesajı log kanalında gösterebilmek için son 2000 mesaj yalnız bellekte tutulur ve bot yeniden başladığında
  silinir.
- **Üye listesi:** Otomatik rol, hoş geldin mesajı, kayıt sistemi, hayalet etiket ve üye loglarında yeni katılan
  üyeleri ve rol değişikliklerini işlemek için kullanılır.
- **Ses durumları:** Özel oda, loca, ses kilidi ve ses logu için kimin hangi ses kanalına girip çıktığı ve
  kamera/yayın açıp kapattığı işlenir. **Ses, görüntü veya yayın içeriği kaydedilmez.**
- **Avatar:** Ship görseli için avatarınız Micup medya sunucusundan alınır ve en fazla 10 dakika bellekte tutulur.

### Sunucu logları

Sunucu logları yalnız sunucu yöneticisi açarsa çalışır. Mesaj düzenleme/silme içeriği, ses giriş-çıkış, kamera/yayın ve
rol değişiklikleri o sunucunun **yalnız yöneticilere açık** log kanalına gönderilir. Bu kanallardaki mesajlar o sunucunun
yönetimine aittir ve Corp tarafından veritabanına yazılmaz.

## 3. Toplamadığımız veriler

Corp sesli/görüntülü sohbeti kaydetmez; mesaj içeriğini veritabanına yazmaz; e-posta, şifre, IP adresi, konum veya
ödeme bilgisi almaz.

## 4. Paylaşım ve sunucular arası takip

- Veriler yalnız ilgili sunucunun kanallarında gösterilir. Satılmaz, reklam veya profilleme için kullanılmaz, üçüncü
  kişilere aktarılmaz. Yetkili makamların hukuka uygun talepleri saklıdır.
- Kayıtlar sunucu bazında tutulur; `/my-data` (`/verilerim`) yalnız komutun kullanıldığı sunucudaki verileri gösterir.
  Corp kullanıcıları sunucular arasında takip etmez ve farklı sunuculardaki kayıtları birleştirerek kişi profili
  oluşturmaz.
- Hata ve komut kullanım kayıtları (kimlik numaralarıyla, içerik olmadan) yalnız güvenlik ve hata incelemesi için
  işletmecinin özel log kanallarına gönderilir.
- **Barındırma:** Veriler Türkiye üzerinde bulunan MongoDB veritabanında saklanır.

## 5. Corp sunucudan çıkarılırsa

Corp bir sunucudan çıkarıldığında o sunucuya ait bütün veriler **30 gün sonra** otomatik silinir. Bu sürede bot yeniden
eklenirse silme iptal olur.

## 6. Haklarınız ve silme talebi

- `/my-data` (`/verilerim`) — bu sunucuda hakkınızda tutulan verileri yalnız size gösterir.
- `/delete-my-data` (`/verilerimisil`) — AFK kaydınızı, oda şablonlarınızı ve gönderim kayıtlarınızı hemen siler;
  hakkınızdaki kayıt kayıtlarını yetkili istatistiğini bozmadan kimliksizleştirir.
- Diğer talepler (bilgi, düzeltme, itiraz, bütün sunuculardaki verilerin silinmesi vb.) için aquherdaim@gmail.com
  adresine veya https://micup.gg/invite/FWq5beSF destek sunucusuna yazın. Talepler **en geç 30 gün içinde** ücretsiz
  sonuçlandırılır ve sonuç size yazılı ya da elektronik olarak bildirilir.
- Sunucu yönetiminin tuttuğu kayıtlar (izin listeleri, yetkili kayıt sayıları) ve kanallara gönderilmiş mesajlar o
  sunucunun yönetimine aittir; bunlar için sunucu yönetimine de başvurabilirsiniz.
- Micup hesabınızı silmeniz Corp kayıtlarını otomatik silmez; silme için yukarıdaki yolları kullanın.

## 7. Değişiklikler

Bu politika değişirse sürüm tarihi güncellenir. Toplanan veriler değişirse politika yeni hali yayımlanmadan önce
güncellenir.
