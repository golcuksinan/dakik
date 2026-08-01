# DAKIK — Ürün ve Teknik Spesifikasyonu

> Bu belge projenin tek referans noktasıdır. Kod belgeyi takip eder, belge kodu değil.
> Karara bağlanmamış olan her şey §12 "Açık Sorular"dadır. Orada durduğu sürece uygulanmaz.

---

## 1. Problem

YÖK yönetmeliği gereği her üniversite öğrencisinin devam zorunluluğu vardır: teorik
derslerin **%70'ine**, uygulamalı derslerin **%80'ine** devam şarttır. Sınırı aşan öğrenci
DZ alır, final sınavına giremez, dersi tekrar eder. Yani her öğrencinin her ders için
sayması gereken somut bir hakkı vardır.

Buna karşılık öğrenci bu sayıyı **güvenilir biçimde göremez:**

- **Yoklama yöntemi standart değil.** Islak imza föyü, kart okutma, QR kod, çevrim içi
  katılım kaydı — hangisinin kullanılacağı öğretim elemanına bırakılmıştır. Aynı
  üniversitede bir hoca yoklama alırken diğeri almayabilir.
- **Ekran var, veri yok.** Öğrenci bilgi sistemlerinin neredeyse tamamında bir
  "Devamsızlık Durumu" ekranı bulunur — Proliz, ÜBYS ve türevleri dahil. Ekranın dolması
  öğretim elemanının yoklamayı sisteme girmesine bağlıdır. Girmezse ekran boş kalır veya
  sıfır gösterir; öğrenci bunu "sistemde devamsızlık takibi yok" diye okur.
- **Görünürlük hocanın elindeki bir anahtar.** Proliz'in akademisyen modülünde
  "Yoklama Göster" seçeneği vardır: öğretim elemanı öğrencilerin devamsızlık durumunu
  *"görebilir ve gizleyebilir."* Yani veri girilmiş olsa bile öğrencinin görmesi garanti
  değildir.
- **Sınırın kendisi de standart değil.** Yönetmelik %30 dese de uygulamada sınırı hoca
  koyar: aynı saatteki derslerde 3, 4, 5, hatta 7 hak tanınabilir. Öğrencinin bildiği
  sayı yönetmelikten değil, dönem başında hocanın söylediğinden gelir.

Sonuç: öğrenci devamsızlığını elle takip etmek zorundadır. Bugün bunu iki yolla yapıyor:

1. **Not defterine yazmak** — unutulur, defter kaybolur.
2. **Arkadaşından imza föyünün fotoğrafını istemek** — geç kalınır, eksiktir ve föyde
   sınıftaki herkesin adı, numarası, imzası vardır.

DAKIK bu boşluğu doldurur.

### 1.1 Kritik gözlem

**DAKIK yoklama alma yöntemine bağlı değildir ve bağlı olmamalıdır.** Öğrenci ister imza
atsın, ister QR okutsun, ister hoca hiç yoklama almasın — sayıyı kendisi girer. Bu, ürünü
200+ üniversitenin tamamında çalışır kılar ve QR'lı yoklamaya geçiş dalgasından etkilenmez.

Karşılığında geriye **tek bir rakip** kalır: *öğrencinin unutması.* Not defterinin de
battığı yer tam olarak burasıdır. Bu yüzden şu ikisi bu üründe süs değil, çekirdektir:

- **İşaretleme not defterinden hızlı olmalı** — tek dokunuş, arama yok, form yok.
- **Uygulama öğrenciyi kendisi dürtmeli** — "bugün gitmediğin ders var mı?" sorusu.

QR'lı yoklama yayılıyor (Anadolu Üniversitesi 13 Şubat 2026, Düzce 2025-26 bahar,
Üsküdar) ancak bu bir YÖK zorunluluğu değil, üniversitelerin tek tek aldığı karar. Geçen
üniversitelerde bile yukarıdaki iki sorun sürer: kaydı yine hoca girer, görünürlüğü yine
hoca açar. Bir öğrencinin dönemde 6-8 dersi vardır; bunlardan ikisi bile sistemde
görünmüyorsa elle takip ihtiyacı devam eder — ve zaten iki ders için açılan deftere
kalan altısını eklemek bedavadır. DAKIK'in kalıcı üstünlüğü "tek bilme yolu olmak" değil,
**hocadan hocaya değişen sekiz dersi tek yerde toplamaktır.**

### 1.2 DAKIK resmî kayıt değildir

Uygulamadaki sayı öğrencinin kendi beyanıdır. OBS'deki resmî kayıtla çeliştiğinde resmî
kayıt geçerlidir. Arayüz bunu hiçbir zaman gizlememelidir: DAKIK "senin defterin"dir,
"okulun kaydı" değil. Bu hem dürüstlük hem sorumluluk meselesidir.

---

## 2. Ne Yapıyoruz

DAKIK, öğrencinin kendi devamsızlığını tuttuğu kişisel bir sayaçtır. Ders kataloğu resmî
bir kaynaktan gelmez, **öğrenciler üretir.** Bir öğrencinin bir kez tanımlayıp havuza
kazandırdığı ders, aynı bölüm ve sınıftaki herkese hazır gelir.

Uygulamanın birbirine karıştırılmaması gereken iki tarafı vardır:

| | **Ortak taraf** (topluluk) | **Kişisel taraf** (gizli) |
|---|---|---|
| Ne tutar | Ders tanımları, duyurular | Hangi dersleri takip ettiğin, kaç devamsızlığın olduğu |
| Kim görür | Kapsamdaki herkes | Yalnızca sen |
| Kim değiştirir | Yalnızca moderatör | Yalnızca sen |

Bu iki taraf birbirine **dönüşmez.** Kişisel bir kayıt onaylanınca ortak olmaz; ortak bir
kayıt kabul edilince kişiselleşmez. Ortak taraftan alınan her şey kişisel tarafa
**kopyalanır** (§4).

**Devamsızlık verisi istisnasız gizlidir.** Moderatör de, üniversite yöneticisi de, sistem
admini de göremez. Bu bir tercih değil, ürünün varlık şartıdır: veri görülebildiği anda
kimse dürüst giriş yapmaz ve uygulama işlevini kaybeder.

---

## 3. Temel İlkeler

- **Hiyerarşi önce** — her şey `Üniversite > Fakülte > Bölüm` kapsamı altındadır.
- **Kitle kaynaklı katalog** — bir kişinin emeği kendisinden sonra gelen herkese yarar.
- **İkinci öğrenci bedava** — bir ders bir kez tanımlanır; aynı dersi alan sonraki öğrenci
  onu tek dokunuşla ekler, sıfırdan yazmaz. Ürünün büyüme mekanizması budur.
- **Gizlilik mutlaktır** — devamsızlık verisi sahibinindir.
- **Paylaşılan ile kişisel asla aynı nesne değildir** — bir kayıt hem birinin özel malı hem
  herkesin ortak malı olamaz. Belgedeki en çok sonuç doğuran ilke budur.
- **Bilmediğimiz şeye bağımlı olmayalım** — müfredat taksonomileri, seçmeli türleri, hangi
  dersin hangi bölümle ortak olduğu kurumdan kuruma değişir ve bilinemez. Doğru çalışması
  bunları bilmemize bağlı olan hiçbir tasarım kabul edilmez.
- **Veri bütünlüğü** — akademik kapsam serbestçe değiştirilemez; kapsam hem havuzu hem
  moderatörlük yetkisini belirler (kilidin kesin sınırları §12'de).
- **Yöntem bağımsızlığı** — uygulama hiçbir üniversitenin yoklama sistemine bağlanmaz.

---

## 4. Kavramlar

Fiziksel veri modeli bu belgede tanımlanmaz (§8.1). Aşağıdakiler ürün seviyesindeki
kavramlardır ve model bunlardan türetilir.

İki temel kavram vardır ve **birbirine dönüşmezler:**

- **Katalog dersi** — havuzdaki paylaşılan ders tanımı: ad, kod, kapsam, zorunlu/seçmeli,
  önerilen hak. Kapsamdaki herkes görür; yalnızca kapsamının moderatörü değiştirir.
  Kimsenin kişisel malı değildir — öneren öğrencinin de değil.
- **Takip** — "ben bu dersi tutuyorum." Kendi ders adını, **kendi hakkını**, isteğe bağlı
  **gün/saatini** ve devamsızlık kayıtlarını taşır. Yalnızca sahibi görür ve değiştirir.

Bir takip katalog dersine bağlı olabilir de olmayabilir de:

- **Bağsız takip** — öğrencinin kimseyle paylaşmadan eklediği ders. *"Özel ders" ayrı bir
  tür değildir;* katalog bağlantısı olmayan bir takiptir.
- **Bağlı takip (gölge)** — havuzdan kabul edilmiş ders. Kabul anında ad ve hak
  **kopyalanır, referans verilmez.** Öğrenci adını "Fizik 2" yapsa da hakkını 5'e çekse de
  yalnızca kendi gölgesini değiştirir. Tersi de geçerli: katalogdaki düzeltme mevcut
  gölgelere yansımaz, yalnızca sonradan kabul edenlere varsayılan olur.
  Bağlantı yalnızca **kimlik** içindir — "bu dersi kaç kişi takip ediyor", "öneri kime
  gider". Veri taşımaz.

Gölge kuralının bedeli küçük (katalogdaki yazım hatası düzeltilince eski gölgelerde kalır,
öğrenci iki saniyede kendi adını düzeltir), kazancı büyük: **kişisel taraf katalogdan
tamamen bağımsızdır.** Ortak ders silinse, birleştirilse, kapsamı düzeltilse hiç kimsenin
defteri bozulmaz.

Geri kalan kavramlar:

- **Kapsam** — bir katalog dersinin kimlere açık olduğu: **üniversite / fakülte / bölüm.**
  Bu üç seviye evrenseldir, çünkü hiyerarşinin kendisi evrenseldir. Türk Dili üniversite,
  fakülte ortak dersi fakülte, `CENG 403` bölüm kapsamlıdır. Kapsam aynı zamanda dersi
  kimin onaylayacağını belirler (§7).
- **Havuz** — bir kapsamın onaylanmış katalog derslerinin kümesi.
- **Öneri** — havuzdaki bir dersin, kapsamına giren öğrenciye "bunu da tutmak ister misin?"
  diye gösterilmesi. Öğrenci kabul edene kadar hiçbir şey olmaz.
- **Devamsızlık kaydı (işaret)** — öğrencinin "bu derse gitmedim" dediği bir kez. Kayıt
  **takibe** bağlıdır, katalog dersine değil; bu yüzden aynı dersi tutan iki öğrencinin
  verisi asla kesişmez. Kaydın varlığı devamsızlığı ifade eder; katılım kaydedilmez.
  **Bir işaretin neye karşılık geldiğini sistem tanımlamaz** (§4.1).
- **Hak** *(devamsızlık hakkı)* — o derse kaç işaret hakkı olduğu. Devamsızlığın kendisi
  değil, **sınırıdır** — "kaç kez gitmedim" değil "kaç kez gitmeyebilirim".
  **Takipte durur.** Katalogdaki sayı yalnızca bir öneridir; kabul anında kopyalanır,
  sonra öğrencinin malı olur. Bu yüzden "hak bağlayıcı değildir" kuralı koda değil
  **yapıya** bağlıdır — kimsenin hakkı altından değiştirilemez.
  Öğrencinin gördüğü asıl sayı "kaç devamsızlığım var" değil, **"kaç hakkım kaldı"**dır.
- **Zorunlu / seçmeli** — katalog dersinin tek bayrağı. Müfredattaki seçmeli kategorileri
  (teknik seçmeli, sosyal seçmeli, disiplinlerarası…) **tutulmaz** (§4.2).
- **Yarıyıl** — katalog dersinin müfredattaki konumu: 1, 2, 3… Sınıfı ve güz/bahar'ı tek
  sayıda taşır, önlisans/yüksek lisans için de çalışır. **İsteğe bağlıdır ve bir filtre
  değil, öneri sıralama sinyalidir** (§6.4).
- **Dönem** — akademik periyot (2026-Güz gibi). Üniversiteye özeldir; takvimler kurumdan
  kuruma değişir. **Yalnızca takipte vardır, katalog dersinde değil** — katalog dersi
  dönemden bağımsızdır ve bir kez onaylanır (§6.6).
- **Gün/saat** — dersin haftalık programı. **Yalnızca takipte, isteğe bağlı, varsayılansız.**
  Katalog dersi program taşımaz ve gölgeye program kopyalanmaz (§4.3).
- **Duyuru** — bir kapsama yapılan bildirim: "yarınki ders iptal", "vize tarihi değişti".
  Kapsamı vardır (üniversite / fakülte / bölüm), yazarı bellidir ve **geçerlilik tarihi**
  taşır — süresi dolan duyuru otomatik arşivlenir. Aksi hâlde pano üç ay önce iptal olmuş
  derslerle dolar. Duyuru moderasyon kuyruğundan geçmez; editör doğrudan yazar (§5).
- **Şikâyet** — bir katalog dersinin veya duyurunun uygunsuz ya da yanlış olduğunun
  bildirilmesi. İçeriğin **kendi kapsamının** moderatörüne gider (§7.5).

### 4.1 Neden birim tanımlanmıyor

Devamsızlığın birimi katmandan katmana değişir ve hiçbiri diğerini bağlamaz:

- **Resmî sistemler saat sayar** ve teorik/uygulamayı ayırır (örnek bir OBS ekranı:
  *"COMPE 103 kodlu derste yapılabilecek Teorik Devamsızlık saati 13 saat ve Uygulama
  devamsızlık saati 14 saattir"*).
- **Öğretim elemanının giriş ekranı haftalıktır** — sistem haftalık işaretlemeyi dersin
  haftalık saatiyle çarpıp saate çevirir.
- **Hoca ise kendi kuralını koyar.** Gerçek bir örnek: haftada iki gün toplanan bir derste
  iki ayrı imza föyü dolaşır ve hoca *"ikisinin toplamı 8'i geçmesin"* der. Bu hoca
  **oturum** saymaktadır, hafta değil. Bir başkası aynı derse "4 hafta" diyebilir.

Yani "birim nedir" sorusunun tek bir doğru cevabı yok, ve doğru cevabı bilmek de bizim
işimiz değil. Bu yüzden:

> **DAKIK birim tanımlamaz. İşaret sayar.**
> Bir işaret = öğrencinin "gitmedim" dediği bir kez. Hoca 8 diyorsa öğrenci hakkını 8
> girer ve her kaçırdığı oturumda işaretler. Hoca 4 hafta diyorsa 4 girer ve haftada bir
> işaretler. İkisi de aynı sistemde, hiçbir yorum yapılmadan çalışır.

Hesap yapmıyoruz, oran yorumlamıyoruz, yönetmelikten sınır türetmiyoruz — çünkü §1'de
görüldüğü gibi gerçek sınır yönetmelikten değil hocadan gelir. Aynı sebeple birimi de
hocaya bırakıyoruz.

**Bunun arayüze tek yansıması var:** işaretleme aynı hafta içinde birden çok kez
yapılabilmelidir (§6.5). Haftada bir kutucuk işaretlemeye izin veren bir tasarım, oturum
sayan hocanın öğrencisini yanlış sayar.

### 4.2 Neden seçmeli kategorisi tutulmuyor

Müfredatların gerçek karmaşıklığı ölçüldü. Pamukkale Üniversitesi Bilgisayar Mühendisliği
lisans programı (EBS, 2026): **51 zorunlu ders, 27 seçmeli slot, 22 farklı seçmeli grubu,
455 seçmeli ders girdisi.** Grup adları: `İsteğe Bağlı Seçmeli-1/2`, `İsteğe Bağlı Yabancı
Dil-1/2`, `Sosyal Seçmeli-I…IV`, `Teknik Seçmeli-I…III`, `Bölüm Seçmeli-1/2`,
`Disiplinlerarası Seçmeli`, `Lisans Tezi Seçmeli`, `İsteğe Bağlı Formasyon-I…VI`.

Bu adlar öğrencinin kavramları değil, AKTS/YÖK raporlaması için tutulan müfredat
muhasebesidir. Tek bir bölümde 22 tane varsa, 200+ üniversitede binlercedir ve hiçbiri
standart değildir. §3'teki "bilmediğimiz şeye bağımlı olmayalım" ilkesi gereği **DAKIK bu
taksonomiyi modellemez.** Devamsızlık takibi için hiçbir işlevi de yoktur: öğrenci "Teknik
Seçmeli-II"ye gitmez, "Yapay Zekaya Giriş"e gitmez.

Bizi ilgilendiren tek ayrım **itilecek mi, aranacak mı** olduğundan tek bayrak yeterlidir:

| | Zorunlu | Seçmeli |
|---|---|---|
| Kaç kişi alır | Kapsamdaki herkes | 55 dersten 1'i |
| Öneri isabeti | ~%90 | ~%2 |
| Nasıl bulunur | **Önerilir (itme)** | **Aranır (çekme)** |

55 öneri gönderip 1 tutturmak öneri akışını çöpe çevirir ve "tek dokunuş" değerini öldürür.

Aynı ölçüm bir şeyi daha gösterdi: yarıyıl 1'de 10 zorunlu / 2 seçmeli, yarıyıl 8'de
**2 zorunlu / 6 seçmeli.** Yani §6.4'teki "sonraki yüz öğrenci tek dokunuşla ekler" vaadi
1. sınıfta neredeyse tamamen, 4. sınıfta kısmen doğrudur. Katalog yine de değerini korur,
ama değeri **öneriden aramaya kayar:** 4. sınıf öğrencisi ders adını yazmaya başladığında
kod ve önerilen hak hazır gelir. Bu bir kusur değil, tasarlanması gereken bir gerçektir.

### 4.3 Neden program katalogda yok, gölgede varsayılansız

Program tek bir şeye yarar: **hatırlatma.** İşaretleme ekranı ders listesidir ve işaretin
tarihi vardır; hangi gün hangi saatte toplandığını bilmeye ihtiyacı yoktur. O yüzden
programın maliyeti hatırlatmanın değerinden büyükse hiç tutulmaz.

Katalogda tutulamaz, çünkü ders programı bayatlayan bir veridir: öğretim elemanı gün ve
saati dönem içinde değiştirir, her dönem farklı olabilir, ve aynı dersin iki şubesi zaten
farklı saattedir. Ortak tanıma konursa çoğunluk için yanlış olur.

Gölgeye **varsayılan olarak da kopyalanmaz** — bu, hak'tan ayrıldığı yerdir. Öğrenci
hakkını bilir; yanlış bir varsayılan hak hemen fark edilir ve düzeltilir. Programda öyle
değil: yanlış bir varsayılan sessizce yanlış zamanda hatırlatma üretir ve alanı hiç açmamış
öğrenci bunu fark etmez. **Boş, yanlıştan iyidir.**

Alan bir ön koşul değil, bir iyileştirmedir: boş bırakan öğrenci akşam dürtmesinde tüm
derslerini görür, sadece liste uzar. Dolduran öğrenci yalnızca o günün derslerini görür.
Yani hatırlatma bu alan hiç doldurulmadan da çalışır (§11 adım 7).

---

## 5. Roller

Sabit bir rol listesi yoktur. Rol, **üç eksenli bir yetki verilişidir:**

- **Kapsam** — üniversite / fakülte / bölüm
- **Alan** — ders kataloğu / duyuru
- **Seviye** — *onaylar* (öneriyi kabul veya ret eder) / *yazar* (doğrudan ekler, siler)

Yaygın demetlerin konuşma dilindeki adları:

| Ad | Yetki |
|---|---|
| **Öğrenci** | Yetki gerektirmez: takip oluşturur, devamsızlığını tutar, ders önerir, düzeltme önerir, içerik şikâyet eder |
| **Bölüm moderatörü** | (bölüm, **her alan**) — ders onaylar, duyuru yazar |
| **Fakülte moderatörü** | (fakülte, her alan) |
| **Üniversite moderatörü** | (üniversite, her alan) |
| **Editör** | (bölüm, duyuru, **yazar**) — gerçek hayattaki karşılığı çoğunlukla sınıf temsilcisidir |
| **Sistem yöneticisi** | Django admin: referans verisi, akademik dönemler, üniversite moderatörünün atanması |

Moderatör bir kapsamdaki **tüm alanları** tutar; editör ise o demetin yalnızca duyuru
parçasının devridir. Bu sayede "editörü kim atar" sorusu §5.1'e istisna açmadan cevaplanır:
bölüm moderatörü duyuru yetkisine zaten sahiptir, dolayısıyla devredebilir.

Duyuruda moderasyon kuyruğu **yoktur.** Ders kataloğu kitle kaynaklıdır çünkü herkesin
emeği herkese yarar; duyurunun ise bir yazarı vardır ve güvenilir olması gerekir. Editör
doğrudan yazar, öğrenci duyuru öneremez.

### 5.1 Yetki devri

Yetki zinciri sistem yöneticisinde başlar ve aşağı akar: sistem yöneticisi üniversite
moderatörünü, o fakülte moderatörlerini, onlar da bölüm moderatörlerini atar. Üst seviye
her zaman alt seviyelere doğrudan da atama yapabilir.

Tek kural yeterlidir:

> **Bir yetki sahibi, kendi sahip olduğu yetkilerin bir alt kümesini, kendi kapsamı veya
> altındaki bir kapsamda başkasına verebilir.**

Bundan doğrudan çıkanlar — biri eksik kalırsa yetki sızıntısı olur:

- Devredilen yetki devredenin yetkisini **aşamaz.** Mühendislik fakültesi moderatörü Tıp
  fakültesinin bölümüne moderatör atayamaz; ders moderatörü duyuru yetkisi veremez.
- Atayan geri alabilir. Üst seviye, alt seviyenin yaptığı **her** atamayı geri alabilir —
  yoksa kötü bir atamayı düzeltmek için önce atayanı görevden almak gerekir.
- Bir moderatör görevden alındığında **onun atadıkları düşmez.** Aksi hâlde tek bir
  görevden alma koca fakültenin moderasyonunu bir gecede siler.
- Her atama ve geri alma **denetim kaydına** yazılır (§9).

**Zincirin başı elle kurulur.** Üniversite moderatörünü sistem yöneticisi atar; otomatik
hiçbir atama yoktur. Bir kapsamda moderatör yoksa **o kapsamda havuz kapalıdır** — öğrenci
öneri gönderemez ama uygulamayı bağsız takiplerle sonuna kadar kullanır (§11 adım 2). Bu
bir darboğaz değildir çünkü ürün üniversite üniversite büyür. Huni uygulamanın içindedir:
*"Bölümünde 40 kişi var, moderatör yok. Moderatör olmak ister misin?"* → başvuru → elle
onay.

Hiçbir rol devamsızlık verisine erişemez. §2'deki kural rollerin üstündedir.

---

## 6. Öğrencinin Yolculuğu

### 6.1 Kayıt

Öğrenci e-posta ile kayıt olur ve adresini doğrular. Doğrulanmamış hesap ders öneremez —
sahte kayıt moderasyon sistemini çürütür.

Kayıt sırasında akademik kapsamını seçer: **üniversite → fakülte → bölüm → sınıf.**
Kademeli seçim; her adım bir öncekini daraltır.

**Kilit, sanıldığı şeyi korumaz.** Havuzda gizli bir şey yoktur — ders adı, kodu, hak.
Gerçekten gizli olan devamsızlık zaten kullanıcıya bağlıdır, kapsama değil; üstelik §6.4'e
göre arama kapsamla sınırlı değildir. Kilidin tek gerçek gerekçesi şudur: **moderatörlük
yetkisi kapsama bağlıdır ve kapsam serbestçe değişirse yetki kişiyle birlikte gezer.**

Bu yüzden kilit kaba değil, bedellidir:

- **Sınıf/yarıyıl kilitli değildir.** Kayıt yılından türetilip varsayılan gelir, öğrenci
  elle düzeltir — sınıfta kalan, kaydını donduran, yatay geçen öğrenci gerçektir.
- **Üniversite/fakülte/bölüm değiştirilebilir**, ama değişiklik anında **tüm moderatör ve
  editör yetkileri düşer**, dönemde bir kez sınırı vardır ve denetim kaydına yazılır.
- **Eski takipler silinmez, arşivlenir.** Öğrenci o dersleri gerçekten aldı.

Böylece yatay geçiş, çift anadal ve bölüm değişikliği için ayrı bir destek süreci kurmaya
gerek kalmaz; istismar yolu ise yetki düşmesiyle kapanır.

### 6.2 Ders ekleme (bağsız takip)

Projenin ilk gününde bölüm ve fakülte havuzları **boştur.** Bu bilinçlidir; katalog
dışarıdan doldurulmaz. Tek istisna §7.1'deki üniversite kapsamlı zorunlu derslerdir
(Türk Dili, Atatürk İlkeleri, yabancı dil) — onlar referans verisiyle gelir.

Öğrenci bir **takip** oluşturur: ad, kod ve **hak sayısı.** Bu adım hiçbir onaya tabi
değildir ve tek başına yeterlidir — öğrenci hiç kimseyle etkileşime girmeden uygulamayı
sonuna kadar kullanabilir. Topluluk tarafı isteğe bağlı bir katmandır, ön koşul değil.

### 6.3 Havuza kazandırma

**Öneri ayrı bir eylem değildir.** Öğrenci dersin adını ve hakkını zaten kendisi için
yazmıştır; havuza göndermek sıfırdan emek değil, var olanın üstünde tek dokunuştur. Bu
yüzden soru takip oluşturulduğu anda, orada sorulur: *"Bunu bölümündekiler de alıyor mu?"*
Ayrı bir menü, ayrı bir akış yoktur.

Bu, "öğrenci neden ders önersin?" sorusunun da cevabıdır: puan, rozet veya sıralama
kurmuyoruz. Emek zaten harcanmış durumda; tek yapılan onu paylaşmayı bir dokunuşa
indirmek. Katalogda soluk bir *"kazandıran: …"* satırı tek ek teşviktir.

Gönderirken öğrenci tek bir soru daha cevaplar: **kimler alıyor?** — bölümüm / fakültem /
üniversitenin tamamı. Verdiği cevap dersin kapsamı olur ve onu hangi moderatörün
onaylayacağını belirler (§7).

**Göndermeden önce arama zorunludur.** Form, o kapsamda **önce koda, sonra ada göre**
mevcut dersleri gösterir: *"Bunlardan biri mi?"* Duplicate'ı önlemenin en ucuz yolu budur;
moderatörün dikkatinden önce gelir. Kod, kapsam içinde güçlü bir kimliktir (§7).

**Kod normalize edilir, doğrulanmaz.** Sistem kodu kanonik biçime çevirir (büyük harf,
önek ile sayı arasında tek boşluk) ve aramayı bu kanonik biçim üzerinden yapar; böylece
`MAT113` ile `MAT 113` aynı anahtara düşer ve kontrol boşluk yüzünden ıskalamaz. Ama
**biçime uymayan girdi reddedilmez,** olduğu gibi saklanır: kod biçimi üniversiteden
üniversiteye değişir (`CENG 141`, `ING 1003`, `STAJ 401`, `MAIM 209` — önek 2-5 harf, sayı
3-4 hane; başka kurumlarda tamamen farklı, bazı seçmeli satırlarında kod hiç yok). Sert bir
doğrulama §3'teki "bilmediğimiz şeye bağımlı olmayalım" ilkesine çarpar.

Öğrenciye ve moderatöre biçim **örnekle** öğretilir, kuralla değil: alanın soluk ipucu
`Ders kodu (örn: MAT 101)` şeklindedir.

Onaylanırsa **katalogda yeni bir kayıt doğar.** Öğrencinin takibi yerinde kalır; isterse
o kayda bağlanır. Reddedilirse **hiçbir şey olmaz** — takip zaten öğrencinindi, kimse ona
dokunmadı. Ret hiçbir zaman veri kaybı anlamına gelmez; bu artık dikkatli kod yazmaya
bağlı bir vaat değil, yapısal bir sonuçtur.

### 6.4 Öneri ve tek dokunuşla ekleme

Havuz iki ayrı yüzeyle kullanılır ve hangisinin çalışacağını dersin **zorunlu/seçmeli**
bayrağı belirler (§4.2):

**Öneri (itme) — yalnızca zorunlu dersler.** Kapsamına giren öğrenciye gösterilir:

- Kayıt sonrası ilk açılışta, kendi kapsamının dersleri.
- **Yeni dönem başladığında**, mevcut öğrencilere.

Sıralamayı **yarıyıl** belirler: öğrencinin bulunduğu yarıyıla ait dersler üstte. Ama bu
bir filtre değildir — yarıyılı boş olan veya tutmayan dersler listeden düşmez, aşağı iner.
Sebebi: `TKD 101` bir programda 1., başkasında 3. yarıyıldadır; sert filtre yanlış
öğrenciden gizler, sıralama sinyali ise yalnızca sırayı bozar.

Öğrenci kabul ederse ders anında takibine eklenir — ad ve hak **gölge olarak kopyalanır**
(§4) — ve devamsızlık tutmaya başlar. Reddederse bir daha gösterilmez.

**Arama (çekme) — seçmeliler ve kapsam dışı her şey.** Öğrenci ders adını veya kodunu
yazar, katalogdan seçer. Arama **kapsamla sınırlı değildir:** kapsam neyin önerileceğini
belirler, neyin görülebileceğini değil. Alttan/üstten ders alan, seçmeli seçen, çift
anadal yapan öğrenci başka bir bölümün havuzundan da ders ekleyebilir. *Havuza öneri
göndermek* ise kendi kapsamıyla sınırlıdır.

Ürünün asıl değeri buradadır: ilk öğrenci dersi bir kez tanımlar, sonrakiler tek dokunuşla
ekler. Bu kazanç 1. sınıfta en yüksek, 4. sınıfta daha düşüktür (§4.2).

### 6.5 Günlük döngü

Uygulamanın kalbi tek bir cümledir:

> **Derse gitmedim → işaretle. Sonra: kaç hakkım kaldı?**

İşaretleme not defterinden hızlı olmak zorundadır: liste, dokunma, bitti. Arama yok, form
doldurma yok, tarih seçme yok — **varsayılan bugündür**, geriye dönük giriş ikincil bir
yoldur.

Ekran **aynı hafta içinde birden çok işarete izin vermelidir** (§4.1): haftada iki gün
toplanan derste ikisini de kaçıran öğrenci iki kez işaretler. Bu yüzden işaretleme
"haftalık kutucuk" değil, **artırma** eylemidir.

Öğrenci her ders için kalan hakkını görür ve sınıra yaklaştığında uyarılır. Hak sayısını
istediği an düzeltebilir — hoca dönem ortasında "aslında 5 hakkınız var" derse öğrenci
tek alanı değiştirir, kayıtları kaybetmez.

### 6.6 Dönem geçişi

Dönem bittiğinde o döneme ait takipler **arşivlenir:** geçmiş görüntülenebilir, yeni
devamsızlık girilemez. Yeni dönem başladığında öğrenciye havuz yeniden önerilir (§6.4).

Arşivlenen **takiptir, katalog dersi değil.** Katalog dersi dönemden bağımsızdır ve bir kez
onaylanır — aksi hâlde aynı ders her dönem yeniden onaya girer ve moderasyon yükü sonsuza
kadar tekrarlanır. Öğrenci yeni dönemde aynı dersi tekrar alıyorsa yeni bir takip açılır;
eski takibi ve kayıtları arşivde olduğu gibi durur.

---

## 7. Topluluk ve Moderasyon

Moderasyon bir denetim mekanizması değil, **düzen mekanizmasıdır.** Var oluş sebebi
öncelikle şudur: aynı dersin havuzda beş kez farklı yazımla bulunmasını engellemek
("MAT101", "Matematik I", "Matematik 1"...). Havuz kirlenirse "ikinci öğrenci bedava"
ilkesi çöker.

- Moderatör yalnızca kendi kapsamı içindeki içeriği görür ve karara bağlar.
- Moderatörler arasında hiyerarşi vardır: bölüm < fakülte < üniversite (§5.1).
- Bir moderatör kendi hakkındaki şikâyetin hakemi olamaz; karar bir üst seviyeye çıkar.

### 7.1 Dersin kapsamı, onu onaylayan moderatörün kapsamıdır

Bu kural olmadan havuz kaçınılmaz olarak kirlenir: Türk Dili üniversite çapında bir derstir
ve bölüm bazlı bir havuzda 40 bölümün öğrencisi onu birbirinden habersiz 40 kez ekler —
bölüm moderatörleri birbirinin havuzunu göremediği için de kimse birleştiremez.

| Ders kapsamı | Onaylayan |
|---|---|
| Bölüm (`CENG 403`) | Bölüm moderatörü |
| Fakülte (fakülte ortak dersleri) | Fakülte moderatörü |
| Üniversite (`TKD 102`, `ATI 101`, yabancı dil, beden eğitimi) | Üniversite moderatörü |

Hiyerarşi böylece yalnızca şikâyet yükseltmek için duran dekoratif bir şey olmaktan çıkıp
yük taşır.

**Soğuk başlangıç:** üniversite kapsamlı zorunlu dersler 200+ üniversitede neredeyse
aynıdır — 2547 sayılı kanun Atatürk İlkeleri, Türk Dili ve yabancı dili zorunlu kılar. Bu
yüzden bunlar kitle kaynağına bırakılmaz, **referans verisiyle birlikte hazır yüklenir**
(§12 altyapı maddesi).

Bu §2'deki "katalog dışarıdan doldurulmaz" ilkesine açılan bir gedik değildir:
üniversite/fakülte/bölüm ağacını zaten YÖK Atlas'tan hazır yüklüyoruz ve kimse bölüm
listesinin kitle kaynaklı olmasını savunmaz. Türk Dili ve Atatürk İlkeleri **aynı
kategoride bir olgudur** — kanunla zorunlu, her kurumda aynı. Topluluk içeriği değil,
referans verisi. Bölüm ve fakülte havuzları sıfırdan, öğrencilerin emeğiyle dolar.

### 7.2 Duplicate ve birleştirme

Ölçüm (PAÜ, iki ayrı fakültedeki Makine Mühendisliği programları) şunu gösterdi: iki
programın zorunlu derslerinin yalnızca **%31'i** aynı koda sahip ve bu %31'in tamamı bölüm
dışı servis dersi (`TKD`, `ATI`, `MAT`, `FIZ`, `KRY`, `IENG`, `STAJ`). Bölümün kendi
çekirdek derslerinde ortak kod **sıfırdır** — üstelik konusu birebir aynı olanlarda bile
kod ayrıdır: `STATİK` = `MENG 110` / `MAIM 116`, `DİNAMİK` = `MENG 218` / `MAIM 209`.

Buradan üç kural çıkar:

- **İsme göre duplicate tespiti yanlıştır.** İki programda da "STATİK" vardır ama aynı ders
  değildir. Aynı bölümün verdiği `KIM 117` ve `KIM 115` de ikisi de "GENEL KİMYA"dır.
- **Kapsam içinde kod güçlü bir kimliktir.** Gönderim formunda ve moderatör ekranında
  "bu kod zaten havuzda" uyarısı verilir.
- **Kapsamlar arası birleştirme hiçbir zaman doğru değildir.** Üniversitenin kendi ayrı
  kodladığı dersi biz birleştirmeyiz. Moderatör yalnızca kendi kapsamı içinde birleştirir.

Ayrı tutmanın bedeli, diğer kapsamdaki bir öğrencinin ders adını **bir kez** yazmasıdır.
Yanlış birleştirmenin bedeli ise yanlış hak varsayılanı ve sahiplik belirsizliğidir.
Kapsam sınırı ucuz bir yanlış, birleştirme pahalı bir doğrudur.

**Kapsam içinde birleştirme — mekanizma.** Tipik durum: kod normalizasyonu iki kaydın
aynı derse ait olduğunu gösterir ama adlar farklıdır ("MATEMATİK I" ve "MATEMTK 1").
Doğru olan kalır, diğeri gider:

1. Moderatör kalacak kaydı (**A**) ve kapanacak kaydı (**B**) seçer.
2. B'ye bağlı gölgeler **A'ya yönlendirilir.** İçeriklerine dokunulmaz — ad, hak ve
   devamsızlık kayıtları zaten gölgenin kendi malıdır (§4).
3. B **silinir.** Denetim kaydına B'nin adı ve kodu **metin olarak** yazılır, referans
   olarak değil; böylece kayıt silinse de geçmiş okunabilir kalır.

Soft delete kullanılmaz. Gölge kuralı silmeyi zaten zararsız kıldığı için "silinmiş
işaretle" ek bir güvenlik sağlamaz, yalnızca her sorguya bir filtre şartı ekler. Ayırma
(geri alma) düğmesi de yoktur: işlem nadirdir ve yanlış birleştirmenin telafisi kataloğa
yeni bir kayıt açmaktır — kimsenin verisi kaybolmadığı için ucuzdur.

### 7.3 Havuza girmiş bir ders nasıl düzeltilir

Moderasyon tek seferlik bir olaydır; onaydan sonra kimse dersi tekrar açıp bakmaz. Hoca
değişir, hak değişir, ders zorunludan seçmeliye geçer. Bu yüzden düzeltmenin tetiği
**öğrenciden** gelir — ayrı bir mekanizma değil, şikâyet akışının aynısı:

> Herhangi bir öğrenci "düzeltme öner" diyebilir; kapsamının moderatörü karara bağlar.
> Havuzdaki dersi yalnızca moderatör değiştirir.

Düzeltme mevcut takipçilere **yansımaz** — ad da hak da gölgede kopya olarak durur (§4).
Yalnızca bundan sonra kabul edenlere varsayılan olur. Kimsenin defteri altından değişmez.

Şikâyet mekanizması uygunsuz içerik ve yanlış ders tanımları için vardır.

### 7.4 Şikâyet

Şikâyet, moderatörün göremediği şeyi ona ulaştıran kanaldır — havuz büyüdükçe moderatör
her kaydı tek tek gözden geçiremez.

| | |
|---|---|
| **Ne şikâyet edilir** | Katalog dersi (uygunsuz, yanlış, duplicate) ve duyuru (uygunsuz, yanıltıcı) |
| **Kime gider** | İçeriğin kendi kapsamının moderatörüne — bölüm dersi bölüm moderatörüne, `TKD 102` üniversite moderatörüne (§7.1) |
| **İstisna** | Moderatör kendi hakkındaki şikâyetin hakemi olamaz; karar bir üst kapsama çıkar |
| **Sonuç** | İçerik düzeltilir, silinir veya şikâyet reddedilir. Gerekirse şikâyet edilen kişiye yaptırım uygulanır (§7.5) |

**Takip ve devamsızlık şikâyet edilemez** — kimse başkasının defterini göremediği için
şikâyet edilecek bir şey de yoktur (§2).

Aynı akış "düzeltme öner" için de kullanılır (§7.3): ikisi de "moderatör, buna bir bak"
demenin yoludur ve ayrı mekanizma kurmaya değmez.

### 7.5 Yaptırım

Kötüye kullanımın üç somut biçimi var:

| Ne | Etkisi | Yaptırım |
|---|---|---|
| Havuza çöp veya hakaret içeren ders göndermek | Ön moderasyon sayesinde başka öğrenciye ulaşmaz; yenen tek şey moderatörün zamanı | Öneri yasağı |
| Editörün uygunsuz duyuru yazması | **Ciddi olan tek durum** — duyuruda kuyruk yok, yazıldığı anda herkes görür | Duyuru yetkisinin geri alınması (§5.1) |
| Şikâyet mekanizmasını spam'lemek | Moderatörü boğar, hedef aldığı kişiyi yıpratır | Şikâyet yasağı |

Buradaki asıl bulgu şu: **yetki sahipleri için yeni bir mekanizma gerekmiyor.** Kötü
duyuru yazan editörün yetkisi alınır, keyfi davranan moderatörünki de — §5.1'deki geri
alma zaten yaptırımın kendisidir.

Geriye tek gerçek boşluk kalır: yetkisi olmayan sıradan öğrenci. Onun için eklenen şey bir
"yaptırım sistemi" değil, profilde **süreli bir bayraktır** — *öneri gönderemez / şikâyet
edemez, bitiş tarihi X*. Kapsamının moderatörü verir, denetim kaydına yazılır, süre dolunca
kendiliğinden kalkar.

**Yaptırım yalnızca topluluk tarafına dokunur.** Takip, devamsızlık kayıtları ve hak hiçbir
koşulda kısıtlanmaz: devamsızlık verisi kullanıcının kendi malıdır, ona erişimini kapatmak
kimseyi korumaz, yalnızca kullanıcıyı kaybettirir (§2). Hesabın tümden kapatılması ise
moderatörün değil sistem yöneticisinin işidir — o KVKK/kullanım şartları seviyesinde bir
karardır.

Aciliyeti düşüktür: ön moderasyon çöpü kullanıcıdan zaten uzak tutar, yani bu bayrak
kullanıcıyı değil moderatörün zamanını korur. §11 adım 5'te gelmesi doğrudur.

---

## 8. Teknik Kararlar

| Katman | Karar | Gerekçe |
|---|---|---|
| Backend | Django 5.x | Admin, auth, ORM, migration hazır; uygulama klasik CRUD |
| Veritabanı | PostgreSQL (geliştirmede de) | SQLite/Postgres farkı hataları deploy anına kadar gizler |
| Arayüz | Django template + HTMX | İşaretleme ekranı için doğru araç; SPA'nın katkısı yok |
| Auth | django-allauth, e-posta doğrulamalı | Sahte kayıt moderasyon sistemini çürütür |
| Birincil anahtar | `BigAutoField` | Tahmin edilebilirlik güvenlik kontrolü değil; savunma yetkilendirmede |
| Dosya yükleme | **Yok** | Yükleme yüzeyi olmayınca depolama, yetkili servis ve tarama sorunlarının hiçbiri doğmaz |
| Paketleme | Docker Compose (web + postgres) | Sunucu ortamıyla birebir aynı |
| Kalite | ruff, pytest-django, pre-commit, Conventional Commits | Geçmişin okunabilir, değişimin izlenebilir kalması |
| E-posta | Resend | Doğrulama e-postası için yeterli. Django'nun e-posta arka ucu soyutlama olduğundan sağlayıcı değişimi tek satır — bu karar ucuzdur. ABD merkezli olması §9.1'de ele alınıyor |

**Kasıtlı olarak dahil edilmeyenler:** SPA framework'ü, Celery (dönem arşivleme için
`cron` + management command yeterli), S3, UUID birincil anahtarlar, GraphQL, herhangi bir
üniversitenin OBS entegrasyonu, **dosya yükleme ve belge/not paylaşımı.**

**Lisans:** proje AGPL-3.0 ile yayımlanır. Bunun arayüze tek yansıması, temel şablonun
altbilgisinde **kaynak koda giden bir bağlantı** bulunmasıdır. Telif sahibi kendi
orijinalini çalıştırdığı için bu yasal bir zorunluluk değildir; DAKIK'i değiştirip servis
olarak çalıştıran biri için zorunlu olacağından ve maliyeti tek satır olduğundan baştan
konur.

### 8.1 Veri modeli

**Fiziksel veri modeli bu belgede tanımlanmaz — modeller koddadır.** Django modelleri zaten
okunabilir bir tanımdır; aynı şeyi belgede tekrarlamak iki tanımın zamanla ayrışması
demektir ve o noktada hangisinin doğru olduğu belirsizleşir.

Belgenin sorumluluğu **kavramlar** (§4) ve **akış** (§6); kodun sorumluluğu bunların
fiziksel karşılığı. Model kavramdan türetilir, tersi değil.

Model yazılırken bağlayıcı olanlar: §4'teki gölge kuralı (ad ve hak takipte kopya durur),
§9'daki yetkilendirme kuralları ve oradaki `SET NULL` şartı.

---

## 9. Güvenlik ve Yetkilendirme

Birincil anahtarlar tahmin edilebilir olduğu için yetkilendirme **tek** savunma hattıdır.

§4'teki ayrım burada karşılığını buluyor: paylaşılan ile kişisel ayrı nesneler olduğu için
yetkilendirme de **iki kurala** iner ve ikisinin de istisnası yoktur. Bir nesnenin hem özel
hem ortak olabildiği bir tasarımda her sorgu *"özelse sahibi mi bakıyor, ortaksa kapsamda
mı"* diye dallanırdı; bu dallanma savunma hattının kırılacağı yerdir.

> **Takip ve devamsızlık → her zaman `request.user`.**
> **Katalog ve duyuru → her zaman kapsam.**

- **IDOR koruması** — kapsamlı hiçbir nesne `pk` ile doğrudan çekilmez, `get_queryset()`
  içinde filtrelenir. Nesne "gösterilmemiş" değil, **ulaşılamaz** olmalıdır. Her kapsamlı
  view için kapsam dışı kullanıcının 404 aldığını doğrulayan test yazılır.
- **Devamsızlık gizliliği** — devamsızlık ve takip sorguları istisnasız `request.user` ile
  filtrelenir. Moderatör ve admin dahil hiçbir istisna yoktur. Bunun somut sonucu:
  **takip ve devamsızlık modelleri Django admin'e kaydedilmez.** Aksi hâlde §2'deki kural
  varsayılan davranışla çiğnenir.
- **Kapsam izolasyonu** — moderatör kendi kapsamı dışındaki içeriği ne görebilir ne düzenler.
- **Yetki devri sınırı** — bir kullanıcı sahip olmadığı bir yetkiyi veremez ve kendi
  kapsamının dışına atama yapamaz (§5.1). Devir isteği de `get_queryset()` seviyesinde
  filtrelenir; form doğrulaması tek başına yeterli değildir.
- **Denetim kaydı** — moderasyon kararları, katalog düzeltmeleri, editör yazıları, yetki
  atama ve geri almaları loglanır: kim, ne, ne zaman, gerekçe. Hiyerarşi ve yükseltme
  ancak kanıt varsa işler; üst moderatör alt moderatör hakkındaki şikâyeti neye bakarak
  karara bağlayacaksa odur.
- **Katalog silme takibi asla silmez.** Takibin katalog dersine bağlantısı veritabanı
  seviyesinde `SET NULL` olmalıdır — **`CASCADE` felakettir:** bir katalog kaydını silmek
  öğrencilerin takiplerini ve devamsızlık kayıtlarını da silerdi. En kötü senaryoda gölge
  bağsız takibe döner ve öğrenci hiçbir şey kaybetmez (§4).
- **Silinen kullanıcı** — hesap silindiğinde kişisel veri (takipler, devamsızlık kayıtları,
  profil) silinir; havuza kazandırdığı katalog dersi kalır — o kayıt zaten kimsenin kişisel
  malı değildi (§4) — "Öneren" alanı anonimleşir. Hesap silme uygulama içinden
  yapılabilmelidir (KVKK ve Apple 5.1.1(v)).

### 9.1 KVKK

§8'de dosya yükleme olmadığı için elde kalan kişisel veri sınırlıdır: e-posta adresi,
akademik kapsam, takipler ve devamsızlık kayıtları, denetim kayıtları.

- **İşleme temeli çoğunlukla açık rıza değil, sözleşmenin ifasıdır** — uygulama bu veriler
  olmadan çalışamaz. Rıza yalnızca isteğe bağlı işlevler için gerekir.
- **Aydınlatma metni** kayıt ekranında bulunur.
- **Saklama** — kişisel veri hesap silinince silinir; denetim kayıtları anonimleştirilerek
  tanımlı bir süre tutulur.
- **Veri dışa aktarma** — takipler ve devamsızlık kayıtları JSON/CSV olarak indirilebilir.
  §11 adım 2'de neredeyse bedava gelir.
- **Yurt dışına aktarım** — barındırma ve e-posta sağlayıcısının konumu KVKK kapsamında
  aktarım doğurur. §8'de seçilen Resend ABD merkezlidir; lansmandan önce ya Türkiye'de
  sunucusu olan bir sağlayıcıya geçilir ya da aktarım usulüne uygun hale getirilir
  (§12).

---

## 10. Mobil Yol Haritası

Sıralama: **site → PWA → (gerekirse) Capacitor ile mağaza.** Her adım öncekinin üstüne
biner; geri dönüp yeniden yazma yok.

Günü geldiğinde ısıracak iki kısıt bugünden biliniyor:

- **Apple 4.2 (Minimum Functionality)** — yalnızca web sitesini saran uygulamalar
  reddedilir. Native değer gerekir: push bildirim (hak uyarısı ve "girdin mi?" dürtmesi),
  kamera, çevrimdışı işaretleme. Google Play bu konuda çok daha esnek.
- **Google OAuth gömülü WebView'da çalışmaz** (`disallowed_useragent`). Bugün sorun değil
  (giriş e-posta doğrulamalı), ancak sosyal giriş eklenirse o akış sistem tarayıcısında
  açılmalıdır: Android'de Custom Tabs, iOS'ta `ASWebAuthenticationSession`.

Bugünden ödenen bedel sıfır: mobile-first CSS, PWA manifest + service worker, parmakla
rahat tıklanabilir hedefler.

---

## 11. Uygulama Sırası

v1/v2 ayrımı yoktur; her şey uygulanacaktır, sırayla:

1. **Kimlik ve profil** — kayıt, e-posta doğrulama, kademeli akademik kapsam seçimi.
2. **Kişisel sayaç** — bağsız takip oluşturma, devamsızlık işaretleme, kalan hak gösterimi.
   *Uygulama bu adımın sonunda tek başına faydalıdır; topluluk tarafı olmadan da çalışır.*
3. **Ortak havuz** — moderasyona gönderme, onay/ret, öneri akışı, tek dokunuşla ekleme.
4. **Dönem yaşam döngüsü** — dönem tanımları, arşivleme, yeni dönem önerileri.
5. **Moderasyon derinliği** — şikâyet, hiyerarşi, yükseltme.
6. **Duyuru** — editör yetkisi, kapsamlı duyuru yazma.
7. **PWA + hatırlatma bildirimleri.**
8. **Capacitor** (gerekirse).

---

## 12. Açık Sorular

Ürün ve akış tarafında açık soru kalmadı; §11'in 1. adımı yazılabilir. Aşağıdakiler
lansmandan önce karara bağlanması gereken maddelerdir.

- [ ] **Aydınlatma metnini hukukçu gözden geçirmeli.** §9.1 neyin var olması gerektiğini
      tanımlıyor, metnin kendisini değil.
- [ ] **Barındırma ve e-posta nerede olacak?** Türkiye'de barındırmak yurt dışına aktarım
      konusunu tamamen kapatır; ABD/AB sağlayıcı seçilirse aktarım usulüne uygun hale
      getirilmelidir (§9.1).
- [ ] **VERBİS kaydı gerekli mi?** Küçük ölçekli veri sorumluları büyük olasılıkla muaftır;
      lansman öncesi teyit edilmeli.

### 12.1 Referans verisinin toplanması

Açık soru değil, uygulanacak karardır — sırası §11 adım 1'dir.

**Kaynak YÖK Atlas.** Tek seferlik script ile çekilir, **fixture olarak repoda tutulur**,
çalışma zamanında kazınmaz. Fixture ayrıca §7.1'deki üniversite kapsamlı zorunlu dersleri
de taşır (Türk Dili, Atatürk İlkeleri, yabancı dil).

**Normalizasyon:** ikinci öğretim (İ.Ö.) ayrı bölüm olarak alınmaz, aynı bölüme katlanır.
PAÜ örneğinde `Makine Mühendisliği` ve `Makine Mühendisliği (İ.Ö.)` aynı fakülte, aynı
bölüm ve aynı ders kodlarına sahiptir; ayrı tutmak havuzu gereksiz yere ikiye böler. Buna
karşılık **farklı fakültelerdeki aynı adlı bölümler ayrıdır** ve kademeli seçim onları
zaten ayırır (§7.2).

**Güncelleme elle yapılır.** Veri bayatlar: yeni üniversite açılır, bölüm adı değişir,
bölüm kapanır. Güncelleme bir management command ile çalıştırılır ve diff'i gözden
geçirilir — otomatik senkronizasyon yoktur, çünkü sessizce bölüm silen bir script
kullanıcıların kapsamını bozar.
