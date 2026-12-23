# Nike: Femvertising, Marka İmajı ve Marka Sadakati

🇹🇷 [Türkçe](#-türkçe) · 🇬🇧 [English](#-english)

![Korelasyon ısı haritası / Correlation heatmap](ciktilar/sekil02_korelasyon.png)

---

## 🇹🇷 Türkçe

Nike'ın **femvertising algısı** (kadınları güçlendirmeyi öne çıkaran reklam yaklaşımı) ve **marka imajının**, **marka sadakati** üzerindeki etkisini inceleyen anket tabanlı bir araştırma projesi.

İstanbul Üniversitesi İşletme bölümü *Araştırma Yöntemleri* dersi için hazırlanmıştır. Ham anket verisinden hipotez testlerine kadar tüm analiz Python ile yapılmış, tablolar SPSS çıktısı formatında üretilmiştir.

### Temel Bulgular

| | Sonuç |
|---|---|
| **Örneklem** | 275 yanıt → **257** analize alındı (17 kişi Nike'tan haberdar değil, 1 mükerrer yanıt çıkarıldı) |
| **Güvenirlik** | Üç ölçek de yüksek güvenirlikte (Cronbach Alfa = 0,954 / 0,948 / 0,967) |
| **Geçerlilik** | Her ölçek tek boyutlu (KMO > 0,93, tüm faktör yükleri > 0,73) |
| **Model** | Femvertising ve Marka İmajı birlikte sadakatteki değişimin **%55,3**'ünü açıklıyor (R² = 0,553; F(2, 254) = 156,9; p < 0,001) |
| **H1** ✅ | Femvertising Algısı → Marka Sadakati (β = 0,191; p = 0,004) |
| **H2** ✅ | Marka İmajı → Marka Sadakati (β = 0,585; p < 0,001) |
| **Cinsiyet** | Kadınların puanları üç ölçekte de erkeklerden anlamlı düzeyde yüksek (en büyük fark femvertising'de, d = 0,55) |

**Özet:** Sadakatin asıl belirleyicisi marka imajıdır; etkisi femvertising algısının yaklaşık **3 katıdır**. Buna rağmen femvertising, marka imajı sabit tutulduğunda da sadakat üzerinde anlamlı bir etkiye sahiptir.

### Yöntem

1. **Veri temizliği:** filtre sorusu, mükerrer yanıtların çıkarılması, veri kalitesi kontrolleri (eksik değer, aralık dışı yanıt, tek tip yanıt)
2. **Güvenirlik analizi:** Cronbach Alfa
3. **Faktör analizi:** Temel Bileşenler Analizi; KMO ve Bartlett testi, ortak varyanslar, açıklanan toplam varyans, bileşen matrisi
4. **Betimsel istatistikler:** ortalama, standart sapma, çarpıklık, basıklık
5. **Korelasyon analizi:** Pearson r
6. **Çoklu doğrusal regresyon:** model özeti, ANOVA, katsayılar, VIF (çoklu doğrusal bağlantı kontrolü)
7. **Bağımsız örneklemler t-testi:** Levene testi ve Cohen's d ile cinsiyet karşılaştırması

Tüm tablo ve grafikler [`ciktilar/`](ciktilar/) klasörüne PNG olarak kaydedilmiştir.

### Veri ve Gizlilik

Veriler Google Forms ile toplanmıştır (5'li Likert, 3 ölçekte toplam 30 madde).
Paylaşılan veri seti (`nike_anket_anonim.xlsx`) **anonimleştirilmiştir**: ad-soyad ve zaman damgası çıkarılmış, her katılımcıya anonim bir kod (K001, K002, …) verilmiştir. Böylece mükerrer yanıt kontrolü çalışmaya devam eder. Veri setinde kişiyi tanımlayan hiçbir bilgi yoktur.

### Proje Yapısı

```
├── Nike_Femvertising_Analiz.ipynb   # analizin tamamı
├── nike_anket_anonim.xlsx           # anonimleştirilmiş anket verisi
├── ciktilar/                        # tablolar ve grafikler (PNG)
└── requirements.txt
```

### Nasıl Çalıştırılır

```bash
pip install -r requirements.txt
jupyter notebook Nike_Femvertising_Analiz.ipynb
```

Ardından tüm hücreleri çalıştırın (*Kernel → Restart & Run All*).

### Sınırlılıklar

- Kolayda örnekleme; katılımcıların **%83'ü 18–24 yaş** grubunda, sonuçlar tüm tüketicilere genellenemez
- Katılımcıların %9,3'ü 30 maddenin hepsine aynı puanı vermiştir (veride bırakılmış, sınırlılık olarak belirtilmiştir)
- İki bağımsız değişken arasındaki korelasyon yüksektir (r = 0,776); VIF kabul edilebilir düzeyde olsa da iki kavram katılımcıların zihninde örtüşüyor olabilir
- Kesitsel tasarım: bulgular ilişkiyi gösterir, nedenselliği kanıtlamaz

---

## 🇬🇧 English

Survey-based research project analysing how **femvertising perception** (pro-female, empowerment-themed advertising) and **brand image** affect **brand loyalty** toward Nike.

Built for the *Research Methods* course at Istanbul University (Business Administration). The full analysis, from raw survey responses to hypothesis tests, is reproduced in Python with SPSS-style output tables.

> 📓 The notebook itself is written in Turkish.

### Key Findings

| | Result |
|---|---|
| **Sample** | 275 responses → **257** analysed (17 unaware of Nike, 1 duplicate removed) |
| **Reliability** | All three scales highly reliable (Cronbach's α = 0.954 / 0.948 / 0.967) |
| **Validity** | Each scale is unidimensional (KMO > 0.93, all factor loadings > 0.73) |
| **Model fit** | Femvertising + Brand Image explain **55.3%** of the variance in loyalty (R² = 0.553, F(2, 254) = 156.9, p < 0.001) |
| **H2** ✅ | Femvertising perception → Brand loyalty (β = 0.191, p = 0.004) |
| **H3** ✅ | Brand image → Brand loyalty (β = 0.585, p < 0.001) |
| **Gender** | Women scored significantly higher than men on all three scales (largest gap: femvertising, d = 0.55) |

**Takeaway:** Brand image is the main driver of loyalty, with an effect roughly **3× stronger** than femvertising perception. Femvertising still has a significant effect of its own, even after controlling for brand image.

### Methodology

1. **Data cleaning:** screening question filter, duplicate-response removal, data quality checks (missing values, out-of-range answers, straight-lining)
2. **Reliability analysis:** Cronbach's alpha
3. **Factor analysis:** PCA with KMO & Bartlett's test, communalities, total variance explained, component matrix
4. **Descriptive statistics:** mean, SD, skewness, kurtosis
5. **Correlation analysis:** Pearson r
6. **Multiple linear regression:** model summary, ANOVA, coefficients, VIF (multicollinearity check)
7. **Independent samples t-test:** gender comparison with Levene's test and Cohen's d

All tables and figures are exported to [`ciktilar/`](ciktilar/) as PNG files.

### Data & Privacy

Data were collected via Google Forms (5-point Likert scale, 30 items across 3 scales).
The shared dataset (`nike_anket_anonim.xlsx`) is **anonymised**: names and timestamps were removed, and each participant was assigned an anonymous code (K001, K002, …) so that duplicate detection still works. No personally identifiable information is included.

### How to Run

```bash
pip install -r requirements.txt
jupyter notebook Nike_Femvertising_Analiz.ipynb
```

Then run all cells (*Kernel → Restart & Run All*).

### Limitations

- Convenience sample, **83% aged 18–24**, so results can't be generalised to all consumers
- 9.3% of respondents gave identical answers to all 30 items (kept in the data, flagged as a limitation)
- High correlation between the two predictors (r = 0.776); VIF is acceptable, but the constructs may overlap in respondents' minds
- Cross-sectional design: shows association, not causation

---

**Harun Yılmaz**, İşletme / Business Administration, İstanbul Üniversitesi