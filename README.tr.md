<div align="center">

[**🇬🇧 English Documentation (`README.md`)**](README.md) · **🇹🇷 Türkçe**

<br/>

<img src="assets/hero-banner.jpg" alt="Persona — Jung Gölgesi, 8 Panelli Stüdyo Referans Tabloları ve Hemingway Buzdağı Hikayeleştirmesi ile Yapay Zeka Video Karakterleri" width="100%" />

# `persona`

**Yapay Zeka Video Karakterlerini İnsancıllaştırma ve Altın Standart Hikayeleştirme Agent Skill'i**  
*Ters Kişilik Anketi · 12 Jung Arketipi + Gölge Çatışması · Özgür FRP Karakter Atölyesi · 8 Panelli Teknik Stüdyo Referans Tablosu · Hemingway Buzdağı (`1/8` / `7/8`) ve Tekrar Kuralı Hikayeleştirmesi*

[![Agent Skill](https://img.shields.io/badge/Agent_Skill-SKILL.md-111827?style=flat-square&logo=markdown)](SKILL.md)
[![3D FRP Atölyesi](https://img.shields.io/badge/Canlı_3D-Three.js_FRP_Atölyesi-d97706?style=flat-square)](#-canlı-3d-semi-low-poly-frp-karakter-atölyesi)
[![Hikayeleştirme](https://img.shields.io/badge/Hikayeleştirme-Hemingway_Buzdağı_%2B_Tekrar_Kuralı-2563eb?style=flat-square)](#-altın-standart-hikayeleştirme-hemingway-buzdağı-ve-tekrar-kuralı)
[![Bölgesel Modüller](https://img.shields.io/badge/Modüller-TR_(Derin)_%7C_US_%7C_UK_%7C_CN-059669?style=flat-square)](references/regional-modules.md)
[![Lisans: MIT](https://img.shields.io/badge/Lisans-MIT-4b5563?style=flat-square)](LICENSE)

[**Neden Persona?**](#-neden-bu-skill-var-yapay-asistan-tonunu-bitirmek) · [**3D FRP Atölyesi**](#-canlı-3d-semi-low-poly-frp-karakter-atölyesi) · [**5 Aşamalı İş Akışı**](#️-5-aşamalı-insancıllaştırma-hattı) · [**Buzdağı ve Tekrar Kuralı**](#-altın-standart-hikayeleştirme-hemingway-buzdağı-ve-tekrar-kuralı) · [**8 Panelli Teknik Şema**](#-8-panelli-teknik-stüdyo-referans-tablosu-standardı) · [**4 Karakter Vitrini**](#-karakter-tabloları-ve-diyalog-vitrini) · [**Pratik Komutlar**](#-pratik-türkçe-komutlar-ve-örnek-akış) · [**Kurulum**](#-kurulum)

</div>

---

## 🧠 Neden Bu Skill Var? *"Yapay Asistan Tonunu"* Bitirmek

Günümüz yapay zeka video modelleri (**Veo 3, Sora, Kling, Runway Gen-4, Wan, HeyGen**) tek tek kirpikleri bile çizebiliyor; ancak üretilen karakterlerin %95'i konuşmaya başladığı ilk üç saniyede yapaylığını ele veriyor.

Sorun görüntü çözünürlüğü değil; **Yardımsever Asistan Dili**, **Dublaj Türkçesi**, **Her Şeyi Açıkça Anlatan Sığ Metinler** ve **Planlar Arası Görsel Kimlik Kaymasıdır**:

| Standart Yapay Zeka Promptlarının Ürettiği ❌ | `persona` Sisteminin İnşa Ettiği ✅ |
|---|---|
| **Aşırı Açıklamacı Dil (%0 Alt Metin):** Karakter tüm geçmişini, duygusunu ve ana fikri kendi ağzıyla anlatır (*"15 yıllık bir mühendis olarak bu durum beni çok üzüyor..."*). | **Hemingway Buzdağı (`1/8` Görünen · `7/8` Gizlenen):** Ajan `7/8`'lik yarayı ve alt hikayeyi arka planda tutar, karakterin bunu açıkça söylemesini *yasaklar*; duygu `1/8`'lik somut nesneye, tek bir sayıya ve yarım saniyelik suskunluğa yüklenir. |
| **Eş Anlamlı Kelime Değiştirme ve Dublaj Dili:** *"Günün sonunda harika bir deneyim sunuyor"* gibi çeviri kokan cümleler ve sözlükten eş anlamlı kelime çevirme (*"basit → sade → yalın"*). | **Tekrar Kuralı Altın Standardı ve Derin `TR` Modülü:** Eş anlamlıya kaçmadan **tek bir somut odak kelimeyi** **3 Adımlı Kurgu (`Yerleştirme → Gerilim → Ters Köşe Final`)** ile vurur; devrik ve zamirsiz gerçek konuşma ritmi kurar. |
| **Düz Sıfat Listeleri:** *"Zeki, samimi, 30 yaşında mühendis"* promptu iç çatışmasız stok reklam gülüşü üretir. | **Ters Kişilik Anketi + Jung Gölgesi:** Mesleki takıntılardan, kamera açılınca takılan **Persona Maskesinden** ve sabrı taştığında açığa çıkan **Gölge** çatışmasından geriye doğru inşa edilir. |
| **Tek Portreden Video Kayması:** Dramatik renkli ışıklar ve eksik boy/makro verisi yüzünden plan değiştiğinde karakterin boyu, gözenekleri, göz rengi ve ayakkabısı bozulur. | **8 Panelli Teknik Stüdyo Referans Tablosu:** Sol kenarda `0–200 cm` metrik boy cetveli, 3 açı tam boy, 85mm yakın portre, 100mm makro cilt/göz/saç çizgisi ve 4'lü materyal renk kartelası. |

---

## 🎲 Canlı 3D Semi-Low-Poly FRP Karakter Atölyesi

`persona`, hazır kalıplara bağlı kalmadan sıfırdan karakter kurabileceğiniz, her ayarın anında canlı olarak güncellendiği etkileşimli **Three.js 3D Semi-Low-Poly FRP Karakter Atölyesi** ([`studio/index.html`](studio/index.html)) ile birlikte gelir:

<img src="assets/studio-preview-tr.png" alt="Persona 3D Semi-Low-Poly FRP Karakter Atölyesi ve Tam 360° Renk Seçici (Türkçe Arayüz)" width="100%" />

### Hazır Şablon Olmadan Canlı 3D Stüdyoda Neler Özelleştirilebilir?
- **Etkileşimli Three.js 3D Semi-Low-Poly Stüdyo:** Karakteri fareyle `360°` döndürün, tekerlekle yakınlaştırın veya **5 kamera açısına (`01 ÖN`, `45° AÇI`, `02 PROFİL`, `03 ARKA`, `04 PORTRE`)** ve otomatik tura (`⟳`) geçin. **3D Vücut Yapısı (Erkek / Kadın / Nötr)**, **Yaş (`18–85`)**, **Boy (`145–205 cm` — arkasındaki 3D metrik duvar ve kırmızı boy lazeriyle)**, **Omuz Genişliği**, **Mimik Tonu**, **5 Farklı 3D Saç Kesimi**, **4 Gözlük**, **4 Sakal/Bıyık** ve **4 Eldeki 3D Obje** (*Rubik Küpü, Pirinç Kumpas, İnce Belli Çay, Saha Defteri*) anında 3D heykele yansır.
- **Tam `360°` Renk Skalası + Gerçekçi Makrolar (`05–08`):** Etkileşimli **2B Doygunluk–Parlaklık Tuvali + `360°` Gökkuşağı Ton Çubuğu + canlı HEX / HSL / RGB** ile 6 bağımsız alanda (**Ten Rengi**, **Göz İrisi**, **Saç Rengi**, **Dış Kıyafet**, **İç Katman**, **Aksesuar / Bot**) sınırsız renk seçin. Her ton hem 3D karakteri hem de alttaki **100mm Cilt, Göz İrisi, Saç Çizgisi ve Dokuma Kumaş Paletini** eşzamanlı günceller.
- **Otomatik + Manuel FRP Karakter Özellikleri ve Karakter Radarı:** İstediğiniz **Jung Arketipi × İkincil Arketip (`%15–%45`)** oranını kurun veya **6 FRP Özelliğini** (`MASKE`, `GÖLGE`, `ZANAAT`, `İRONİ`, `ŞEFKAT`, `TEMPO`) doğrudan sürükleyip **Altıgen Karakter Radarını** canlı izleyin.
- **Özgür Persona Özellikleri, Takıntı ve `7/8` Alt Hikaye:** İstediğiniz özel persona maskesi özelliğini yazıp ekleyin, takıntıyı, el objesini, görünmeyen `7/8` alt hikayeyi ve tekrar kuralı odak kelimesini belirleyin—veya tek tıkla **`🎲 Her Şeyi Otomatik Üret`** ile sıfırdan özgün bir 3D karakter oluşturun.
- **Tek Tıkla Fotogerçekçi AI Tablo + Anında Çıktılar:** Her değişiklik **`/persona oluştur` komutunu**, **8 Panelli Teknik Stüdyo Promptunu** ve **FRP Karakter Dosyasını** eşzamanlı yazar; isterseniz **`✨ Gerçek AI Tablo Üret`** (kendi Gemini AI Studio veya OpenAI anahtarınızla, tamamen tarayıcı içi) ile 3D tasarımınızın fotogerçekçi 8 panelli tablosunu doğrudan panoya indirebilirsiniz.

👉 **[Canlı 3D FRP Karakter Atölyesini Aç (`canerapis.github.io`)](https://canerapis.github.io/Persona-Skill/studio/?lang=tr)**

```bash
# Veya klonladıktan sonra çevrimdışı Türkçe arayüzle açmak için:
open "studio/index.html?lang=tr"
```

---

## ⚙️ 5 Aşamalı İnsancıllaştırma Hattı

```mermaid
flowchart LR
    S1["1. Aşama<br/>Ters Kişilik Anketi<br/>(Takıntılar ve Kamera Kalkanı)"] --> S2["2. Aşama<br/>12 Jung Arketipi<br/>(Maske vs. Gölge + FRP Özellikleri)"]
    S2 --> S3["3. Aşama<br/>Kültürel Kalibrasyon<br/>(Derin TR / US / UK / CN)"]
    S3 --> S4["4. Aşama<br/>8 Panelli Stüdyo Tablosu<br/>(cm Cetveli · Tam Boy · Makrolar)"]
    S4 --> S5["5. Aşama<br/>Buzdağı ve Tekrar Hikayesi<br/>(1/8 Alt Metin ve Ters Köşe Final)"]
```

| Aşama | Referans Modülü | İnşa Ettiği Katman |
|---|---|---|
| **1. Aşama** | [`reverse-questionnaire.md`](references/reverse-questionnaire.md) | **Ters Kişilik Anketi:** Klasik kişilik testlerindeki idealize sıfatlar yerine 7 ters soruyla karakterin sabrını taşıran takıntıları, kayıt ışığı savunmasını, `0.8` saniyelik duraksama alışkanlığını ve kör noktalarını çıkarır. |
| **2. Aşama** | [`jungian-archetypes.md`](references/jungian-archetypes.md) | **12 Jung Arketipi + Gölge + Özel Bükme:** **Persona (Kamera Maskesi)** ile **Gölge (Bastırılmış Tepki)** çatışmasını kurar; ana arketipi kullanıcının isteğine göre `%15–%35` ikincil arketiple büker ve kesin **Kırılma Noktasını** tanımlar. |
| **3. Aşama** | [`regional-modules.md`](references/regional-modules.md) | **Kültürel ve Bedensel Kalibrasyon:** Derinleştirilmiş **`TR`** modülü ile dublaj kalıplarını yasaklar; zamir düşürmeyi, devrik cümleleri, bakış kaçırma yönlerini ve mikro-jestleri sabitler. |
| **4. Aşama** | [`character-sheet-template.md`](references/character-sheet-template.md) | **8 Panelli Teknik Stüdyo Referans Tablosu:** `REFERENCE SHEET: SUBJECT {KOD}-{YAŞ}` mimarisinde metrik `cm` boy cetveli, 3 açı tam boy, yakın ön portre, makro cilt/göz/saç çizgisi ve 4'lü materyal paleti üretir. |
| **5. Aşama** | [`storytelling-gold-standard.md`](references/storytelling-gold-standard.md) | **Hemingway Buzdağı ve Tekrar Kuralı Hikayeleştirmesi:** `7/8` görünmeyen alt hikayeyi `1/8` söylenen kısımdan ayırır, yalın **Odak Kelimeyi** 3 adımlı tekrarla işler ve zaman kodlu video senaryosu yazar. |


### 6. Aşama · Yaşayan Zihin (tekrar eden karakterler)

| Aşama | Referans Modülü | Ne Kurar |
|---|---|---|
| **6. Aşama** | [`mind-architecture.md`](references/mind-architecture.md) | **Yaşayan Zihin ve Bölümler Arası Süreklilik:** bilinç/bilinçdışı ayrımı (karaktere nedeni değil yalnız etkisi verilir), duygu ve sürprizle ağırlıklandırılan bellek, uykuda pekiştirme, unutma ve yeniden yazma, simetrik olmayan ilişkiler, kanıta dayalı yavaş kişilik değişimi (TESSERA); Jung'un kompleks, öteki yarı ve bireyleşme kavramları ile Freud'un id-süperego-ego'su açıkça "yorumlayıcı çerçeve" etiketiyle. Geçmiş uydurulmaz; hiçbir şey dikte edilmez: her çekirdek karakterin kendi yazar modeline öneri olarak sunulur. |

Bölüm döngüsü: **Uyanış → Beklenti → Yaşantı → İzlenim → Uyku.** Komutlar: `/persona zihin`, `/persona uyandır`, `/persona uyku`. Modellerin okuduğu zihin dosyaları İngilizce yazılır; Türkçe kopyalar yalnız kontrol içindir. Örnek: [`examples/en/living-mind-sample.md`](examples/en/living-mind-sample.md).

---

## 🧊 Altın Standart Hikayeleştirme: Hemingway Buzdağı ve Tekrar Kuralı

Görsel olarak kusursuz bir karakter bile kendi duygusunu açıkça anlatmaya başladığı anda yapaylaşır.

```text
                     ▲
                    / \        BUZDAĞININ GÖRÜNEN 1/8'İ (KAMERADA SÖYLENEN VE OYNANAN)
                   /   \       • Somut nesneler, net sayılar, eldeki fiziksel obje
                  / 1/8 \      • 0.5 sn göz kaçırma, yarıda kesilen cümle, ölçülü alay
~~~~~~~~~~~~~~~~~/~~~~~~~\~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
                /         \
               /           \   BUZDAĞININ GÖRÜNMEYEN 7/8'İ (DİYALOGDA ASLA SÖYLENMEZ)
              /     7/8     \  • Geçmişteki yara, gurur, yas veya asıl dert
             /   GİZLİ KISIM \ • O objeyi neden sakladığı; itiraf edemediği korkusu
            /_________________\• Adı hiç anılmadan her duraksamaya ağırlık verir
```

1. **4 Temel Eksiltme Kuralı (`1/8` / `7/8`):** Karakterin ağzından *"çok üzüldüm / tutkuluyum"* gibi doğrudan duygu adları, *"20 yıllık tecrübemle"* gibi özgeçmiş cümleleri ve sonda ders veren özet cümleleri kesilir; duygu karakterin elindeki nesneyle kurduğu temasa aktarılır.
2. **Tekrar Kuralı Altın Standardı (*Odak Kelime + 3 Adımlı Kurgu*):** Yapay zekanın eş anlamlı kelimelerle yaptığı sahte çeşitlilik (*"ezberlemiş → çalışmış → hazırlanmış"*) yasaklanır. Tek bir yalın **odak kelime** seçilir ve **1. Yerleştirme → 2. Gerilim → 3. Ters Köşe Final** kurgusuyla son adımda anlamı ters yüz edilerek vurulur:

| ❌ Standart Yapay Zeka Hikayesi (*Aşırı Açıklama + Eş Anlamlılar*) | ✅ `persona` Buzdağı + Tekrar Kuralı Hikayesi (*`SUBJECT OO-57`*) |
|---|---|
| *"Dün seçmelere genç bir oyuncu geldi. Otuz yıllık dramaturg tecrübemle aşırı hazırlığının arkasında büyük bir kaygı sakladığını hemen anladım. Performansı çok mekanik, katı ve fazla çalışılmıştı. Sonunda rahatlayıp kırılganlığını gösterdiğinde gerçek sanatın kusurlarda saklı olduğunu bir kez daha hatırladım."* | *"Dün yirmi iki yaşında bir çocuk geldi seçmeye... Kapıdan girişini **ezberlemiş**. Sandalyeye oturuşunu **ezberlemiş**, gülüşünün hangi hecede biteceğini bile **ezberlemiş** çocuk. `[kırmızı gözlüğünün arkasından yarım saniye susar, gümüş yüzüğünü çevirir]` Dedim ki, 'Dur—baştan alma. Cebindeki ne o buruşuk?' Büfeden aldığı peçeteyi silgi gibi sıkmış avucunda, parmakları bembeyaz... `[sesi yarım ton yumuşar]` İşte o peçeteyi masaya koyarken söylediği ilk cümle var ya—onu **ezberlememiş** bak. Orada başladı oyun."* |

---

## 📐 8 Panelli Teknik Stüdyo Referans Tablosu Standardı

```text
+---------------------------------------------------------------------------------------------------+
| +                         REFERENCE SHEET: SUBJECT {BAŞ_HARFLER}-{YAŞ}                          + |
+------+--------------------+--------------------+--------------------+-----------------------------+
|200cm | 01. FULL-BODY      | 02. FULL-BODY      | 03. FULL-BODY      | 04. FRONTAL CLOSE-UP        |
|  ..  | FRONT VIEW         | RIGHT SIDE PROFILE | BACK VIEW          | PORTRAIT                    |
|174cm | Metrik cm cetveline| Tam 90° sağ profil:| Tam boy arka duruş,| Persona × Bükme mimiğini    |
|  ..  | hizalı tam boy ön  | duruş, kumaş dökümü| saç arkası, omuz   | taşıyan çift genişlikte     |
|  ..  | görünüm + obje     | ve ayakkabı tabanı | ve ceket kesimi    | 85mm yakın portre           |
| 0 cm |                    |                    |                    |                             |
+------+--------------------+----+---------------+-------+------------+--------------+--------------+
| 05. SKIN TEXTURE               | 06. EYE COLOR         | 07. HAIRCUT & HAIRLINE    | 08. COLOR    |
| 100mm makro gerçek gözenek,    | 100mm makro iris lifi,| Alın saç çizgisi, dip     | PALETTE      |
| kırışıklık, ben, gamze veya    | ışık yansıması, kirpik| rengi geçişi ve doğal     | 4 dokulu     |
| sakal kökü (sıfır filtre)      | ve kaş dokusu         | bukle/dalga yapısı        | renk karesi  |
+--------------------------------+-----------------------+---------------------------+--------------+
```

---

## 🎬 Karakter Tabloları ve Diyalog Vitrini

Yaşları **31 ile 68**, boyları **160 cm ile 193 cm** arasında değişen dört tam `persona` öznesi.  
*(Tam Türkçe karakter dosyaları: [`examples/tr/ornek-karakter.md`](examples/tr/ornek-karakter.md) ve [`examples/tr/karakter-ansambli.md`](examples/tr/karakter-ansambli.md)).*

### 1. Kuzey Karbonlu (`SUBJECT KK-31`) — `Yaratıcı [%65] × Soytarı [%35]`
*31 · `174 cm` · Gömülü Sistem Mühendisi ve Bağımsız Donanım Üreticisi · Moda, Kadıköy · Tam Dosya: [`examples/tr/ornek-karakter.md`](examples/tr/ornek-karakter.md)*

<img src="assets/tablo-kuzey-karbonlu.png" alt="REFERENCE SHEET: SUBJECT KK-31 — Kuzey Karbonlu" width="100%" />

- **Görünmeyen `7/8` Alt Hikaye *(Söylenmez)*:** Mühendislik onuru yüzünden yüksek maaşlı şişirme abonelik yazılımlarını reddetti; şirketlerin basit bir röle kodu için ailelerden aylık kira kesmesini saygısızlık saydığı için sabaha karşı 5'e kadar uyumayıp ücretsiz yama yazdı.
- **Kameraya Yansıyan `1/8` Monolog (Odak Kelime: `"kırk satır"`):**
  > *"Kutunun üstüne 'Derin Öğrenme Tabanlı Akıllı Termostat' basmışlar... `[şeffaf gözlüğün arkasından yukarı-sola bakar, Rubik küpünü bir tık çevirir]` Dün gece uyku tutmadı, söktüm yazılımını—bildiğin tek dosya, **kırk satır** `if-else` yazmışlar. Koca kutunun içinde toplam **kırk satır** bak. Ve o **kırk satır** çalışsın diye her ay dokuz dolar bulut kirası kesiyorlar. Sabah beş gibi lokal yamasını attım GitHub'a—**on iki satır** falan tuttu, biraz çirkin oldu ama internetsiz çalışıyor."*

---

### 2. Neriman Neonzade (`SUBJECT NN-34`) — `Hükümdar [%70] × Asi [%30]`
*34 · `176 cm` · Bağımsız Marka Kültürü Eleştirmeni ve Kreatif Direktör · Beyoğlu · Tam Dosya: [`examples/tr/karakter-ansambli.md`](examples/tr/karakter-ansambli.md)*

<img src="assets/tablo-neriman-neonzade.png" alt="REFERENCE SHEET: SUBJECT NN-34 — Neriman Neonzade" width="100%" />

- **Görünmeyen `7/8` Alt Hikaye *(Söylenmez)*:** Yanıltıcı bir kampanyaya imza atmayı reddedip küresel ajanstan ayrıldı; kötü işlerin kendisini ne kadar yaraladığını kimse görmesin diye sert ve mesafeli bir kabuk örer.
- **Kameraya Yansıyan `1/8` Monolog (Odak Kelime: `"güvenli"`):**
  > *"Altı ay danışmanlık faturası, dört fokus grup... doksan yıllık armayı silmişler çünkü yönetim kurulu **güvenli** bir şey istemiş. `[yarım saniye susar, sol kaşı hafif kalkar]` Bej zemin—**güvenli**. Köşesiz küçük harf font—**güvenli**. Şimdi raftaki diğer kırk fason yulaf sütü kutusundan ayırt edemiyorsun hangisi kimdi. Çok pahalıya patlıyor bazen bu **güvenli** dedikleri şey."*

---

### 3. Hikmet Febiloğlu (`SUBJECT HF-68`) — `Bilge [%75] × İronik Asi [%25]`
*68 · `193 cm` · Emekli Karşılaştırmalı Filolog, Sözlükbilimci ve El Yazması Arşivcisi · Kuzguncuk · Tam Dosya: [`examples/tr/karakter-ansambli.md`](examples/tr/karakter-ansambli.md)*

<img src="assets/tablo-hikmet-febiloglu.png" alt="REFERENCE SHEET: SUBJECT HF-68 — Hikmet Febiloğlu" width="100%" />

- **Görünmeyen `7/8` Alt Hikaye *(Söylenmez)*:** Artık kimsenin uğramadığı bir el yazması arşivini kırk yıl korudu; uydurma sosyal medya alıntılarının gerçek edebi hafızayı silmesinden sessizce korkuyor.
- **Kameraya Yansıyan `1/8` Monolog (Odak Kelime: `"yetim"`):**
  > *"Geçen gün yine kırk bin kişi paylaşmış—güya o cümleyi Ahmet Hamdi yazmış... `[çenesini hafif eğip altın tel gözlüğünün üstünden bakar]` **Yetim** cümle o azizim; ne sayfa numarası var, ne baskı yılı. İnternette altına imza bulunamayan her **yetim** cümleyi dönüp dolaşıp rahmetli şairlerden birine evlatlık veriyorlar. `[cebindeki dolmakaleme parmak ucuyla dokunur]` Tanpınar sağ olsaydı bu **yetimi** kapıdan içeri almazdı, orası ayrı."*

---

### 4. Oya Opuslugil (`SUBJECT OO-57`) — `Büyücü [%70] × Bakımveren [%30]`
*57 · `160 cm` · Tiyatro Dramaturgu, Oyuncu Koçu ve Seramikçi · Cihangir · Tam Dosya: [`examples/tr/karakter-ansambli.md`](examples/tr/karakter-ansambli.md)*

<img src="assets/tablo-oya-opuslugil.png" alt="REFERENCE SHEET: SUBJECT OO-57 — Oya Opuslugil" width="100%" />

- **Görünmeyen `7/8` Alt Hikaye *(Söylenmez)*:** 22 yaşındayken korkusunu her nefesi ezberleyerek sakladığı günleri unutmadığı için, kamera önündeki sahte spiker sesini iki saniyede yakalayıp şefkatli bir dobralıkla bozar.
- **Kameraya Yansıyan `1/8` Monolog (Odak Kelime: `"ses"`):**
  > *"Kayıt ışığı yandığı saniye niye spiker gibi dikleşiyorsun mesela? `[başını hafif yana eğer, kırmızı gözlüğünün arkasından gülümser]` Kime satıyoruz o ütülü **sesi** şu an? Hiç nefesi kesilmeyen bir **sese** kimse inanmaz ki. Yorulmuşsun işte—bırak **sesin** biraz çatallansın, cümlenin fiilini unut ortada... karşıdaki de bir insanla konuştuğunu anlasın canım."*

---

## ⚡ Pratik Türkçe Komutlar ve Örnek Akış

Ajanınıza uzun açıklamalar yazmak yerine doğrudan aşağıdaki Türkçe kısa komutları verebilirsiniz (tüm çıktılar **%100 Türkçe** üretilir):

| Türkçe Komut | Ne Zaman Kullanılır? | Ürettiği Çıktı |
|---|---|---|
| **`/persona oluştur <özet>`** | Tek satırdan uçtan uca karakter kurmak | **1'den 5. aşamaya tam dosya**, 8 panelli `REFERENCE SHEET` promptu ve Buzdağı + Tekrar Kuralı video monoloğu. |
| **`/persona önizleme [karakter]`** | FRP arayüzünde yaş, boy, renk ve özellik seçmek | Yaş, `cm` boy silüeti, tam 360° renk seçici, 6 FRP özelliği, Persona maskesi, takıntı ve `7/8` alt hikaye düzenlenebilen **Özgür FRP Panelini** açar. |
| **`/persona anket [fikir]`** | Soru-cevapla adım adım karakter tasarlamak | Önce **4 Temel Ters Kişilik Sorusunu** sorar, yanıtlarınıza göre karakteri inşa eder. |
| **`/persona hikaye <karakter> \| <konu>`** | 30–60 saniyelik çarpıcı kamera önü hikaye yazmak | **`7/8` Gizli vs `1/8` Görünen Buzdağı Haritası** + **3 Adımlı Tekrar Kuralı** + zaman kodlu çekim senaryosu. |
| **`/persona insancıllaştır <metin>`** | Yapay / dublaj kokan hazır metni düzeltmek | Aşırı açıklamaları keser, dublaj kalıplarını temizler, odak kelime tekrarı ekleyip **Önce / Sonra** tablosu sunar. |
| **`/persona tablo <karakter>`** | Yalnızca görsel süreklilik tablosu almak | `0–200 cm` cetvelli, 3 tam boy + yakın portre + makro cilt/göz/saç + 4'lü renk paletli **8 panelli stüdyo promptu**. |
| **`/persona bük <A> x <B> [kısıt]`** | İki Jung arketipini özel kısıtla harmanlamak | Özel arketip karışımını (`Bakımveren x Hükümdar` vb.), Maske/Gölge çatışmasını ve **Kırılma Noktasını** çıkarır. |

### Adım Adım Örnek Komut Kullanımı: `/persona hikaye`

**1. Ajanınıza Yazdığınız Komut:**
```text
/persona hikaye 52 yaşında İzmirli emekli deniz motorları ustası (Yaratıcı x Sıradan İnsan, 179 cm) | Rahmetli ortağından kalan paslı tork anahtarını koleksiyoncuya neden satmadığı
```

**2. `persona` Motorunun Kurguladığı Çıktı:**
- **Görünmeyen `7/8` *(Asla Söylenmez)*:** *Ortağı İsmail iki kış önce vefat etti; kiraya sıkışık olmasına rağmen o anahtarı satmak tersanedeki yılların bittiğini kabul etmek gibi geliyor.*
- **Görünen `1/8` + Odak Kelime (`"ayar"`):**
  - **1. Adım (Yerleştirme):** Koleksiyoncunun Alman malı eski anahtara iyi nakit verdiğini ama aletin **ayarının** iki milim kaçık olduğunu söyler.
  - **2. Adım (Gerilim):** Başparmağındaki yağı bezle silerken **`ayarı kaçık`** lafını eş anlamlıya kaçmadan tekrarlar; bozuk aleti satmanın esnaflığa sığmayacağını iddia eder.
  - **3. Adım (Ters Köşe Final):** Yan tezgahın üstündeki boş çiviye yarım saniye gözü kayar: *"Hem onun elinin **ayarına** alışık o... başkasının elinde sıyırır şimdi civatayı. Dursun orada."* — **Ölüm ya da yas kelimesi tek bir kez bile geçmez; izleyici buzdağının görünmeyen `7/8`'inin tamamını hisseder.**

---

## 📦 Kurulum

**Claude Code**, **Antigravity**, **Gemini CLI**, **Cursor**, **Windsurf** ve **OpenAI Codex** ile doğrudan uyumludur:

```bash
# Seçenek 1: skills CLI ile tek satırda kurulum (Önerilen)
npx skills add canerapis/Persona-Skill

# Seçenek 2: Claude Code global skills klasörüne klonlama
git clone https://github.com/canerapis/Persona-Skill.git ~/.claude/skills/persona

# Seçenek 3: Antigravity / Gemini CLI skills klasörüne klonlama
git clone https://github.com/canerapis/Persona-Skill.git ~/.gemini/skills/persona
```

---

## 🗂️ Klasör ve Dosya Mimarisi

```text
persona/
├── SKILL.md                                  # Ana skill yönergesi + Komut Yönlendirici + Dil Ayrımı Kuralı
├── README.md                                 # %100 İngilizce dokümantasyon, vitrin ve komutlar
├── README.tr.md                              # %100 Türkçe dokümantasyon, vitrin ve komutlar
├── LICENSE                                   # MIT Açık Kaynak Lisansı
├── .gitignore                                # Çalışma alanı ignore kuralları
├── studio/
│   └── index.html                            # Özgür FRP Karakter Atölyesi ve 360° Renk Seçici (TR / EN)
├── assets/
│   ├── hero-banner.jpg                       # Proje kapak görseli
│   ├── studio-preview-tr.png                 # FRP Karakter Atölyesi ekran görüntüsü (Türkçe mod)
│   ├── studio-preview-en.png                 # FRP Karakter Atölyesi ekran görüntüsü (İngilizce mod)
│   ├── tablo-kuzey-karbonlu.png              # 8 Panelli Referans Tablosu: SUBJECT KK-31 (174 cm)
│   ├── tablo-neriman-neonzade.png            # 8 Panelli Referans Tablosu: SUBJECT NN-34 (176 cm)
│   ├── tablo-hikmet-febiloglu.png            # 8 Panelli Referans Tablosu: SUBJECT HF-68 (193 cm)
│   └── tablo-oya-opuslugil.png               # 8 Panelli Referans Tablosu: SUBJECT OO-57 (160 cm)
├── references/
│   ├── reverse-questionnaire.md              # 1. Aşama: 7 Ters Kişilik Anketi sorusu ve kısıt kuralları
│   ├── jungian-archetypes.md                 # 2. Aşama: 12 Jung Arketipi + Gölge + Persona çatışma matrisi
│   ├── regional-modules.md                   # 3. Aşama: TR (derin), US, UK, CN konuşma ve mikro-jest kodları
│   ├── character-sheet-template.md           # 4. Aşama: 8 panelli REFERENCE SHEET teknik şablonu
│   └── storytelling-gold-standard.md         # 5. Aşama: Hemingway Buzdağı (1/8 / 7/8) ve Tekrar Kuralı
└── examples/
    ├── tr/
    │   ├── ornek-karakter.md                 # %100 Türkçe 5 aşamalı tam dosya (SUBJECT KK-31)
    │   └── karakter-ansambli.md              # %100 Türkçe ansambl dosyaları (NN-34, HF-68, OO-57)
    └── en/
        ├── sample-character.md               # %100 İngilizce 5 aşamalı tam dosya (SUBJECT KK-31)
        └── character-ensemble.md             # %100 İngilizce ansambl dosyaları (NN-34, HF-68, OO-57)
```

---

## 🤝 Katkı ve Lisans

Yeni kültürel modüller (`JP`, `DE`, `FR`, `KR`, `LATAM`) ve yeni `REFERENCE SHEET` karakter dosyaları için Pull Request gönderebilirsiniz. [MIT Lisansı](LICENSE) altında açık kaynak olarak yayınlanmıştır.
