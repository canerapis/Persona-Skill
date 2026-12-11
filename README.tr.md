<div align="center">

[**🇬🇧 English (`README.md`)**](README.md) · **🇹🇷 Türkçe**

<br/>

<img src="assets/hero-banner.jpg" alt="Persona — Jung Gölgesi, 8 Panelli Stüdyo Referans Tabloları ve Hemingway Buzdağı Hikâyeleştirmesi ile Yapay Zekâ Video Karakterleri" width="100%" />

# `persona`

**Yapay zekâ gibi konuşmayan video karakterleri kurmak için açık kaynak bir agent skill'i.**  
*Ters Kişilik Anketi · 12 Jung Arketipi + Gölge · Bölgesel Konuşma Kalibrasyonu · 8 Panelli Stüdyo Referans Tablosu · Hemingway Buzdağı ve Tekrar Kuralı · Tekrar eden karakterler için Yaşayan Zihin*

[![Agent Skill](https://img.shields.io/badge/Agent_Skill-SKILL.md-111827?style=flat-square&logo=markdown)](SKILL.md)
[![Atölye](https://img.shields.io/badge/Karakter_Testi-Persona_Atölyesi-2b56c5?style=flat-square)](#-persona-atölyesi-karakter-testi)
[![Hikâyeleştirme](https://img.shields.io/badge/Hikâye-Buzdağı_%2B_Tekrar-2563eb?style=flat-square)](#-hikâyeleştirme-buzdağı-ve-tekrar-kuralı)
[![Bölgesel Modüller](https://img.shields.io/badge/Modüller-TR_%7C_US_%7C_UK_%7C_CN-059669?style=flat-square)](references/regional-modules.md)
[![Lisans: MIT](https://img.shields.io/badge/Lisans-MIT-4b5563?style=flat-square)](LICENSE)

[**Neden**](#-neden-bu-skill-var) · [**Kurulum**](#-kurulum) · [**Hızlı Başlangıç**](#-hızlı-başlangıç) · [**Komutlar**](#-komutlar) · [**Atölye**](#-persona-atölyesi-karakter-testi) · [**Kullanım Senaryoları**](#-kullanım-senaryoları) · [**Aşamalar**](#️-aşamalar) · [**Örnekler**](#-örnekler) · [**İpuçları**](#-ipuçları-ve-sınırlar)

</div>

---

## 🧠 Neden Bu Skill Var?

Bugünün video modelleri (Veo, Sora, Kling, Runway, Wan, HeyGen) kirpikleri tek tek çizebiliyor; yine de yapay zekâ karakterlerinin çoğu konuşmaya başladığı ilk üç saniyede kendini ele veriyor. Sorun çoğu zaman piksel değil, metin ve süreklilik:

| Standart istemlerin ürettiği ❌ | `persona`'nın kurduğu ✅ |
|---|---|
| **Her şeyi açıklayan dil.** Karakter geçmişini, duygusunu ve hikâyenin ana fikrini kendi ağzıyla anlatır (*"On beş yıllık bir mühendis olarak bu beni çok üzüyor..."*). | **Hemingway Buzdağı.** Ajan görünmeyen `7/8`'i (yara, gurur, sebep) bilir ama söylenmesini yasaklar; söylenen `1/8` bunu somut nesnelerle, sayılarla ve duraklarla taşır. |
| **Eş anlamlı kelime döngüsü ve kompozisyon ritmi.** *"basit → sade → yalın"*, *"Bu sadece X değil, aynı zamanda Y."* | **Tekrar Kuralı.** Tek bir yalın odak kelime üç adımda tekrarlanır (`Yerleştirme → Gerilim → Ters Köşe`); son tekrar anlamını değiştirir. |
| **Düz sıfatlar.** *"Zeki, güler yüzlü 30 yaşında mühendis"* stok fotoğraf gülümsemesine dönüşür. | **Önce sürtünme.** Karakter küçük takıntılardan, kamera savunmalarından ve istemsiz bir **Gölge sızıntısından** geriye doğru kurulur; Jung arketipleriyle harmanlanır. |
| **Planlar arası görsel kayma.** Tek bir loş portre modele dayanak vermez; boy, cilt, göz ve ayakkabı kesmeden kesmeye değişir. | **8 Panelli Stüdyo Referans Tablosu.** `0–200 cm` boy cetveli, üç tam boy görünüm, yakın portre, cilt/göz/saç çizgisi makroları ve 4'lü renk paleti. |
| **Bölümler arası unutkanlık.** Tekrar eden bir sunucu her seferinde başka biridir. | **Yaşayan Zihin.** Solup pekişen anılar, kayan ilişkiler, yalnız kanıtla ve yavaşça değişen kişilik. |

---

## 📦 Kurulum

`SKILL.md` skill'lerini okuyan her ajanla çalışır: **Claude Code**, **Gemini CLI / Antigravity**, **Cursor**, **Windsurf**, **OpenAI Codex**.

```bash
# Seçenek 1: skills CLI (önerilen)
npx skills add canerapis/Persona-Skill

# Seçenek 2: Claude Code (genel skills klasörü)
git clone https://github.com/canerapis/Persona-Skill.git ~/.claude/skills/persona

# Seçenek 3: Gemini CLI / Antigravity
git clone https://github.com/canerapis/Persona-Skill.git ~/.gemini/skills/persona
```

Yalnız bir projede kullanmak için o projenin skills klasörüne klonlayın (Claude Code'da `.claude/skills/persona`). Derleme adımı ya da bağımlılık yoktur; atölye tek bir HTML dosyasıdır.

---

## 🚀 Hızlı Başlangıç

Kurduktan sonra ajanınızla her zamanki gibi konuşun; ister bir komut kullanın, ister ne istediğinizi anlatın. Skill, referans dosyalarını yalnız ilgili aşamaya gelince yükler.

```text
/persona oluştur 44 yaşında, gece vardiyasında çalışan bir acil servis hemşiresi; hastane efsanelerini anlatan kısa bir video dizisi sunuyor
```

Tek seferde şunlar gelir:

1. **Sürtünme profili:** ters anketten çıkan takıntılar, kamera önündeki savunma biçimi, duraksama alışkanlığı.
2. **Arketip karışımı:** örneğin `Bakımveren %70 × Asi %30`; Persona maskesi, Gölge ve kesin **kırılma noktası**.
3. **Konuşma kalibrasyonu:** seçilen bölgeye göre cümle yapısı, söylem parçacıkları, bakış kaçırma, yasaklı kalıplar.
4. **Görsel modelinize yapıştırmaya hazır 8 panelli tablo istemi.**
5. **30–60 saniyelik metin:** Buzdağı ayrımı ve üç adımlı odak kelimeyle, zaman kodlu, görselden videoya plan istemiyle birlikte.

Birlikte tasarlamak isterseniz `/persona anket` ile başlayın; ajan bir şey kurmadan önce dört temel soru sorar.

> **Dil kuralı.** Çıktıda diller karışmaz. Türkçe komutlar %100 Türkçe, İngilizce komutlar (`/persona new`, `/persona story`, …) %100 İngilizce sonuç verir. Yalnız 4. aşamadaki kod bloğunda görsel modellerin ihtiyaç duyduğu ham İngilizce terimler kalır.

---

## ⚡ Komutlar

Tam yönlendirme tablosu [`SKILL.md`](SKILL.md#practical-quick-commands-command-router) içindedir.

| Türkçe | İngilizce | Ne yapar |
|---|---|---|
| **`/persona oluştur <özet>`** | `/persona new <brief>` | 1'den 5'e bütün aşamaları çalıştırır: karakter dosyası, 8 panelli tablo istemi, Buzdağı + Tekrar metni. |
| **`/persona anket [fikir]`** | `/persona interview [idea]` | Dört temel ters soruyu sorar, cevaplarınızı bekler, sonra 2–5. aşamaları kurar. |
| **`/persona bük <A> x <B> [kısıt]`** | `/persona bend <A> x <B> [twist]` | Yalnız 2. aşama: özel arketip karışımı (ör. `Bakımveren x Asi`), maske, Gölge ve kırılma noktası. |
| **`/persona tablo <karakter>`** | `/persona sheet <character>` | Yalnız 4. aşama: kopyalanmaya hazır `REFERENCE SHEET: SUBJECT {KOD}-{YAŞ}` istemi. |
| **`/persona hikaye <karakter> \| <konu>`** | `/persona story <char> \| <topic>` | Yalnız 5. aşama: Buzdağı haritası, üç adımlı tekrar ve zaman kodlu metin. |
| **`/persona insancıllaştır <metin>`** | `/persona humanize <draft>` | Hazır metni yapaylıktan arındırır: açıklamaları keser, dublaj ve yapay zekâ kalıplarını temizler, odak kelime ve bakış notları ekler, Önce / Sonra tablosu gösterir. |
| **`/persona önizleme [karakter]`** | `/persona preview [char]` | Persona Atölyesi'ni, yani 14 soruluk karakter testini açar (ya da aynı soruları sohbette sorar) ve profili kilitli özet olarak döndürür. |
| **`/persona zihin <karakter>`** | `/persona mind <character>` | 6. aşama: Yaşayan Zihin'i kurar ya da günceller; çekirdeği itiraz için karakterin kendi yazar modeline sunar. |
| **`/persona uyandır <karakter> \| <bölüm>`** | `/persona wake <char> \| <episode>` | 6. aşama: bölüm öncesi uyanış özeti (çekirdek, seçilmiş anılar, ilişki duyguları, ruh hali). |
| **`/persona uyku <karakter> \| <bölüm>`** | `/persona sleep <char> \| <episode>` | 6. aşama: bölüm sonrası uyku geçişi (puanlama, solma, pekiştirme, ilişki ve kişilik güncellemesi). |

Komutlar kısayoldur, zorunlu değildir. *"Bu metin robot gibi duruyor, düzelt"* demek de aynı insancıllaştırma akışını başlatır.

---

## 🧭 Kullanım Senaryoları

**Reklam, kısa video ya da anlatım için tek seferlik karakter**  
`/persona oluştur <özet>` → 4. aşama istemini görsel modelinize yapıştırın → çıkan tabloyu her video üretiminde referans görsel olarak kullanın → 5. aşama metnini seslendirin.

**Elinizde metin var ama yapay duruyor**  
`/persona insancıllaştır <metni yapıştırın>` → Önce / Sonra tablosuna bakın → isterseniz `/persona hikaye` ile metni tek bir odak kelime etrafında yeniden kurun.

**Karakterin kim olduğuna siz karar vermek istiyorsunuz**  
`/persona anket <fikir>` → soruları cevaplayın → başka bir arketip karışımı denemek için `/persona bük` → `/persona tablo`.

**Tekrar eden sunucu, kadro ya da dizi**  
Karakteri bir kez kurun (`oluştur` ya da `anket`) → `/persona zihin <karakter>` ile Yaşayan Zihin'i oluşturun → her bölümden önce `/persona uyandır <karakter> | <bölüm>` → yazın ve kaydedin → bölümden sonra `/persona uyku <karakter> | <bölüm>`. Arşiv boş başlar; geçmişe dair hiçbir şey uydurulmaz.

**Aynı sahnede birden fazla karakter**  
Her birini ayrı kurun; diyalog yazarken her karaktere ayrı bir yazar modeli verin ki sesler ve motifler birbirine benzemesin.

---

## 🧪 Persona Atölyesi: karakter testi

[`workshop/index.html`](workshop/index.html) karakteri bir kişilik testi gibi kurar: on dört kısa çoktan seçmeli soru, her ekranda bir tane, cevap tek dokunuş. Sorular basit görünür; cevaplar alttaki yapıyı belirler.

<img src="assets/workshop-question-tr.png" alt="Persona Atölyesi: her ekranda tek soru" width="100%" />

| Cevapladığınız | Atölyenin çıkardığı |
|---|---|
| 4 durum sorusu ("Bir odaya girince ilk neyi fark eder?") | Ana ve ikincil Jung arketipi, `%65–85` oranı, maske ve gölge |
| 7 ters anket sorusu | 1. aşamanın `S1–S7` cevapları, kilitli tercih olarak |
| "Sabrı taştığında ne görürüz?" | Kırılma noktası: neyin tetiklediği, bedende ne olduğu, konuşmanın neye döndüğü |
| Her cevap | Altı ayar (`MASKE`, `SIZINTI`, `ZANAAT`, `İRONİ`, `ŞEFKAT`, `TEMPO`) |
| Tempo ve dil ortamı | 3. aşamanın bölgesel konuşma kaydı |

<img src="assets/workshop-result-tr.png" alt="Persona Atölyesi: karakter profili ve yapıştırmaya hazır komut" width="100%" />

- **Sonuç:** karakter profili ve yanında yapıştırmaya hazır `/persona oluştur`, `/persona hikaye` ya da `/persona zihin` komutu; Türkçe ya da İngilizce.
- **Hiçbir şey zorunlu değil:** geçtiğiniz soruyu skill kendisi çıkarır; seçenekler uymuyorsa kendi cevabınızı yazarsınız; her cevabı tek dokunuşla değiştirirsiniz.
- **Rastgele karakter:** bir ad, bir meslek ve tam bir cevap seti atar.
- **Gizli:** tek HTML dosyası, derleme yok, ağ çağrısı yok. Karakterler tarayıcınızda kalır; JSON olarak dışa ve içe aktarılır.

👉 **[Atölyeyi çevrimiçi açın](https://canerapis.github.io/Persona-Skill/workshop/)** ya da yerelde çalıştırın:

```bash
open workshop/index.html          # macOS
xdg-open workshop/index.html      # Linux
```

---

## ⚙️ Aşamalar

```mermaid
flowchart LR
    S1["1. Aşama<br/>Ters Kişilik Anketi"] --> S2["2. Aşama<br/>Jung Arketipleri<br/>Maske ve Gölge"]
    S2 --> S3["3. Aşama<br/>Bölgesel Kalibrasyon<br/>TR / US / UK / CN"]
    S3 --> S4["4. Aşama<br/>8 Panelli Stüdyo Tablosu"]
    S4 --> S5["5. Aşama<br/>Buzdağı ve Tekrar Metni"]
    S5 -. tekrar eden karakterler .-> S6["6. Aşama<br/>Yaşayan Zihin"]
```

| Aşama | Referans | Ne kurar |
|---|---|---|
| **1** | [`reverse-questionnaire.md`](references/reverse-questionnaire.md) | Pohpohlayan kişilik testleri yerine yedi sürtünme sorusu: küçük takıntılar, kamera savunmaları, duraksama alışkanlıkları, kör noktalar, kelime sınırları. Etkileşimli, hızlı çıkarım, kısıt öncelikli ya da öz değerlendirme modları. |
| **2** | [`jungian-archetypes.md`](references/jungian-archetypes.md) | Ana arketip (`%65–85`) ve onu büken ikincil arketip (`%15–35`), Persona maskesi, bastırılmış Gölge, altı değiştirici ve kamera önündeki kesin **kırılma noktası**. |
| **3** | [`regional-modules.md`](references/regional-modules.md) | `TR` (en ayrıntılı modül), `US`, `UK` ve `CN` konuşma yapısı: cümle şekli, ölçülü söylem parçacıkları, bakış kaçırma, mikro jestler ve yapay zekâ kalıbı kara listesi. |
| **4** | [`character-sheet-template.md`](references/character-sheet-template.md) | 8 panelli `REFERENCE SHEET` istemi: nötr fon, düz `5600K` ışık, `85mm`/`100mm` optik, metrik cetvel. |
| **5** | [`storytelling-gold-standard.md`](references/storytelling-gold-standard.md) | Buzdağı ayrımı, dört eksiltme bıçağı, üç adımda tek odak kelime, Önce / Sonra teşhisi, zaman kodlu metin ve görselden videoya plan istemi. |
| **6** | [`mind-architecture.md`](references/mind-architecture.md) | Tekrar eden karakterler için Yaşayan Zihin: bilinç ve yalnız editörün gördüğü bilinçdışı, duygu ve sürprizle ağırlıklanan bellek, uykuda pekiştirme, unutma, simetrik olmayan ilişkiler, kanıta dayalı yavaş kişilik değişimi (TESSERA). Jung ve Freud yalnız açıkça "yorumlayıcı" etiketli katmanlar olarak yer alır. |

**6. aşamanın ilkeleri tek paragrafta.** Karaktere bir şeyin *nedeni değil, etkisi* verilir. Arşiv boş başlar; geçmiş uydurulmaz, yapay zekâ karakteri insan çocukluğu ya da memleket iddia etmez. Hiçbir şey dikte edilmez: önerilen çekirdek karakterin kendi yazar modeline sunulur (*"Burada bir yapay zekâ asistanı değilsin. Kendi sürekliliği olan bir zihinsin."*), kabul edilen itirazlar yeni sürüm olur. Modellerin okuduğu dosyalar İngilizce yazılır; söylenecek sözler doğrudan hedef dilde yazılır, Türkçe kopyalar yalnız kontrol içindir. Bölüm döngüsü: **Uyanış → Beklenti → Yaşantı → İzlenim → Uyku.**

---

## 🧊 Hikâyeleştirme: Buzdağı ve Tekrar Kuralı

Fotogerçekçi bir karakter bile metin kendi duygusunu açıklıyorsa yapay duyulur. Ayrıntılı tarif: [`storytelling-gold-standard.md`](references/storytelling-gold-standard.md).

```text
                     ▲
                    / \        GÖRÜNEN 1/8 (SÖYLENEN VE OYNANAN)
                   /   \       • Somut isimler, tam sayılar, fiziksel nesneler
                  / 1/8 \      • Bakış kaçırma, yarım kalan cümle, kuru alçakgönüllülük
~~~~~~~~~~~~~~~~~/~~~~~~~\~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ SU ÇİZGİSİ
                /         \
               /           \   GİZLİ 7/8 (AJAN BİLİR, ASLA SÖYLENMEZ)
              /     7/8     \  • Yara, gurur, yas, ana fikir
             /    GİZLİ      \ • O nesneyi neden sakladığı, neyi kabul etmediği
            /_________________\• Adı hiç konmadan her duraklamaya baskı yapar
```

1. **Dört eksiltme bıçağı:** duygunun adı konmaz, özgeçmiş sayılmaz, sonda ders verilmez, söylenmeyen duygu konuşanın bir nesneye dokunuşuna taşınır.
2. **Tekrar Kuralı:** tek yalın odak kelime, üç adım ve anlamını ters çeviren son bir tekrar.

| ❌ Standart yapay zekâ monoloğu | ✅ `persona` monoloğu (odak kelime: **"prova"**) |
|---|---|
| *"Dün seçmelere genç bir oyuncu geldi. Otuz yıllık oyunculuk koçluğu deneyimimle, aşırı hazırlığın arkasına derin bir kaygı sakladığını gördüm. Sonunda rahatlayıp gerçek kırılganlığını gösterdiğinde, gerçek sanatın insani kusurdan doğduğunu bir kez daha hatırladım."* | *"Yirmi iki yaşında bir çocuk geldi dün. Kapıyı nasıl açacağının **provasını** yapmış. Katlanır sandalyeye nasıl oturacağının **provasını**... hangi hecede gülümsemeyi keseceğinin bile. `[yarım saniye durur, yüzüğünü bir kez çevirir]` Elinde ne var, dedim. Kafeteryadan bir peçete, sıkmaktan bembeyaz olmuş. `[sesi yarım ton iner]` Peçeteyi masaya koyarken söylediği ilk cümle var ya? Onun **provasını** yapmamıştı. Sahne orada başladı."* |

---

## 📐 8 Panelli Referans Tablosu

```text
+---------------------------------------------------------------------------------------------------+
| +                         REFERENCE SHEET: SUBJECT {KOD}-{YAŞ}                                  + |
+------+--------------------+--------------------+--------------------+-----------------------------+
|200cm | 01. TAM BOY        | 02. TAM BOY        | 03. TAM BOY        | 04. YAKIN ÖN PORTRE         |
|  ..  | ÖNDEN              | SAĞ PROFİL         | ARKADAN            |                             |
|174cm | Metrik cetvele     | Tam 90° profil:    | Arka saç kesimi,   | Persona × Bükme ifadesini   |
|  ..  | hizalı baştan      | duruş, kumaş       | omuz hattı,        | taşıyan 85mm yakın portre   |
|  ..  | ayağa ön görünüm   | düşüşü, taban      | giysi kesimi       |                             |
| 0 cm |                    |                    |                    |                             |
+------+--------------------+----+---------------+-------+------------+--------------+--------------+
| 05. CİLT DOKUSU                | 06. GÖZ RENGİ         | 07. SAÇ KESİMİ VE ÇİZGİSİ | 08. RENK     |
| 100mm makro: gözenek, çizgi,   | 100mm makro: iris     | Saç çizgisi, dip, ayrım   | PALETİ       |
| ben, sakal dibi (bulanıklık yok)| lifleri, kirpik, kaş | ve bukle geometrisi       | 4 malzeme    |
+--------------------------------+-----------------------+---------------------------+--------------+
```

Tabloyu bir kez üretin, onaylayın ve sonraki her görsel ya da video üretiminde aynı tabloyu referans verin. Sonradan çıkan kareleri referans olarak geri beslemeyin; kayma birikir.

---

## 🎬 Örnekler

Aşağıdaki karakterler yalnız örnektir; kendinizinkini `/persona oluştur` ile kurun.

### `/persona hikaye`: emekli bir tekne motoru ustası

```text
/persona hikaye 52 yaşında, İzmirli emekli tekne motoru ustası (Yaratıcı x Sıradan İnsan, 179 cm) | Rahmetli ortağından kalan tork anahtarını koleksiyoncuya neden satmadığı
```

1. **Gizli `7/8` (asla söylenmez):** tersanedeki ortağı iki kış önce öldü; kira sıkıştırsa da anahtarı satmak o yılların bittiğini kabul etmek olacak.
2. **Görünen `1/8`, odak kelime `"ayar"`:**
   - **Yerleştirme:** koleksiyoncu eski Alman anahtarına iyi para vermiş ama aletin **ayarı** iki milim kaçık.
   - **Gerilim:** başparmağındaki yağı bezle silerken aynı lafı tekrarlar: **ayarı kaçık**, bozuk aleti satmak esnaflığa sığmaz.
   - **Ters köşe:** yan tezgâhın üstündeki boş çiviye gözü kayar: *"Hem onun elinin **ayarına** alışık o. Başkasının elinde civatayı sıyırır. Dursun orada."*

Ölüm ya da yas kelimesi bir kez bile geçmez; izleyici hepsini hisseder.

### `/persona bük`: bir doğrulama editörü

```text
/persona bük Bilge x Soytarı | haftalık "doğru mu, yanlış mı" köşesini sunan doğrulama editörü, TR modülü
```

- **Karışım:** `Bilge %75 × Soytarı %25`.
- **Persona maskesi:** acelesiz, kesin, kamerada neredeyse sıkılmış gibi.
- **Gölge:** herkesin önünde yanılma korkusu; bu korku ukalalığa dönüşür.
- **Kırılma noktası:** konuk *"herkes bilir"* dediğinde kuru espri yarım saniye erken gelir, bakış sol alta kaçar.

### `/persona insancıllaştır`: bir uygulama tanıtımı

| Önce | Sonra (odak kelime: **"üç dokunuş"**) |
|---|---|
| *"Yenilikçi uygulamamız finanslarınızı yönetme biçiminizde devrim yaratıyor. Bu sadece bir bütçe aracı değil, kontrolü elinize almanızı sağlayan eksiksiz bir finans yol arkadaşı."* | *"Kira, telefon, iptal etmeyi hep unuttuğun spor salonu. **Üç dokunuş**. `[gözü kameradan kayar, yarım gülümser]` Babam bunu otuz yıl bir deftere yazdı. **Üç dokunuş** oldu, defter hâlâ çekmecesinde. Sadece ayın birinde açmıyor artık."* |

Daha kapsamlı örnekler [`examples/`](examples/) klasöründedir (Türkçeler `examples/tr/`, İngilizceler `examples/en/` altında).

---

## 💡 İpuçları ve Sınırlar

- **Sıfat değil sürtünme verin.** "0,5'i yukarı yuvarlayana sinir olur", "detaycı"dan iyidir.
- **Videodan önce tabloyu kilitleyin.** Her karakter için tek bir tablo onaylayın ve her üretimde onu kullanın.
- **Bölgeyi bilerek seçin.** 3. aşama modülü cümle yapısını, söylem parçacıklarını ve jestleri değiştirir; yanlış modül dublaj gibi duyulur.
- **`7/8`'i saklı tutun.** Bir söz alt hikâyeyi açıklamaya başlıyorsa kesin; metnin yeniden açıklamacı dile kaymasının en yaygın yolu budur.
- **Tekrar eden karakterler 6. aşamaya ihtiyaç duyar.** O olmadan her bölüm sıfırdan başlar.
- **Bu bir yazım ve istem skill'idir.** Görsel ya da video API'lerini kendisi çağırmaz; atölye yalnız yapıştıracağınız komutu yazar.

---

## 🗂️ Klasör Yapısı

```text
persona/
├── SKILL.md                         # Skill tanımı, komut yönlendirici, dil kuralı
├── README.md / README.tr.md         # Dokümantasyon (EN / TR)
├── workshop/index.html              # Persona Atölyesi: 14 soruluk karakter testi (EN / TR)
├── studio/index.html                # Önceki 3D stüdyo, başvuru için duruyor
├── assets/                          # Afiş, atölye görüntüleri, makro dokular, örnek tablolar
├── references/
│   ├── reverse-questionnaire.md     # 1. aşama
│   ├── jungian-archetypes.md        # 2. aşama
│   ├── regional-modules.md          # 3. aşama
│   ├── character-sheet-template.md  # 4. aşama
│   ├── storytelling-gold-standard.md# 5. aşama
│   └── mind-architecture.md         # 6. aşama
└── examples/
    ├── en/                          # İngilizce örnekler (adım adım, ansambl, Yaşayan Zihin)
    └── tr/                          # Türkçe örnekler
```

---

## 🤝 Katkı ve Lisans

Yeni bölgesel modüller (`JP`, `DE`, `FR`, `KR`, `LATAM`), yeni örnek karakter dosyaları ve atölye geliştirmeleri memnuniyetle karşılanır. [MIT Lisansı](LICENSE) ile yayımlanmıştır.
