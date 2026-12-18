# Toplu Tebrik Maili

**ErtemSoft** tarafından ücretsiz sunulan, kutlama ve tebrik mailleri için toplu mail gönderim programı.
Yılbaşı, bayram ve özel günlerde müşterilerinize, iş ortaklarınıza ve çalışma arkadaşlarınıza
**her birine kendi adıyla hitap eden** kişisel tebrik mailleri gönderin.

<p align="center">
  <a href="https://github.com/ertemsoft-sys/toplu-tebrik-maili/releases/download/v1.0.1/TopluTebrikMaili_Setup_1.0.1.exe"><img src="https://img.shields.io/badge/%E2%AC%87%20Hemen%20%C4%B0ndir-Kurulum%201.0.1%20(Windows)-2ea44f?style=for-the-badge" alt="Hemen İndir - Kurulum 1.0.1 (Windows)"></a>
</p>

<p align="center"><b><a href="https://github.com/ertemsoft-sys/toplu-tebrik-maili/releases/download/v1.0.1/TopluTebrikMaili_Setup_1.0.1.exe">TopluTebrikMaili_Setup_1.0.1.exe</a></b> · Windows 10 / 11 (64 bit) · Ücretsiz</p>

> Kaynak kod paylaşılmamaktadır; bu depo yalnızca tanıtım ve indirme sayfasıdır.
> Releases sayfasında görünen **"Source code (zip / tar.gz)"** dosyaları GitHub'ın otomatik eklediği arşivlerdir
> ve yalnızca bu README'yi içerir. Programı kurmak için yukarıdaki **Hemen İndir** düğmesini kullanın.

![Toplu Tebrik Maili - Mail Programı](images/mail-programi.png)

## Özellikler

- **Kendi mail hesabınızla gönderim:** Office 365, Gmail, Yandex veya herhangi bir SMTP sunucusu (hazır şablonlar ve "Bağlantıyı Test Et").
- **Excel / CSV'den alıcı yükleme:** Sütunlar başlık adından tanınır; geçersiz ve tekrar eden adresler otomatik atlanır. Örnek Excel şablonu program içinden oluşturulabilir.
- **Kişiselleştirme:** `{Hitap}` `{Ad}` `{Soyad}` `{AdSoyad}` `{Ünvan}` `{Şirket}` alanları her alıcıya kendi bilgisiyle gider.
- **HTML modu ve resim:** Tebrik kartı gibi görselleri metnin içine ekleyin, dosya eki gönderin, hesap imzası (düz metin veya HTML) ve logosu ekleyin.
- **Güvenli gönderim:** İki mail arasında bekleme süresi, duraklat / devam et / durdur, bağlantı koparsa otomatik yeniden bağlanma.
- **Gönderim raporları:** Kime ne zaman gönderildiği, başarısız olanlar ve hata nedenleri.
- **Verileriniz sizde:** Alıcı listeleri ve hesap bilgileri yalnızca kendi bilgisayarınızda saklanır, şifreler Windows tarafından şifrelenir. Geliştiriciye hiçbir veri gönderilmez.

## Sistem Gereksinimleri

- Windows 10 veya Windows 11 (64 bit)
- Ayrıca .NET veya başka bir bileşen kurmanız **gerekmez**.
- Gönderim için bir e-posta hesabı (SMTP bilgileri)

## Kurulum

1. **[TopluTebrikMaili_Setup_1.0.1.exe](https://github.com/ertemsoft-sys/toplu-tebrik-maili/releases/download/v1.0.1/TopluTebrikMaili_Setup_1.0.1.exe)** dosyasını indirin (ya da [Releases](../../releases) sayfasından).
2. Dosyayı çalıştırın ve kurulum sihirbazını izleyin (isterseniz masaüstü kısayolu oluşturulur).
3. Program ilk açılışta **Kullanım Koşulları**'nı gösterir; kabul ettikten sonra kullanmaya başlayabilirsiniz.

> Windows SmartScreen "Windows bilgisayarınızı korudu" uyarısı gösterirse **Ek bilgi → Yine de çalıştır** seçeneğiyle devam edebilirsiniz.

Kaldırmak için: *Ayarlar → Uygulamalar → Toplu Tebrik Maili → Kaldır*.

## Hızlı Kullanım

1. **Gönderen hesabı ekleyin:** Mail Programı sekmesinde *SMTP / Office 365* butonuna basın, sağlayıcınızı seçin, bilgilerinizi girip *Bağlantıyı Test Et* ile deneyin.
   İki adımlı doğrulama açıksa (Gmail, Office 365) normal şifre yerine bir **uygulama şifresi** kullanın.
2. **Alıcıları yükleyin:** *Excel Yükle* ile .xlsx veya .csv dosyanızı seçin.
3. **Mesajı yazın:** Konu ve metne alan butonlarıyla kişisel alanlar ekleyin; isterseniz HTML modunda resim ekleyin.
4. **Önce kendinize test gönderin**, ardından *Gönderimi Başlat*'a basın.

![Nasıl Kullanılır](images/nasil-kullanilir.png)

### Excel Sütun Başlıkları

İlk satır başlık olmalıdır; sütunların sırası önemli değildir.

| Sütun | Zorunlu | Kabul edilen başlıklar |
|---|---|---|
| E-Posta | Evet | `E-Posta`, `Email`, `Mail` |
| Ad / Soyad | Hayır | `Ad` ve `Soyad` ya da tek sütun `Ad Soyad` |
| Hitap | Hayır | `Hitap` (boşsa "Sayın" kullanılır) |
| Ünvan | Hayır | `Ünvan`, `Görev`, `Pozisyon` |
| Şirket | Hayır | `Şirket`, `Firma`, `Kurum` |

## Kullanım Koşulları (Özet)

- Program **yalnızca kutlama ve tebrik mailleri** göndermek için ücretsiz sunulmaktadır. Reklam, kampanya, tanıtım veya her türlü ticari elektronik ileti gönderiminde kullanılamaz.
- Alıcı listelerinin oluşturulması, alıcıların onayının alınması ve gönderilen içerik tamamen kullanıcının sorumluluğundadır. Kullanıcı; **6563 sayılı Kanun**, **İleti Yönetim Sistemi (İYS)** ve **6698 sayılı KVKK** başta olmak üzere ilgili mevzuata uymayı kabul eder.
- Kullanıcı, e-posta sağlayıcısının gönderim limitlerine ve kurallarına uymakla yükümlüdür.
- Yazılım **"olduğu gibi"** sunulur; ErtemSoft, kullanımından doğabilecek hiçbir zarar, veri kaybı veya cezadan sorumlu tutulamaz.

Koşulların tam metni program içinde (*Kullanım Koşulları* bağlantısı) yer alır.

![Kullanım Koşulları](images/kullanim-kosullari.png)

## Lisans

Toplu Tebrik Maili ücretsiz bir yazılımdır (freeware). Kaynak kodu paylaşılmamaktadır.
Kişisel ve kurumsal kullanım için ücretsizdir; değiştirilerek veya ücret karşılığında dağıtılamaz.
Tüm hakları saklıdır © 2026 ErtemSoft.

## Diğer Yazılımlarımız

ERA QMS, ERA HelpDesk, ERA Portal ve diğer yazılımlarımız için: [www.ertemsoft.net](https://www.ertemsoft.net)

## İletişim

**ErtemSoft** — [www.ertemsoft.net](https://www.ertemsoft.net)
