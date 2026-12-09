<div align="center">

# 🚚 Apex Logistics — Satış Analizi Dashboard

### *100 səliqəsiz sətirdən 98 etibarlı daşımaya, oradan da qərar verməyə kömək edən hekayəyə*

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-9B2335?style=for-the-badge&logo=powerbi&logoColor=white)
![Power Query](https://img.shields.io/badge/Power%20Query-Data%20Cleaning-B73A3F?style=for-the-badge)
![DAX](https://img.shields.io/badge/DAX-Measures-E85D5D?style=for-the-badge)
![Dil](https://img.shields.io/badge/Dil-Az%C9%99rbaycan-1a1a1a?style=for-the-badge)

**Hazırladı:** Ramal Abdullazadə · Azərbaycan Dövlət İqtisad Universiteti (UNEC), İqtisadiyyat bakalavr proqramı

[📖 Hekayə](#-hekayə-bu-layihə-nədən-başladı) ·
[🧹 Təmizləmə](#-fəsil-1--xam-datanın-təmizlənməsi) ·
[🧮 Hesablamalar](#-fəsil-2--model-və-hesablamalar) ·
[📊 Dashboard](#-fəsil-3--dashboard) ·
[💡 Nəticələr](#-fəsil-4--data-nə-deyir) ·
[🎯 Tövsiyələr](#-fəsil-5--tövsiyələr) ·
[🛠️ Texniki](#️-texniki-məlumat)

</div>

---

## 🎬 Hekayə: bu layihə nədən başladı?

Təsəvvür edin: Apex Logistics-in rəhbəri sizdən bir sual soruşur:

> **"Hansı nəqliyyat növü bizə daha çox qazandırır, hansı müştərilər əsas gəlir gətirir və şəhərlər üzrə yük necə bölünür?"**

Cavab Excel faylındadır, amma fayl cavab verməyə hazır deyil:

- 📅 Tarixlər **iki fərqli formatda** yazılıb
- 🔤 Şirkət adlarında **lazımsız boşluqlar** və qarışıq hərf registri var
- 🕳️ Bəzi sətirlərdə **şəhər, seqment və sürücü adı boşdur**
- 👯 Eyni daşıma **iki dəfə** qeyd olunub

Bu layihə həmin faylı **təmizləməkdən, modelləşdirməkdən və biznes üçün oxunaqlı dashboard-a çevirməkdən** ibarətdir.

<div align="center">

![Dashboard]([assets/dashboard.png](https://raw.githubusercontent.com/İSTİFADƏÇİ_ADI/REPO_ADI/main/assets/dashboard.png))

*Yekun nəticə: Power BI-də hazırlanmış interaktiv "Satış Analizi Dashboard"*

</div>

---

## 📦 Dataset-ə ilk baxış

Fayl: `Apex_Logistics_Dataset.xlsx`. Ulduz sxemi (star schema) məntiqi ilə iki cədvəldən ibarətdir.

| Cədvəl | Növ | Sətir | Rolu |
|---|---|---|---|
| `Fact_Shipments` | Fakt | 100 | Hər sətir = bir daşıma (tarix, müştəri, şəhər, məsafə və s.) |
| `Dim_Vehicles` | Ölçü | 5 | Nəqliyyat növünün **1 km maya dəyəri** və **1 km daşıma tarifi** |

<details>
<summary><b>🔍 Fact_Shipments sütunları (açmaq üçün klikləyin)</b></summary>

| Sütun | Məzmun |
|---|---|
| `Yük ID` | Daşımanın unikal kodu (SHP-1001 …) |
| `Göndəriş Tarixi` | Göndərmə tarixi |
| `Müştəri Şirkət` | Müştərinin adı |
| `Nəqliyyat Tipi` / `Nəqliyyat Kodu` | Nəqliyyat növü və Dim_Vehicles ilə əlaqə açarı |
| `Göndərilən Şəhər` | Bakı, Gəncə, Sumqayıt |
| `Müştəri Segmenti` | Fərdi / Korporativ |
| `Sürücü Adı` | Daşımanı həyata keçirən sürücü |
| `Məsafə (km)` | Daşıma məsafəsi |
| `Sifarişçi Telefon` | Əlaqə nömrəsi |

</details>

<details>
<summary><b>🚛 Dim_Vehicles: tarif və maya cədvəli</b></summary>

| Kod | Nəqliyyat tipi | Maya (AZN/km) | Tarif (AZN/km) |
|---|---|---|---|
| VEH-01 | Yüngül yük maşını | 0.4 | 1.2 |
| VEH-02 | Tır / Ağır yük | 1.1 | 3.2 |
| VEH-03 | Soyuduculu furqon | 0.7 | 2.1 |
| VEH-04 | Konteyner daşıyıcı | 1.5 | 4.5 |
| VEH-05 | Hava kuryeri (Təyyarə) | 3.0 | 9.0 |

</details>

---

## 🧹 Fəsil 1 — Xam datanın təmizlənməsi

> *"Pis data ilə qurulmuş gözəl dashboard, gözəl görünən yalandır."*

Təmizləmə prosesini Power Query-də addım-addım apardım:

```mermaid
flowchart LR
    A[📥 Xam data<br/>100 sətir] --> B[✂️ Boşluqları təmizlə]
    B --> C[🔤 Hərf registrini düzəlt]
    C --> D[📅 Tarixləri vahidləşdir]
    D --> E[👯 Dublikatları sil]
    E --> F[🕳️ Boş dəyərləri idarə et]
    F --> G[🔗 Dim_Vehicles ilə birləşdir]
    G --> H[✅ Təmiz data<br/>98 daşıma]
```

### Tapılan problemlər, görülən işlər

| # | Problem | Miqyas | Həll |
|---|---|---|---|
| 1 | **Qarışıq tarix formatı** | 65 sətir `15.01.2026`, 35 sətir `01/16/2026` | İki formatı ayrıca oxuyub vahid `Date` tipinə çevirdim |
| 2 | **Dublikat sətirlər** | 2 sətir (`SHP-1045`, `SHP-1083`) | Tam eyni sətirlər silindi → **100 → 98** |
| 3 | **Əlavə boşluqlar** | Müştəri adlarının xeyli hissəsində | `Trim` tətbiq edildi |
| 4 | **Qarışıq hərf registri** | `socar polimer`, `bakı`, `gəncə` | `Capitalize Each Word` ilə vahid görünüş |
| 5 | **Boş dəyərlər** | Şəhər: 10 · Seqment: 11 · Sürücü: 9 | Sətirlər silinmədi, çünki gəlir və maya hesablamasına təsir etmirlər |
| 6 | **Anomal dəyərlər** | Seqmentdə cəmi 1 dəfə `Pərakəndə`, sürücüdə cəmi 1 dəfə `Samir` | Yoxlanıldı və qeyd edildi |
| 7 | **Cədvəllərin əlaqələndirilməsi** | `Nəqliyyat Kodu` üzrə | Many-to-One əlaqə quruldu (uyğunsuzluq: 0) |

<details>
<summary><b>👀 Əvvəl və sonra nümunəsi</b></summary>

**Əvvəl**

| Yük ID | Tarix | Müştəri | Şəhər |
|---|---|---|---|
| SHP-1001 | `15.01.2026` | `   socar polimer` | `bakı` |
| SHP-1002 | `01/16/2026` | `paşa holdinq` | `gəncə` |
| SHP-1004 | `18.01.2026` | `milla süd` | *(boş)* |

**Sonra**

| Yük ID | Tarix | Müştəri | Şəhər |
|---|---|---|---|
| SHP-1001 | `2026-01-15` | `Socar Polimer` | `Bakı` |
| SHP-1002 | `2026-01-16` | `Paşa Holdinq` | `Gəncə` |
| SHP-1004 | `2026-01-18` | `Milla Süd` | *(boş, sətir saxlanıldı)* |

</details>

<details>
<summary><b>⚙️ Power Query (M) nümunəsi: tarix və mətn təmizliyi</b></summary>

```m
let
    Source   = Excel.Workbook(File.Contents("Apex_Logistics_Dataset.xlsx"), null, true),
    Fact     = Source{[Item="Fact_Shipments", Kind="Sheet"]}[Data],
    Promoted = Table.PromoteHeaders(Fact, [PromoteAllScalars=true]),

    // 1) Boşluqlar və hərf registri
    Trimmed  = Table.TransformColumns(Promoted, {
                   {"Müştəri Şirkət", each Text.Proper(Text.Trim(_)), type text},
                   {"Göndərilən Şəhər", each if _ = null then null else Text.Proper(Text.Trim(_)), type text}
               }),

    // 2) Qarışıq tarix formatı: nöqtəli = gün.ay.il, kəsrli = ay/gün/il
    FixDate  = Table.AddColumn(Trimmed, "Tarix", each
                   if Text.Contains([Göndəriş Tarixi], ".")
                   then Date.FromText([Göndəriş Tarixi], [Format="dd.MM.yyyy", Culture="en-US"])
                   else Date.FromText([Göndəriş Tarixi], [Format="MM/dd/yyyy", Culture="en-US"]),
                   type date),

    // 3) Dublikatlar
    NoDupes  = Table.Distinct(FixDate)
in
    NoDupes
```

</details>

---

## 🧮 Fəsil 2 — Model və hesablamalar

Təmiz data hazır olandan sonra Dim_Vehicles-dəki tarif və maya dəyərlərini fakt cədvəlinə bağladım. Baza hesablama məntiqi:

```
Daşıma Gəliri = Məsafə (km) × Km Daşıma Tarifi
Maya Dəyəri   = Məsafə (km) × Km Maya Dəyəri
Xalis Mənfəət = Daşıma Gəliri − Maya Dəyəri
Mənfəət Marjası % = Xalis Mənfəət ÷ Daşıma Gəliri
```

<details>
<summary><b>📐 DAX measure-lər (nümunə)</b></summary>

```dax
Ümumi Daşıma Gəliri = SUM ( Fact_Shipments[Daşıma Gəliri] )

Ümumi Maya Dəyəri   = SUM ( Fact_Shipments[Maya Dəyəri] )

Xalis Mənfəət       = [Ümumi Daşıma Gəliri] - [Ümumi Maya Dəyəri]

Mənfəət Marjası %   = DIVIDE ( [Xalis Mənfəət], [Ümumi Daşıma Gəliri] )

Daşıma sayı         = DISTINCTCOUNT ( Fact_Shipments[Yük ID] )
```

</details>

---

## 📊 Fəsil 3 — Dashboard

### Əsas göstəricilər (KPI)

| 💰 Ümumi Gəlir | 🏭 Ümumi Maya | 📈 Xalis Mənfəət | 🎯 Marja | 🚚 Daşıma sayı |
|:---:|:---:|:---:|:---:|:---:|
| **60 629.75** | **22 218.80** | **38 410.95** | **63.35%** | **98** |

### Dashboard-un bölmələri

<details>
<summary><b>🎛️ Filtrlər (slicer-lər)</b></summary>

- **Müştəri Seqmenti**: Fərdi / Korporativ
- **Nəqliyyat Tipi**: 5 nəqliyyat növü
- **Göndəriş Tarixi**: tarix aralığı
- **Filtrləri sıfırla** düyməsi

Bütün vizuallar filtrlərə birlikdə reaksiya verir.

</details>

<details>
<summary><b>📈 Daşıma Gəlirinin Zaman üzrə Dinamikası</b></summary>

Xətt qrafiki gəlirin zamanla necə dəyişdiyini göstərir və pik günləri, zəif dövrləri tapmağa kömək edir.

</details>

<details>
<summary><b>🧾 Müştəri Seqmentləri üzrə Daşıma Performansı</b></summary>

Matris cədvəli: sətirlərdə nəqliyyat tipi, sütunlarda seqment (Fərdi / Korporativ), dəyərlərdə gəlir, maya və mənfəət.

</details>

<details>
<summary><b>🏆 Xalis Mənfəətə görə Ən Yaxşı 5 Müştəri</b></summary>

| Yer | Müştəri | Xalis mənfəət |
|:---:|---|---:|
| 🥇 | Silk Way West Airlines | 1 860 |
| 🥈 | Azerbaijan Airlines | 1 674 |
| 🥈 | Fərdi Daşıma Şahin | 1 674 |
| 4 | Pasha Insurance | 1 488 |
| 5 | Baku Steel Company | 1 377 |

</details>

<details>
<summary><b>🥧 Şəhərlər üzrə Göndəriş Sayı</b></summary>

| Şəhər | Göndəriş |
|---|---:|
| Bakı | 33 |
| Gəncə | 31 |
| Sumqayıt | 24 |

Şəhəri bilinməyən 10 daşıma diaqramda göstərilmir.

</details>

<details>
<summary><b>📊 Nəqliyyat Tipi üzrə Daşıma Gəliri</b></summary>

| Nəqliyyat tipi | Gəlir |
|---|---:|
| Tır / Ağır yük | 18.6K |
| Konteyner daşıyıcı | 16.4K |
| Hava kuryeri (Təyyarə) | 14.4K |
| Yüngül yük maşını | 8.2K |
| Soyuduculu furqon | 3.1K |

</details>

---

## 💡 Fəsil 4 — Data nə deyir?

1. **Gəlirin əsas hissəsi ağır nəqliyyatdan gəlir.** Tır / Ağır yük və Konteyner daşıyıcı birlikdə gəlirin təxminən yarısından çoxunu verir.
2. **Yüngül yük maşını ən çox istifadə olunan nəqliyyatdır, amma gəlirdə 4-cü yerdədir.** Daşımaların 43-ü bu nəqliyyatla edilsə də, kilometr başına tarif aşağı olduğuna görə gəlir kiçikdir.
3. **Ən qazanclı müştərilər böyük korporativ şirkətlər və aviaşirkətlərdir.** Silk Way West Airlines, Azerbaijan Airlines və Pasha Insurance ilk beşdədir.
4. **Coğrafiya balanslıdır.** Bakı (33) və Gəncə (31) demək olar ki, eyni paya malikdir, Sumqayıt isə 24 daşımadır.
5. **Marja yüksəkdir (63.35%).** Kilometr tarifləri maya dəyərindən təxminən 3 dəfə yüksək olduğuna görə mənfəət əsasən **kilometr həcmindən** asılıdır.

---

## 🎯 Fəsil 5 — Tövsiyələr

### 📌 Biznes üçün

| Prioritet | Tövsiyə | Niyə? |
|:---:|---|---|
| 🔴 Yüksək | Uzaq məsafəli **Tır və Konteyner** sifarişlərinə fokuslanmaq | Gəlirin ən böyük hissəsini verir |
| 🔴 Yüksək | Ən yaxşı 5 müştəri ilə **uzunmüddətli müqavilə** bağlamaq | Mənfəətin əhəmiyyətli hissəsi bir neçə müştəridən gəlir |
| 🟡 Orta | **Hava kuryeri** ilə qısa məsafəli (10–25 km) daşımalara baxmaq | Km maya dəyəri ən yüksəkdir (3.0 AZN), bu qısa məsafələr üçün səmərəli olmaya bilər |
| 🟡 Orta | **Soyuduculu furqon** üçün tələbi artırmaq (qida və süd müəssisələri) | Ən aşağı gəlir payına malikdir |
| 🟢 Aşağı | Bakı və Gəncə xaricində yeni şəhərlərə baxmaq | Hazırda 3 şəhərə yönəlib |

### 🛠️ Data keyfiyyəti üçün

- [ ] **Tarix formatını mənbədə standartlaşdırmaq** (məsələn, yalnız `YYYY-MM-DD`)
- [ ] **Məcburi sahələr**: şəhər, seqment və sürücü boş buraxıla bilməsin
- [ ] **Müştəri ID-si** əlavə etmək (ad yazılışlarındakı fərqlər yaranmasın)
- [ ] **Seqment qaydası**: adında "Fərdi" olan müştərilər yalnız `Fərdi` seqmentinə aid olsun (bu cür bir neçə uyğunsuzluq tapıldı)
- [ ] **Yük ID-ni unikal açar** kimi təyin etmək, dublikatların qarşısını almaq üçün

### 🚀 Növbəti addımlar

- [ ] Müştəri adlarındakı yazı səhvlərini düzəltmək (məsələn, `Azarbaycan Dəmir Yolları`, `Bakcell Şəkəbəsi`)
- [ ] Sürücülər üzrə performans səhifəsi əlavə etmək
- [ ] Aylıq trend və əvvəlki dövrlə müqayisə (MoM) əlavə etmək
- [ ] Hər km üzrə mənfəət göstəricisi (`Mənfəət / km`) əlavə etmək

---

## 🛠️ Texniki məlumat

| | |
|---|---|
| **Alət** | Power BI Desktop |
| **Təmizləmə** | Power Query (M) |
| **Hesablamalar** | DAX |
| **Mənbə** | `Apex_Logistics_Dataset.xlsx` |
| **Dil** | Azərbaycan dili |


---

<div align="center">

### 🙋‍♂️ Müəllif

**Ramal Abdullazadə**



⭐ Layihə xoşunuza gəldisə, ulduz verməyi unutmayın!

</div>
