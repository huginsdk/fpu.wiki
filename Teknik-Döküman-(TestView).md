
# TEKNİK DÖKÜMAN

## Giriş
Bu döküman, GMP entegrasyon protokolleri  dahilindeki Yeni Nesil Hugin ÖKC'ler ile bilgisayar bağlantılı sistemler arasında iletişimi, Hugin arayüzleri ile sağlamak ve bu yapıların oluşturulmasına kılavuzluk etmek amacı ile hazırlanmıştır.
Dökümanın ve dökümanda adı geçen ürünlerin tüm hakları [HUGİN YAZILIM TEKNOLOJİLERİ A.Ş.](http://www.hugin.com.tr) firmasına aittir.

## Entegrasyon Kütüphanleri
Entegrasyon yapılacak kütüphanlere [buradan](https://github.com/huginsdk/fpu) erişebilirsiniz.
C++, C#, Java, Delphi entegrasyon kütüphanleri link altında mevcuttur.
Kablolu entegrasyon LAN(TCP/IP) ve RS232 protokolleri üzerinden gerçekleşmektedir.
Genel itibari ile akış aşağıdaki şekilde gerçekleşmektedir.

​```mermaid
%% Example of sequence diagram
  sequenceDiagram
    Alice->>Bob: Hello Bob, how are you?
    alt is sick
    Bob->>Alice: Not so good :(
    else is well
    Bob->>Alice: Feeling fresh like a daisy
    end
    opt Extra response
    Bob->>Alice: Thanks for asking
    end
​```

Tüm kütüphanelerde kullanılan arayüzler aynıdır. Methodların aldığı argümanlar ve dönüş değerleri aynı yapıdadır. Bu dönüş değerleri boolean ya da string yapıdadır.

Method dönüş değerleri string formatta, araya '|' karakteri konularak birleştirilip tek bir string olarak dönmektedir.
```
<String1>|<String2>|<String3>|................
```

Bu değerlerden, ilk iki string değeri **Hata Kodu** ve **ÖKC Durum Kodu** dur.

```
<ErrorCode>|<StatusValue>|<Parameter1>|<Parameter2>|................
```
<br>

**HATA KODLARI**

| **Hata Kodu** | **Enum Değer** | **Açıklama**  <br>*Detay* |
| --- | -------------------- | -------------------------------------------------------- |
| 1 | ERR\_DATA\_CORRUPT | Kayıp ya da eksik data (Uzunluk kadar gelmeli) <br>*Methodu tekrar çağır*|
| 2 | ERR\_CRC | Data değişmiş <br>*Methodu tekrar çağır*|
| 3 | ERR\_INVALID\_STATE | ÖKC durumu uygun değil <br>*Çağırılan method ÖKC durumu için uygun değil. Örneğin Örneğin ÖKC ödeme durumunda iken belge başlat ya da ürün yazdır methodları çağırılamaz.*|
| 4 | ERR\_INVALID\_CMD | Geçersiz komut <br>*ÖKC ilgili method komutunu desteklememektedir*|
| 5 | ERR\_INVALID\_PRM | Geçersiz parametre <br>*Methoda verilen parametre(ler) geçersiz.*|
| 6 | ERR\_OPERATION\_FAILED | İşlem başarısız <br>*Methodu tekrar çağır*|
| 7 | ERR\_CLEAR\_REQUIRED | Hata ya da durum sonrası devam onayı <br>*ÖKC işleme devam edebilmesi için onay bekler. Genelde rulo kağıt bitimi sonrası yeni rulo takıldığında ya da 24 saat Z raporu sonrası fırlatılır.*|
| 8 | ERR\_NO\_PAPER | Kağıt yok <br>*ÖKC rulosunda kağıt kalmayınca bu hatayı döner. Yeni kağıt rulosu takıldıktan sonra ÖKC hata kodu 7 ye dönecektir. Sizden işleme devam edebilmek için onay isteyecektir. ClearError methodunu çağırarak işleme devam edebilirsiniz.*|
| 9 | ERR\_MATCH\_ERROR | Eşleme hatası <br>*Eşlenmiş cihaz bulunmamaktadır ya da başarısız eşleme*|
|  ---  | --- | --- <br>*---*|
| 11 | ERR\_FM\_LOAD\_ERROR | Mali bellek yüklenirken hata oluştu<br>*ÖKC bloklanır, servis çağırılmaldır.*|
| 12 | ERR\_FM\_REMOVED | Mali bellek bağlantısı bulunamadı <br>*ÖKC bloklanır, servis çağırılmalıdır.*|
| 13 | ERR\_FM\_MISMATCH | Mali bellek  uyuşmazlığı <br>*Servis çağırılmalıdır.*|
| 14 | ERR\_NEW\_FM | Yeni mali bellek, formatlanmalı <br>*ÖKC bloklanır, servis çağırılmalıdır.*|
| 15 | ERR\_FM\_INIT | MAli bellek formatlanırken hata oluştu <br>*ÖKC bloklanır, servis çağırılmalıdır.*|
| 16 | ERR\_FM\_FISCALIZE | Mali bellek malileştirme başarısız <br>*ÖKC bloklanır, servis çağırılmalıdır.*|
| 17 | ERR\_FM\_DAILY\_LIMIT | Günlük Z limiti <br>* Günlük Z Raporu limitiniz dolduysa bu hata fırlatılır. Z Raporu almak için bir sonraki gün beklenir.*|
| 18 | ERR\_FM\_FULL | Mali bellek dolu <br>*ÖKC bloklanır, servis çağırılmalıdır.*|
| 19 | ERR\_FM\_FORMATTED | Mali bellek önceden formatlanmış <br>*ÖKC bloklanır, servis çağırılmalıdır.*|
| 20 | ERR\_FM\_CLOSED | Mali bellek kapalı <br>*ÖKC bloklanır, servis çağırılmalıdır*|
| 21 | ERR\_FM\_INVALID | Geçersiz mali bellek <br>*ÖKC bloklanır, servis çağırılmalıdır.*|
| 22 | ERR\_FM\_SAM\_CARD | SAM karttan sertifika alınamıyor <br>*ÖKC bloklanır, servis çağırılmalıdır.*|
|  ---  | --- | --- <br>*---*|
| 31 | ERR\_EJ\_LOAD | EKÜ yüklenirken hata oluştu <br>*Servis çağırılmalıdır.*|
| 32 | ERR\_EJ\_REMOVED | EKÜ çıkarıldı <br>*EKÜ çıkarılmıştır. yeniden takılıp ClearError methodu çağırılmalıdır.*|
| 33 | ERR\_EJ\_MISMATCH | EKÜ uyuşmazlığı <br>*Farklı bir EKÜ takıldığında bu hata oluşur.*|
| 34 | ERR\_EJ\_OLD | EKÜ eski <br>*Eski EKÜ takıldığında alınır. Sadece EKÜ raporları alınabilir.*|
| 35 | ERR\_NEW\_EJ | Yeni EKÜ <br>*Yeni EKÜ yü onayla ve ClearError methodunu çağır.*|
| 36 | ERR\_EJ\_ZREQUIRED | EKÜ değiştirilemedi, Z raporu gerekli <br>*EKÜ üzerinde değişiklik için Z raporu alınmalıdır. Yeni EKÜ takmak için de son belge Z raporu olmalıdır*|
| 37 | ERR\_EJ\_INIT | EKÜ başlatılamadı <br>*Farklı bir EKÜ tak. EKÜ sorunlu ya da bozuk olabilir.*|
| 38 | ERR\_EJ\_FULL | EKÜ dolu <br>*Z raporu almalı ve yeni bir EKÜ takmalısın.*|
| 39 | ERR\_EJ\_FORMATTED | EKÜ daha önce formatlanmış <br>*yeni EKÜ formatla*|
|  ---  | --- | --- <br>*---*|
| 51 | ERR\_RCPT\_TOTAL\_LIMIT | Fiş limiti aşıldı <br>*Aratoplam fiş limitini aşarsa bu hata alınır.*|
| 52 | ERR\_RCPT\_SALE\_COUNT | Fişteki satış kalemi sayısı aşıldı <br>*Maksimum satış kalemi sayısı 128. Ödeme alınıp belge kapatılmalıdır.*|
| 53 | ERR\_INVALID\_SALE | Geçersiz satış <br>*Satış tutarı 0 olduğu zaman bu hata alınır.*|
| 54 | ERR\_INVALID\_VOID | Geçersiz iptal işlemi <br>*İptal edilecek satış yok ise bu hata alınır.*|
| 55 | ERR\_INVALID\_CORR | Geçersiz düzeltme işlemi <br>*Eğer son işlem düzeltilebilir bir işlem değil ise bu hata alınır. Örnek olarak son işlem ödeme ise.*|
| 56 | ERR\_INVALID\_ADJ | Geçersiz indirim/arttırım <br>*inidirm/arttırım değerinizi kontrol ediniz.*|
| 57 | ERR\_INVALID\_PAYMENT | Geçersiz ödeme <br>*Ödeme parametrelerinizi kontrol ediniz*|
| 58 | ERR\_PAYMENT\_LIMIT | Ödeme kalem limiti aşıldı <br>*Maksimum parçalı ödeme sayısı 10 dur*|
| 59 | ERR\_DAILY\_PLU\_LIMIT | Günlük satış limiti aşıldı <br>*Aynı ürün için günlük satış adedi 9999999 dur. Aynı üründen satışa devam etmek için Z raporu alınmalıdır.*|
|  ---  | --- | --- <br>*---*|
| 71 | ERR\_VAT\_NOT\_DEFINED | KDV oranı tanımlı değil <br>*KDV oranını tanımlamalısınız*|
| 72 | ERR\_SECTION\_NOT\_DEFINED | Kısım tanımlı değil <br>*Önce kısım tanımlamalısınız.*|
| 73 | ERR\_PLU\_NOT\_DEFINED | PLU tanımlı değil <br>*İlk önce PLU tanımlamalısınız*|
| 74 | ERR\_CREDIT\_NOT\_DEFINED | Kredi tanımlı değil <br>*Kredi tanımlamalısınız.*|
| 75 | ERR\_CURRENCY\_NOT\_DEFINED | Döviz tipi tanımlı değil <br>*Döviz tipini tanımlamılısınız.*|
| 76 | ERR\_EJSEARCH\_NO\_RESULT | EKÜ de kayıt bulunamadı. <br>*Parametrelerinizi kontrol ediniz.*|
| 77 | ERR\_FMSEARCH\_NO\_RESULT | Mali bellekte kayıt bulunamadı <br>*Parametrelerinizi kontrol ediniz.*|
| 78 | ERR\_SUBCAT\_NOT\_DEFINED | Geçersiz alt-kategori <br>*Alt-kategori tanımlamalısınız*|
| 79 | ERR\_FILESEARCH\_NO\_RESULT | Dosya aramasında sonuç bulunamadı <br>*Parametrelerinizi kontrol ediniz.*|
|  ---  | --- | --- <br>*---*|
| 91 | ERR\_CASHIER\_AUTH | Kasiyer yetkisi yetersiz <br>*Yetkili kasiyer girişi yapmalısınız*|
| 92 | ERR\_HAS\_SALE | Satış var  <br>*Örneğin satışı olan KDV değerini değiştirmeye çalıştığınızda alırsınız, öncesinde Z raporu alınmalıdır.*|
| 93 | ERR\_HAS\_RECEIPT | Fiş var , Z Raporu gerekli <br>*Örneğin son belge Z raporu değil ise Logo değiştirilemez.*|
| 94 | ERR\_NOT\_ENOUGH\_MONEY | Çekmecede yeterli nakit yok <br>*Örnek: çekmecede 20 lira var ise 21 lira paraüstü veremezsiniz ya da 21 lira nakit çıktı yapamazsınız.*|
| 95 | ERR\_DAILY\_RCPT\_COUNT | Günlük fiş limiti aşıldı <br>*Z raporu almalısınız yoksa yeni fiş başlatamazsınız.*|
| 96 | ERR\_DAILY\_TOTAL\_LIMIT | Günlük TOTAL limiti aşıldı <br>*Z raporu almalısınız, yeni fiş başlatılamaz.*|
| 97 | ERR\_ECR\_NONFISCAL | ÖKC mali değil <br>*Mali işlem yapmak için ÖKC mali konuma alınmalıdır.*|
|  ---  | --- | --- <br>*---*|
| 111 | ERR\_LINE\_LEN | Satır uzunluğu fazla <br>*Parametrelerinizi kontrol ediniz.*|
| 112 | ERR\_INVALID\_VATRATE | Geçersiz KDV oranı <br>*Geçerli KDV oranı tanımla*|
| 113 | ERR\_INVALID\_DEPTNO | Geçersiz kısım  <br>*Kısım tanımla*|
| 114 | ERR\_INVALID\_PLUNO | Geçersiz PLU numarası <br>*PLU tanımla*|
| 115 | ERR\_INVALID\_NAME | Geçersiz tanım(ürün ismi, PLU ismi, kısım ismi,....) <br>*Parametrelerinizi kontrol ediniz*|
| 116 | ERR\_INVALID\_BARCODE | Geçersiz barkod <br>*Parametrelerinizi kontrol ediniz.*|
| 117 | ERR\_INVALID\_OPTION | Geçersiz seçenek <br>*Parametrelerinizi kontrol ediniz.*|
| 119 | ERR\_INVALID\_QUANTITY | Geçersiz adet <br>*Parametrelerinizi kontrol ediniz.*|
| 120 | ERR\_INVALID\_AMOUNT | Geçersiz tutar <br>*Parametrelerinizi kontrol ediniz.*|
|  ---  | --- | --- <br>*---*|
| 131 | ERR\_BLK\_COVER\_OPEN | Kapaklar açıldı <br>*ÖKC bloklanır, servis çağırınız.*|
| 132 | ERR\_BLK\_FM\_MESH | Mali bellek mesh zarar gördü <br>*ÖKC bloklanır, servis çağırılmalı.*|
| 133 | ERR\_BLK\_HUB\_MESH | HUB mesh zarar gördü <br>*ÖKC bloklanır, servis çağırılmalı.*|
| 134 | ERR\_BLK\_Z\_REQUIRED | Z Raporu Alınmalı(24 Saat) <br>*ÖKC Z raporu almak için onayınızı bekler, ClearError çağrılmalıdır.*|
| 135 | ERR\_BLK\_EJ\_INVALID | Geçersiz EKÜ <br>*EKÜ tak ve ÖKC yi yeniden başlat. *|
| 136 | ERR\_BLK\_NOT\ _LOAD\_CERTIFICATE | Sertifikalar yüklenemedi. <br>*ÖKC bloklanır, servis çağırınız.*|
| 137 | ERR\_BLK\_DT | Tarih Zaman ayarlanmalı <br>*ÖKC bloklanır, servis çağırınız.*|
| 138 | ERR\_BLK\_DAILY\_FISCAL | Günlük ile mali bellek uyuşmazlığı <br>*ÖKC bloklanır servis çağırınız.*|
| 139 | ERR\_BLK\_DB | Veritabanı hatası <br>*ÖKC bloklanır servis çağırınız.*|
| 140 | ERR\_BLK\_LOG | Log hatası <br>*ÖKC bloklanır servis çağırınız*|
| 141 | ERR\_BLK\_SRAM | SRAM hatası <br>*ÖKC bloklanır servis çağırınız.*|
| 142 | ERR\_BLK\_CERT\_MISMATCH | Sertifika uyuşmazlığı <br>*ÖKC bloklanır servis çağırınız*|
| 143 | ERR\_BLK\_VERSION | Versiyon hatası <br>*ÖKC bloklanır servis çağırınız.*|
| 144 | ERR\_BLK\_DAILY\_LOG\_OVER | Günlük log limiti aşıldı <br>*ÖKC bloklanır servis çağırınız*|
| 145 | ERR\_BLK\_RESTART\_ECR | Yeniden başlat ECR <br>*Güç kapanıp açılır*|
| 146 | ERR\_BLK\_LOCK\_SIGN\_IN | Hatalı şifre giriş hakkı doldu <br>*24 saat geçmesini bekelyiniz ve ya başka bir kasiyer ile deneyiniz *|
| 148 | ERR\_BLK\_RETRY\_TO\_ CONNECT\_RAD | GİB Sunucularına bağlanamıyor, tekrar deneyiniz <br>*ÖKC ethernet bağlantınızı kontrol ediniz ve ClearError komutunu çağırınız.*|
| 170 | ERR_EFT_NOT_CONNECT | Bağlı EFT cihazı bulunmamaktaır. <br>*EFT-POS cihazı ile olan bağlantınızı kontrol ediniz, bağlı cihazınız yok ise servis menüsünden cihaz eşleyiniz.*|
| 171 | ERR_EFT_INVALID_STATE | Geçersiz EFT-POS cihaz durumu<br>*EFT-POS cihazınızın durumunu kontrol ediniz ve tekrar deneyiniz*|
| 172 | ERR_EFT_INCORRECT_CARD | Geçersiz kart <br>*Kullanılan kart EFT-POS tarafında desteklenmemektedir*|
| 173 | ERR_EFT_DIFFERENT_AMOUNT | Farklı tutar desteklenmıyor <br>*Kart bilgisi aldıysanız farklı bir tutar girişi yapamazsınız.*|
| 174 | ERR_EFT_NO_PROVISION | Provizyon yok <br>*Banka provizyon vermemiştir işleme*|
| 175 | ERR_EFT_UNSUPPORTED _INSTALLMENT | Desteklenmeyen taksit <br>*Farklı bir taksit değeri giriniz*|
| 176 | ERR_EFT_VOID_FAIL | EFT ödeme iptali başarısız <br>*Ödeme iptal edilemeiyor*|


Note: Hata kodu 0 (sıfır) ise işlem başarılıdır.

<br>

**DURUM KODLARI**

| **Durum Kodu** | **Enum Değer** | **Açıklama** | **Operasyonlar**
| --- | --- | --- | --- |
| 1 | ST\_IDLE | ÖKC üzerinde satış yoktur | Belge Başlat, Rapor Al, Nakit girdi-çıktı, Programlama, Servis Operasyonları, Kasiyer giriş-çıkış
| 2 | ST\_SELLING | Satış konumunda | Satış, İndirim/arttırım, Satış iptal, Belge İptal, Ödeme.
| 3 | ST\_SUBTOTAL |  Aratoplam hesaplandı | Aratoplam İndirim/Arttırım, Belge İptal, Ödeme
| 4 | ST\_PAYMENT | Ödeme Bekleniyor (Satış yapılamaz) | Ödeme, Ödeme İptal
| 5 | ST\_OPEN\_SALE | Ödeme tamamlandı. Belge kapatılmalı. | Yorum satırı ekle, Belge Kapat
| 6 | ST\_INFO\_RCPT | Bilgi Fişi alınıyor | Yorum satırı ekle, mali olmayan belge kapat
| 7 | ST\_CUSTOM\_RCPT | Custom Belge | Yorum satırı yazdır, Mali olmayan belge kapat.
| 8 | ST\_IN\_SERVICE | Kasa servis konumunda | Servis operasyonları, Servis çıkış
| 9 | ST\_SRV\_REQUIRED | Servis gerekli | Servis girişi
| 10 | ST\_LOGIN | Kasiyer girişi | Kasiyer giriş
| 11 | ST\_NONFISCAL | ÖKC mali değil (Ör: EKÜ raporları alınamaz) | Mali olmayan belge başlat, mali olmayan rapor al, Programlama
| 12 | ST\_ON\_PWR\_RCOVR | İptal için bekleyen belge var | Belge iptal
| 13 | ST\_INVOICE | Fatura | Satış, Ödeme, Belge iptal
| 14 | ST\_CONFIRM\_REQUIRED | ÖKC onay için bekliyor | ClearError()


<br>

Kütüphanelerde yer alan methodları işlevlerine göre 5 ana başlık altında toplayabiliriz.

 - Programlama Fonksiyonları
 - Satış Fonksiyonları
 - Rapor Fonksiyonları
 - Yardımcı Fonksiyonları
 - Kütüphane Özelikleri

<br>

## 1. PROGRAMLAMA FONKSİYONLARI

YNÖKC üzerinde satış işlemlerine başlayabilmek adına, öncesinde bazı zorunlu ya da mükellefe göre değişen ayarları ayarlamanız gerekir. Bunun için öncelikle **programlama** yetkisi bulunan kasiyer ile giriş yapılmalıdır. Aksi halde hata kodu 91, "Kasiyer Yetkisi Yetersiz" hatası alınacaktır.
	Ayarlara göre sağlamanız gereken durumlar olabilir. YNÖKC sizi bu durumlarda uyaracaktır. Örneğin; Üzerinde satış bulunan departman(kısım) bilgisini değiştirmeden önce sizi Z raporu almaya zorlayacaktır.
	Öncelikli programlanması gereken ayarları Logo bilgileri, KDV bilgileri, Departman(kısım) bilgileri, PLU bilgileri(eğer kısım satışı yapılmayacak ise), kredi bilgileri, döviz bilgileri, ana/alt kategori bilgileri, kasiyer bilgileri, grafik logo bilgileri, fiş sonu bilgileri şeklinde sıralayabiliriz.
	<br>
	Programlama sırasında sık karşılaşılabilecek hatalar aşağıdaki şekildedir.
	

| Hata Kodu | Enum Değer | Açıklama
| --- | --- | --- |
| 3	| ERR_INVALID_STATE	| Uygun olmayan YNÖKC durumu |
| 5 | ERR_INVALID_PRM | Geçersiz Parametre
| 91 | ERR_CASHIER_AUTH | Kasiyer yetkisi yetersiz

<br>
	
### 1.1. string SetLogo(int index, string line) 

YNÖKC üzerindeki logo satırlarını set eder. Logo alanı 6 satırdan oluşmaktadır.
> **NOT**: 6. yani son satır sadece nümerik (0-9) karakterlerden oluşmalıdır.  Vergi kimlik numarası gibi.

<br>

_Parametreler_:

| parametre adı | tanım | data tipi
| --- | --- | ---
| *index* | logo indeks değeri | Int(0-5) 
| *line* | logo satırı | String(FT202 ve Vx675 modelleri için 32, FP300 modeli için maksimum 48 karakter)

<br>

_Dönüş Değerleri_:

    <HataKodu>|<Durumkodu>|<LogoSatırı>

<br>

### 1.2.  string GetLogo (int index)

YNÖKC üzerinde kayıtlı bulunan logo satırlarını getirir.
<br>

_Parametreler_:

| parametre adı | tanım | data tipi
| --- | --- | ---
| index | logo indeks değeri | Int(0-5) 

<br>

_Dönüş Değerleri_:

    <HataKodu>|<Durumkodu>|<LogoSatırı>

<br>

### 1.3. string SetVATRate (int index, decimal vatRate)

YNÖKC üzerinde KDV oranlarını set eder. maksimum 8 adet KDV değeri tanımlanabilir.

> **NOT**: Kullanılmayan KDV indekslerini geçersiz olarak tanımlamak için *vatRate* değeri **-1** olarak gönderilebilir. Ayrıca iki farklı indekse aynı KDV değeri tanımlanamaz. Bir değer sadece bir KDV indeksine tanımlanabilir.

<br>

_Parametreler_:

| parametre adı | tanım | data tipi
| --- | --- | ---
| index | KDV indeksi | Int(0-7) 
| vatRate | KDV değeri | decimal(0-99)

<br>

_Dönüş Değerleri_:

    <HataKodu>|<DurumKodu>|<KDVDeğeri>

<br>

### 1.4. string GetVATRate (int index) 

YNÖKC üzerinde tanımlı KDV değerlerini getirir.

<br>

_Parametreler_:

| parametre adı | tanım | data tipi
| --- | --- | ---
| index | KDV indeksi | Int(0-7) 

<br>

_Dönüş Değerleri_:

    <HataKodu>|<DurumKodu>|<KDVDeğeri>

<br>

### 1.5. string SetDepartment (int id, string name, int vatId, decimal price, int weighable) 

YNÖKC üzerindeki departman değerleri set edilir. Bazı kesimlerde "kısım" olarak da tanımlanır.
YNÖKC'ler satışları direkt olarak KDV değerlerinden satmanıza izin vermez. KDV değerleri departmanlara bağlanır ya da tanımlanır diyebiliriz. Her KDV değeri bir departmana tanımlanmak zorunda değildir fakat her departmanın tanımlı bir KDV değeri olmalıdır. Ayrıca birden fazla departman aynı KDV değerine de tanımlanabilir.

<br>

_Parametreler_:  

| parametre adı | tanım | data tipi |
| --- | --- | --- |
| _id_ | departman ID numarası | Int(1-8)
| _name_ | departman ismi | String(20)
| _vatId_ | departman KDV grup ID | Int(1-8)
| _price_ | fiyat | Decimal Max(999.999,99)
| _weighable_ | tartılabilirlik | Int (0 -> tartılamaz, 1 -> tartılabilir)

<br>

_Dönüş Değerleri_:

    <HataKodu>|<DurumKodu>|<DepartmanAdı>|<KDVGrupID>|<Fiyat>|<Tartılabilirlik>

<br>

_Olası Hatalar_:

| Hata Kodu | Enum Değer | Açıklama
|-----------|---------------------------| ----------- |
|    71     |    ERR_VAT_NOT_DEFINED    | Tanımsız KDV. Departmana tanımlanan KDV grubunda tanımlı bir KDV değeri bulunmamaktadır.
|    92     |    ERR_HAS_SALE           | Departman üzerinde satış bulunmaktadır. Bu yüzden departman değerleri değiştirilemez. Değiştirmek için Z raporu alınmalıdır.
|    113    |    ERR_INVALID_DEPTNO     | Geçersiz departman numarası
|    115    |    ERR_INVALID_NAME       | Geçersiz departman adı

<br>

### 1.6. string SetDepartment (int id, string name, int vatId, decimal price, int weighable, decimal limit)

Bir önceki method ile aynı özelliklere sahiptir. Sadece bir parametre fazla almaktadır. *limit* parametresi  departman üzerinden yapılabilecek maksimum satış tutarını belirlemek için kullanılır.
Örnek olarak, departmana ait ürün birim fiyatı 50, siz de departman limitini 500 olarak set ettiniz ise o üründen maksimum 10 adet satabilirsiniz.

<br>

_Parametreler_: 

| parametre adı | tanım| data tipi|
| --- | --- | --- |
| _id_ | departman ID numarası | Int(1-8)
| _name_ | departman adı | String(20)
| _vatId_ | departman KDV grup ID | Int(1-8)
| _price_ | fiyat | Decimal Max(999.999,99)
| _weighable_ | tartılabilirlik | Int (0 -> tartılamaz, 1 -> tartılabilir)
| _limit_ | departman limit değeri | Decimal (999.999,99)

_Dönüş Değerleri_:

    <HataKodu>|<DurumKodu>|<DepartmanAdı>|<KDVGrupID>|<Fiyat>|<Tartılabilirlik>|<Limit>

<br>


_Olası Hatalar_:

| Hata Kodu | Enum Değer | Açıklama
|-----------|---------------------------| ----------- |
|    71     |    ERR_VAT_NOT_DEFINED    | Tanımsız KDV. Departmana tanımlanan KDV grubunda tanımlı bir KDV değeri bulunmamaktadır.
|    92     |    ERR_HAS_SALE           | Departman üzerinde satış bulunmaktadır. Bu yüzden departman değerleri değiştirilemez. Değiştirmek için Z raporu alınmalıdır.
|    113    |    ERR_INVALID_DEPTNO     | Geçersiz departman numarası
|    115    |    ERR_INVALID_NAME       | Geçersiz departman adı

<br>   

### 1.7. string GetDepartment (int  deptId)

YNÖKC üzerinde tanımlı departman bilgilerin getirilmesini sağlar.

<br>

_Parametreler_:  

| parametre adı | tanım| data tipi |
| --- | --- | --- |
| _deptId_ | Bilgileri getirilicek departman id değeri | Int(1-8)

<br>

_Dönüş Değerleri_ :

    <HataKodu>|<DurumKodu>|<DepartmanAdı>|<KDVGrupID>|<Fiyat>|<Tartılabilirlik>|<Limit>

<br>

_Olası Hatalar_:

| Hata Kodu | Enum Değer | Açıklama 
|-----------|---------------------------| -------- |
|    113    |    ERR_INVALID_DEPTNO     | Geçersiz departman id değeri

<br>

### 1.8. string SetCreditInfo (int id, string name)

YNÖKC üzerinde kredi bilgilerini kaydetmek için kullanılır. Kredili ödemeler genelde YNÖKC'lere bağlı olmayan EFT-POS cihazlarından alınan ödemelerden sonra ve hediye, ticket gibi ödemelerde kullanılır.

> **NOT**: FT202 ve FP300 modellerinde maksmum 8 adet, Vx675 modelinde ise maksimum 4 adet kredi bilgisi tanımlanabilir.

<br>

_Parametreler_:

| parametre adı| tanım| data tipi |
| --- | --- | --- |
| _id_ | kredi ID numarası | FP300,FT202: Int(0-7),  Vx675: Int(0-3)
| _name_ | kredi adı | String(15)

<br>

_Dönüş Değerleri_:

    <HataKodu>|<DurumKodu>|<KrediAdı>

<br>

_Olası Hatalar_:

| Hata Kodu | Enum Değer | Açıklama
|-----------------|------------------------| ------ |
|    92           |    ERR_HAS_SALE        | Kredi üzerinden ödemesi alınmış satış bulunmaktadır. Z raporu alınmalıdır.
|    115          |    ERR_INVALID_NAME    | Geçersiz kredi ismi

<br>

### 1.9. string GetCreditInfo(int id)

YNÖKC üzerinde kayıtlı kredi bilgilerini getirmek için kullanılır.

<br>

_Parametreler_:

| parametre adı| tanım| data tipi
| --- | --- | --- |
| _id_ | kredi ID numarası | FP300,FT202: Int(0-7),  Vx675: Int(0-3)

<br>

_Dönüş Değerleri_:

    <HataKodu>|<DurumKodu>|<KrediAdı>

<br>

### 1.10. string SetCurrencyInfo (int id, string name, decimal exchangeRate)

YNÖKC üzerinde tanımlı döviz bilgilerini kaydetmek için kullanılır.

> **NOT**: Maksimum 4 adet döviz bilgisi tanımlanabilir.

<br>

_Parametreler_:

| parametre adı| tanım| data tipi
| --- | --- | --- |
| _id_ | döviz ID numarası | Int(0-3)
| _name_ | döviz adı | String(15)
| _exchangeRate_ | döviz kuru | Decimal(999.999,99)

<br>

_Dönüş Değerleri_:

    <HataKodu>|<DurumKodu>|<DövizAdı>|<DövizKuru>

<br>

_Olası Hatalar_:

| Hata Kodu | Enum Değer| Açıklama
|-----------------|--------------------------| ------- |
|    92           |    ERR_HAS_SALE          | Ödeme bilgisi üzerinde satş vardır. Değişiklik yapmak için Z raporu alınması gerekir.
|    115          |    ERR_INVALID_NAME      | Geçersiz isim
|    120          |    ERR_INVALID_AMOUNT    | Geçersiz tutar bilgisi

<br>

### 1.11. string GetCurrencyInfo(int id)

YNÖKC üzerinde tanımlı döviz bilgilerini getirmek için kullanılır.

_Parametreler_:

| parametre adı| tanım| data tipi
| --- | --- | --- |
| _id_ | döviz ID numarası | Int(0-3)

<br>

_Dönüş Değerleri_ :

    <HataKodu>|<DurumKodu>|<DövizAdı>|<DövizKuru>

<br>

### 1.12. string SaveCashier (int cashierId, string cashierName, string cashierPass)

YNÖKC üzerinde kasiyer bilgilerini kaydetmek için kullanılır.

<br>

_Parametreler_:

| parametre adı| tanım| data tipi
| --- | --- | --- |
| _cashierId_ | kasiyer ID numarası | Int(1-9)
| _cashierName_ | kasiyer adı| String(15)
| _cashierPass_ | kasiyer şifresi | String(6)

<br>

_Dönüş Değerleri_:

    <HataKodu>|<DurumKodu>|<KasiyerAdı>

<br>

Errors:

| Hata Kodu | Enum Değer| Açıklama
|-----------------|------------------------|-----|
|    115          |    ERR_INVALID_NAME    | Geçersiz kasiyer ismi

<br>

### 1.13. string GetCashier (int  cashierId)

YNÖKC üzerinde tanımlı kasiyer bilgisini getirir.

<br>

_Parametreler_:

| parametre adı| tanım| data tipi
| --- | --- | --- |
| _cashierId_ | kasiyer ID numarası | Int(1-9)

<br> 

_Dönüş Değerleri_:

    <HataKodu>|<DurumKodu>|<KasiyerAdı>

<br>

### 1.14.  string SaveProduct (int pluNo, string productName, int deptId, decimal price, int weighable, string barcode, int subCatId)

YNÖKC üzerine ürün bilgisi kaydetmek için kullanılır.

<br>

_Parametreler_:

| parametre adı| tanım| data tipi
| --- | --- | --- |
| _pluNo_ | ürün ID numarası | Int(1-200000)
| _productName_ | ürün ismi | String(20)
| _deptId_ | departman ID numarası | Int(1-8)
| _price_ | ürün fiyatı | Decimal(999.999,99)
| _weighable_ | tartılabilirlik (1 veya 0) | 0,1
| _barcode_ | ürün barkod bilgisi | String(15)
| _subCatId_ | alt kategori ID numarası | Int(1-250)

<br>

_Dönüş Değerleri_:

    <HataKodu>|<DurumKodu>

<br>

_Olası Hatalar_:

| Hata Kodu | Enum Değer| Açıklama
|-----------------|-------------------------------|-------|
|    72           |    ERR_SECTION_NOT_DEFINED    | Tanımsız departman
|    92           |    ERR_HAS_SALE               | Değiştirilmek istenen ürün üzerinde satış bulunmaktadır. Değiştirmek için Z raporu alınmalıdır.
|    113          |    ERR_INVALID_DEPTNO         | Geçersiz departman numarası
|    114          |    ERR_INVALID_PLUNO          | Geçersiz ürün numarası
|    115          |    ERR_INVALID_NAME           | Geçersiz ürün adı
|    116          |    ERR_INVALID_BARCODE        | Geçersiz barkod bilgisi

<br>

### 1.15. string GetProduct (int pluNo)

YNÖKC üzerinde ilgili numaraya tanımli ürün bilgisini getirmek için kullanılır.

<br>

_Parametreler_ :

| parametre adı| tanım| data tipi
| --- | --- | --- |
| _pluNo_ | ürün id numarası  | Int(1-200000)

<br>

_Dönüş Değerleri_:

    <HataKodu>|<DurumKodu>|<DepartmanAdı>|<DepartmanID>|<Fiyat>|<Tartılabilirlik>|<Barkod>|<AltKategoriID>

<br>


_Olası Hatalar_:

| Hata Kodu | Enum Değer | Açıklama
|-----------------|-------------------------------|-----
|    114          |    ERR_INVALID_PLUNO          | Geçersiz PLU numarası

<br>

### 1.16 string LoadGraphicLogo (System.Drawing.Image imageObject)

YNÖKC üzerine bitmap grafik logo yüklemek için kullanılır.

<br>

_Parametreler_:

| parametre adı| tanım| data tipi|
| --- | --- | --- |
| _imageObject_ | yüklenecek grafik logo | Monochrome bitmap(Width:570px, Height:120px) |

<br>

_Dönüş Değerleri_:

    <HataKodu>|<DurumKodu>

<br>
 
_Olası Hatalar_:

| Hata Kodu | Enum Değer | Açıklama 
|-----------------|-------------------------------|------|
|      6          |    ERR_OPERATION_FAILED       | Grafik logo yükleme işlemi başarısız. (Geçersiz grafik logo format olabilir)

<br>

### 1.17. string SaveProgramOptions (int  progName, string  progValue)

YNÖKC üzerinde bazı ayarların set edilme işlemleri bu method ile yapılır. 

<br>

_Parametreler_:

| parametre adı| tanım| data tipi |
| --- | --- | --- |
| _progName_ | YNÖKC ayarları |enum değerler: <br>0 : Kağıt Kesici<br>1 : EFT ile ödeme<br>2 : Fiş Limiti<br>3 : Grafik Logo<br>4 : Fiş Barkodu<br>5 : EFT Yönetimi 
| _progValue_ | programlanan değer | Int

<br> 

- Kağıt Kesici için; 0 değeri kapalı, 1 değeri açık
- EFT ile Ödeme için; 0 değeri kapalı, 1 değeri açık
-  Fiş Limiti değeri için decimal(double) değer verilir. Ör: 900,00 veya 850,45 gibi
- Grafik Logo için; 0 değeri kapalı, 1 değeri açık
- Fiş barkodu için; 0 değeri kapalı, 1 değeri açık
- EFT yönetimi için; 0 ise YNÖKC tarafında yapılır, 1 ise EFT-POS tarafında yapılır.

<br>

_Dönüş Değerleri_ :

    <HataKodu>|<DurumKodu>|<ProgramlananDeğer>

<br>

 _Olası Hatalar_:
| Hata Kodu | Enum Değer| Açıklama 
|-----------------|-------------------------------|-----|
|      117        |    ERR_INVALID_OPTION         | İşlem başarısız

<br>

### 1.18. string GetProgramOptions (int  progName)

YNÖKC üzerinde tanımlı ayarları getirir.

<br>

_Parametreler_:

| parametre adı| tanım | data tipi
| --- | --- | --- |
| _progName_ | YNÖKC ayarları |enum değerler: <br>0 : Kağıt Kesici<br>1: Pay with EFT<br>2 : Receipt Limit<br>3 : Graphic Logo<br>4 : Receipt Barcode <br>5 : EFT Yönetimi

<br> 

_Dönüş Değerleri_:

    <HataKodu>|<DurumKodu>|<ProgramlananDeger>

<br>

### 1.19. string GetEndOfReceiptNote (int  index)

YNÖKC üzerinde tanımlı fiş sonu notlarını verilen indeks değerine göre getirir.
>**NOT**: Maksimum 6 satır fiş sonu notu tanımlanabilir.

<br>

_Parametreler_:

| parametre adı| tanım| data tipi
| --- | --- | --- |
| _index_ | satır indeksi | int(1-6)

_Dönüş Değerleri_:

    <HataKodu>|<DurumKodu>|<SatırIcerigi>    

<br>

### 1.20. string SetEndOfReceiptNote (int  index, string line)

YNÖKC üzerinde fiş sonu notu tanımlamak için kullanılır.

<br>

_Parametreler_:

| parametre adı| tanım| data tipi 
| --- | --- | --- |
| _index_ | satır indeksi | int(1-6)
| _line_ | satır içeriği | string(FP300 için 48, FT202 ve Vx675 için maksimum 32 karakter)

<br>

_Dönüş Değerleri_:

    <HataKodu>|<DurumKodu>|<SatırIcerigi>

<br>


## 2. SATIŞ FONKSİYONLARI

### 2.1. string PrintDocumentHeader ()

YNÖKC üzerinde fiş belgesini başlatır

_Dönüş Değerleri_:

    <HataKodu>|<DurumKodu>|<FişNo>

<br>

_Olası Hatalar_:

| Hata Kodu  | Enum Değer | Açıklama
|-----------------------------------|----------------------------|----------|
|    3                              |    ERR_INVALID_STATE       | Geçersiz ÖKC durumu (ÖKC yeni belge başlatılabilir, IDLE konumda olmalıdır.)
|    20                             |    ERR_FM_CLOSED           | Mali bellek kapalı ya da takılı değil
|    91                             |    ERR_CASHIER_AUTH        | Belge başlatmak için yetersiz kasiyer yetkisi
|    38                             |    ERR_EJ_FULL             | EKÜ dolu
|    95                             |    ERR_DAILY_RCPT_COUNT    | Günlük fiş limiti aşıldı

<br>

### 2.2. string PrintDocumentHeader (string tckn_vkn, decimal amount, int docType)

Bilgi fişlerini başlatmak için kullanılır.

Kullanıcılar aşağıdaki sebeplerden ötürü bilgi fişi kullanmaya ihtiyaç duyabilirler;

 1. Eğer fiş toplamı fiş limitini aşarsa, belge tipi fatura, e-fatura ya da e-arşiv olmalıdır..Türkiye'deki güncel fiş limiti 1000,00 TL'dir. 
 2. Eğer müşteri fatura isterse ve müşteri e-fatura mükellefi ise kasiyer e-fatura düzenlemek zorundadır.
 3. Müşteriler fatura yerine E-arşiv isteyebilirler.
 4. Eğer müşteri yemek kartı ile ödeme yapmak isterse, yemek bilgi fişi başlatılmak zorundadır. Yemek fişinde sadece yemek grubu için belirlenen standart KDV değeri yer alır. Bu ödeme yemek restaurantlarında geçerlidir.
 5. Otoparklar otopark bilgi fişi başlatmalıdır.
 6. Eğer müşteri alışverişten önce ödeme yapmak isterse Avans bilgi fişi başlatılmalıdır.

Belge Tipleri:
 1. Fatura: Uygulama yazılımı tarafından hazırlanır. YNÖKC üzerinden bilgi fişi basılır. Fatura yazıcısından fatura yazdırılır.
 2. E-Fatura : Elektronik faturadır. Mükellef firmalar için düzenlenir.
 3. E-Arşiv :  Elektronik faturalardır. E-Fatura mükellefi olmayanlar için düzenlenir.
 4. Yemek Fişi : Yemek kartı ile ödeme almak için düzenlenir.
 5. Otopark Fişi : Otoparklar kullanır.
 6. Avans Fişi : Müşteri avans ödemesi yapar

> **NOT**: TCKN 11 krakterden VKN ise 10 karakterden oluşur. Uymayan durumlarda parametre hatası alınır.

<br>

_Parametreler_:

| parametre adı| tanım| data tipi
| --- | --- | --- |
| _tckn_vkn_ | Müşteri TCKN ya da VKN si (Fatura, E-Fatura ve E-Arşiv için zorunludur)| String(11 veya 10)
| _amount_ | Bilgi fişi tutarı (4,5,6 belge tipleri için zorunludur)| Decimal(999.999,99)
| _docType_ | belge tipi | Int(1-6)

<br>

_Dönüş Değerleri_:

    <HataKodu>|<DurumKodu>|<BelgeNo> 

<br>

_Olası Hatalar_:

| Hata Kodu    | Enum Değer | Açıklama 
|-----------------------------------|----------------------------|----------------------|
|    3                              |    ERR_INVALID_STATE       | Geçersiz ÖKC durumu, Belge başlatılabilir, IDLE konumda olmalıdır
|    20                             |    ERR_FM_CLOSED           | Mali bellek kapalı
|    91                             |    ERR_CASHIER_AUTH        | Kasiyer Yetkisi yetersiz
|    38                             |    ERR_EJ_FULL             | EKÜ dolu
|    95                             |    ERR_DAILY_RCPT_COUNT    | Günlük fiş limiti aşılmış 

<br>

### 2.3. string PrintDocumentHeader (int docType, string tckn_vkn, string docSerial, DateTime docDateTime)

Fatura, e-fatura, e-arşiv belgelerini başlatmak için kullanılır.
<br>

_Parametreler_:

| parametre adı| tanım| data tipi
| --- | --- | --- |
| _tckn_vkn_ | müşteri TCKN veya VKN numarası | String(11)
| _docType_ | belge tipi | Int(1-6)
| _docSerial_ | belge seri  | string(11)
| _docDateTime_ | düzenleme tarihi | DateTime

<br>

Belge Tipleri:
 1. Fatura: Satış uygulaması hazırlar
 2. E-Invoce : Elektronik fatura, e-fatura mükellefleri için düzenlenir
 3. E-Archive :  Elektronik arşiv, e-fatura mükellefi olmayanlar için düzenlenir.
 <br>
 
_Dönüş Değerleri_:

    <HataKodu>|<DurumKodu>|<BelgeNo> 

<br>

_Olası Hatalar_:

| Hata Kodu   | Enum Değer | Açıklama                     |
|-----------|--------------|------------------|
|    5                              |    ERR_INVALID_PRM         | Geçersiz parametre, parametreleri kontrol ediniz
|    71                             |    ERR_VAT_NOT_DEFINED     | Tanımsız KDV, tanımlı KDV kullanınız
|    95                             |    ERR_DAILY_RCPT_COUNT    | Günlük fiş limiti aşıldı

<br>

### 2.4. string PrintAdvanceDocumentHeader (string tckn, string name, decimal amount)

Avans bilgi fişi başlatır.

<br> 

_Parametreler_:

| parametre adı| tanım | data tipi
| --- | --- | --- |
| _tckn_ |  müşteri TCKN veya VKN | String(11) 
| _name_ | müşteri adı | String(22)
| _amount_ | avans tutarı | decimal(999.999,99)

<br>

_Dönüş Değerleri_:

    <HataKodu>|<DurumKodu>|<BelgeNo> 

<br>

_Olası Hatalar_:

| Hata Kodu   | Enum Değer | Açıklama                     |
|-----------|--------------|------------------|
|    5                              |    ERR_INVALID_PRM         | Geçersiz parametre, parametreleri kontrol ediniz
|    71                             |    ERR_VAT_NOT_DEFINED     | Tanımsız KDV, tanımlı KDV kullanınız
|    95                             |    ERR_DAILY_RCPT_COUNT    | Günlük fiş limiti aşıldı

<br>

### 2.5. string PrintCollectionDocumentHeader (string invoiceSerial, DateTime invoiceDate, decimal amount, string subscriberNo, string institutionName, decimal comissionAmount)

Fatura tahsilat bilgi fişi yazdırır.

