# Toplu Tebrik Maili

**ErtemSoft** tarafından ücretsiz sunulan, kutlama ve tebrik mailleri için toplu mail gönderim programı.
Yılbaşı, bayram ve özel günlerde müşterilerinize, iş ortaklarınıza ve çalışma arkadaşlarınıza
**her birine kendi adıyla hitap eden** kişisel tebrik mailleri gönderin.

> Bu depo yalnızca kurulum dosyasını içerir; kaynak kod paylaşılmamaktadır.

![Diğer Yazılımlarımız](images/diger-yazilimlarimiz.png)

## Özellikler

- **Kendi mail hesabınızla gönderim:** Office 365, Gmail, Yandex veya herhangi bir SMTP sunucusu (hazır şablonlar ve "Bağlantıyı Test Et").
- **Excel / CSV'den alıcı yükleme:** Sütunlar başlık adından tanınır; geçersiz ve tekrar eden adresler otomatik atlanır. Örnek Excel şablonu program içinden oluşturulabilir.
- **Kişiselleştirme:** `{Hitap}` `{Ad}` `{Soyad}` `{AdSoyad}` `{Ünvan}` `{Şirket}` alanları her alıcıya kendi bilgisiyle gider.
- **HTML modu ve resim:** Tebrik kartı gibi görselleri metnin içine ekleyin, dosya eki gönderin, hesap imzası ve logosu ekleyin.
- **Güvenli gönderim:** İki mail arasında bekleme süresi, duraklat / devam et / durdur, bağlantı koparsa otomatik yeniden bağlanma.
- **Gönderim raporları:** Kime ne zaman gönderildiği, başarısız olanlar ve hata nedenleri.
- **Verileriniz sizde:** Alıcı listeleri ve hesap bilgileri yalnızca kendi bilgisayarınızda saklanır, şifreler Windows tarafından şifrelenir. Geliştiriciye hiçbir veri gönderilmez.

## Sistem Gereksinimleri

- Windows 10 veya Windows 11 (64 bit)
- Ayrıca .NET veya başka bir bileşen kurmanız **gerekmez**.
- Gönderim için bir e-posta hesabı (SMTP bilgileri)

## Kurulum

1. **[Releases](../../releases)** sayfasından `TopluTebrikMaili_Setup_1.0.0.exe` dosyasını indirin.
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

| Ürün | Tür | Bağlantı |
|---|---|---|
| ERA QMS | Kalite ve süreç yönetim sistemi | [ertemsoft.net/eraqms](https://www.ertemsoft.net/eraqms.html) |
| ERA HelpDesk | Talep ve destek yönetimi | [ertemsoft.net/erahelpdesk](https://www.ertemsoft.net/erahelpdesk.html) |
| ERA Portal | Kurumsal iletişim platformu (intranet) | [ertemsoft.net](https://www.ertemsoft.net) |
| Dijital Dönüşüm | Süreç analizi, otomasyon, entegrasyon | [ertemsoft.net](https://www.ertemsoft.net) |
| Finans Takip | Döviz, altın, borsa ve kripto takibi (Android) | [Google Play](https://play.google.com/store/apps/details?id=net.ertemsoft.finanstakip) |
| Ajanda Planner | Görevler, notlar ve günlük (Android) | [Google Play](https://play.google.com/store/apps/details?id=net.ertemsoft.ajandamobil) |
| Wild River (Nehir Macerası) | Rafting macerası oyunu (Android) | [Google Play](https://play.google.com/store/apps/details?id=net.ertemsoft.wildriver) |
| Sayı Macerası | 6-13 yaş için matematik oyunları ve yapbozlar (Android) | [Google Play](https://play.google.com/store/apps/details?id=net.ertemsoft.sayimacerasi) |

## İletişim

**ErtemSoft** — [www.ertemsoft.net](https://www.ertemsoft.net)
