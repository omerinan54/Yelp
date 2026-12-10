![Yelp](https://img.shields.io/badge/Yelp-D32323?style=for-the-badge&logo=yelp&logoColor=white)
# 🍽️ Yelp Restoran Analizi, Segmentasyon & Kapanma Riski Erken Uyarı Platformu

![Google BigQuery](https://img.shields.io/badge/Google_BigQuery-4285F4?style=for-the-badge&logo=googlebigquery&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![LightGBM](https://img.shields.io/badge/LightGBM-02569B?style=for-the-badge)
![Looker Studio](https://img.shields.io/badge/Looker_Studio-4285F4?style=for-the-badge&logo=looker&logoColor=white)

> **Kaggle Yelp Dataset** verileri (**52.234 restoran**, **727 kategori**, **14 eyalet**, **941 şehir**, **8,5 milyon check-in**) kullanılarak; ABD ve Kanada'daki restoranların bölgesel performansını, kategori dinamiklerini ve işletme özelliklerinin müşteri etkileşimine etkisini inceleyen; **K-Means** ile segmentasyon ve **LightGBM + SHAP** ile kapanma riski tahmini gerçekleştiren uçtan uca veri analitiği ve makine öğrenmesi projesi.

🔗 **[Canlı İnteraktif Data Studio Raporunu Aç]([https://datastudio.google.com/s/jlYblCbHgIE](https://datastudio.google.com/reporting/39ac16ee-62f9-4a94-81e8-af9369486a1a))** --> 
**Veri Kaynağı:** [Kaggle — Yelp Dataset](https://www.kaggle.com/datasets/yelp-dataset/yelp-dataset)

---

## 📑 İçindekiler
- [Proje Özeti & Temel Metrikler](#-proje-özeti--temel-metrikler)
- [Veri Mimarisi & İş Akışı](#-veri-mimarisi--iş-akışı)
- [Kullanılan Teknolojiler](#-kullanılan-teknolojiler)
- [Hipotezler & Öne Çıkan Bulgular](#-hipotezler--öne-çıkan-bulgular)
  - [1. Bölgesel Analiz & Rekabet Yoğunluğu](#1-bölgesel-analiz--rekabet-yoğunluğu)
  - [2. Kategori Analizi & İşletme Sürekliliği](#2-kategori-analizi--işletme-sürekliliği)
  - [3. İşletme Özellikleri & Müşteri Etkileşimi](#3-işletme-özellikleri--müşteri-etkileşimi)
- [Makine Öğrenmesi Modelleri](#-makine-öğrenmesi-modelleri)
  - [1. Restoran Segmentasyonu (K-Means Kümeleme)](#1-restoran-segmentasyonu-k-means-kümeleme)
  - [2. Kapanma Riski Tahmini & Erken Uyarı Sistemi (LightGBM + SHAP)](#2-kapanma-riski-tahmini--erken-uyarı-sistemi-lightgbm--shap)
- [Looker Studio Dashboard Görselleri](#-looker-studio-dashboard-görselleri)
- [Proje Klasör Yapısı](#-proje-klasör-yapısı)
- [Kurulum ve Çalıştırma](#-kurulum-ve-çalıştırma)
- [İletişim](#-İletişim)

---

## 🎯 Proje Özeti & Temel Metrikler

| Metrik | Değer |
| :--- | :--- |
| **Toplam İncelenen Restoran** | `52.234` |
| **Toplam Kategori** | `727` |
| **İncelenen Özellik (Attribute)** | `39` (Nihai analize seçilen: `9`) |
| **Coğrafi Kapsam** | `14` Eyalet · `941` Şehir (ABD & Kanada) |
| **Toplam Check-in** | `8,5M` (Restoran başı ort. `163`) |
| **Ortalama Yelp Puanı** | `3,5` (`2010`: `3,36` → `2021`: `3,66`) |

---

## 🏗️ Veri Mimarisi & İş Akışı

```mermaid
flowchart LR
    A["Kaggle Yelp Dataset<br/>(İşletmeler, Yorumlar, Kullanıcılar)"] --> B["Google BigQuery<br/>(Veri Ambarı & SQL Dönüşümleri)"]
    B --> C["Python & Pandas<br/>(Veri Temizleme, Özellik Seçimi & EDA)"]
    C --> D["İstatistiksel Analiz<br/>(Spearman ρ, Yoğunluk & Kategori Analizi)"]
    C --> E["Scikit-learn (K-Means)<br/>(6 Restoran Segmenti)"]
    C --> F["LightGBM + SHAP<br/>(Kapanma Riski Erken Uyarı - ROC-AUC 0,90)"]
    D --> G["Looker Studio & Matplotlib / Seaborn<br/>(16 Sayfalık İnteraktif Rapor)"]
    E --> G
    F --> G
```

---

## 🛠️ Kullanılan Teknolojiler

- **Veri Ambarı & SQL:** Google BigQuery
- **Veri İşleme & Analiz:** Python, Pandas
- **Makine Öğrenmesi & Açıklanabilirlik:** Scikit-learn (K-Means), LightGBM, SHAP
- **Görselleştirme & Raporlama:** Looker Studio (Data Studio), Matplotlib, Seaborn

---

## 🔍 Hipotezler & Öne Çıkan Bulgular

### 1. Bölgesel Analiz & Rekabet Yoğunluğu
- **Coğrafi Yoğunlaşma:** Restoranların **%65'i yalnızca 5 eyalette** (`PA`, `FL`, `TN`, `MO`, `IN`) toplanmaktadır. `941` şehrin `231`'i en az 30 restorana sahip olup toplam restoranların **%91,9'unu** kapsamaktadır.
- **Eyaletler & Şehirler:** Eyaletler arası ortalama puan farkı dardır (`3,31` IL – `3,76` CA). Asıl fark etkileşimdedir: en fazla restorana sahip `PA`'da restoran başına ortalama `143` check-in düşerken `CA`'da `373`, `LA` (Louisiana)'da `328` check-in görülmektedir. Şehir bazında toplam check-in lideri `New Orleans, LA` (~`1M`), restoran başı etkileşim ve yüksek puanda ise Florida kıyı kasabaları (`Indian Rocks Beach, FL`, `Gulfport, FL` `3,96`) öne çıkmaktadır.
- **Yoğunluk – Rekabet İlişkisi:**
  - Yoğunluk ile ortalama puan arasında anlamlı bir ilişki yoktur (**`ρ = 0,04`, `p = 0,52`**).
  - Yoğunluk ile restoran başı check-in arasında **pozitif ve istatistiksel olarak anlamlı** bir ilişki vardır (**`ρ = 0,32`, `p < 0,001`**). Özellikle `300+` restoranlı büyük şehirlerde restoran başı check-in belirgin biçimde artmaktadır (`30–99`: `101` → `300–999`: `166` → `1000+`: `224`).

---

### 2. Kategori Analizi & İşletme Sürekliliği
- **En Yaygın Kategoriler:** `Food` (`15.464`), `Nightlife` (`8.721`), `Sandwiches` (`8.362`), `Bars` (`8.335`), `American (Traditional)` (`8.136`), `Pizza` (`7.086`), `Fast Food` (`6.465`).
- **Puan Liderleri & Düşük Puanlılar:** `Personal Chefs` (`4,47`), `Cooking Classes` (`4,42`) ve `Cafes` (`4,0`) en yüksek puanlı kategoriler arasında yer alırken; `Fast Food` (`2,63`), `Tex-Mex` (`2,92`) ve `Burgers` (`2,94`) en düşük puanlı kategorilerdir.
- **Etkileşim & Hayatta Kalma Oranları:**
  - En yüksek etkileşim: **`Nightlife` (`307`)**
  - En yüksek açık kalma oranı: **`Fast Food` (`%85,21`)** *(düşük puana rağmen yüksek hayatta kalma)*
  - En yüksek kapanma oranı: **`Barbeque` (`%42,17`)**

---

### 3. İşletme Özellikleri & Müşteri Etkileşimi
- **Özellik Seçim Hunisi:** Toplam `39` özellikten **%70 doluluk eşiğini** aşan `14` aday incelenmiş; aşırı dengesiz (3) ve ayrıştırılması zor (2) özellikler elenerek **6 Boolean + 3 kategorik = 9 nihai özellik** analize dahil edilmiştir.
- **İkili (Boolean) Özellikler:**
  - **Dış Mekan Oturma (`OutdoorSeating`):** Hem Yelp puanını hem check-in sayısını artırarak tüm kategorilerde (`Bars`, `Nightlife`, `Cafes`, `American (New)`) öne çıkmaktadır.
  - **Paket Servis (`RestaurantsDelivery`):** Check-in sayısını ve açık kalma oranını artırırken (`Fast Food` açık kalma oranı `%91,04`), ortalama Yelp puanını düşürmektedir.
  - **Rezervasyon & Grup Uygunluğu:** Daha yüksek müşteri check-in sayılarına sahiptir.
  - **TV (`HasTV`) & Çocuk Dostu (`GoodForKids`):** Ortalama puan ve check-in farkında negatif görünmekle birlikte faaliyetteki işletme oranları daha yüksektir.
- **Fiyat Aralığı, WiFi & Alkol Servisi:**
  - Fiyat seviyesi (`price_1 → price_4`) arttıkça ortalama puan ve check-in artarken açık kalma oranı görece düşmektedir.
  - Ücretsiz WiFi (`free`) sunan restoranlar daha yüksek check-in almaktadır.
  - **Alkol Stratejisi:** `Beer & Wine` sunan restoranlar incelenen tüm kategorilerde en yüksek ortalama Yelp puanına ulaşırken, `Full Bar` sunanlar en yüksek check-in sayılarına ulaşmaktadır.

---

## 🤖 Makine Öğrenmesi Modelleri

### 1. Restoran Segmentasyonu (K-Means Kümeleme)
Restoranlar; işletme özellikleri, müşteri değerlendirmeleri ve etkileşim metrikleri temelinde **K-Means** ile **6 segmente** ayrılmıştır:

| Segment | Restoran Sayısı & Payı | Ort. Puan | Ort. Check-in | Öne Çıkan Özellik & Strateji |
| :--- | :---: | :---: | :---: | :--- |
| **Yüksek Etkileşimli Bar & Restoranlar** | `7.728` (`%14,8`) | `3,82` | `680,29` | `%70,9` Full bar · Keşif listeleri, etkinlik ve sponsorlu iş birlikleri |
| **Aile Dostu & Yüksek Puanlı** | `10.938` (`%20,9`) | `3,86` | `172` | `%91,7` Çocuk dostu · Organik öneri listelerinde öne çıkarma |
| **Ekonomik & Paket Servis** | `7.499` (`%14,4`) | `2,22` | - | `%81,9` Paket servis, `%81,2` En düşük fiyat · Teslimat deneyimi iyileştirme |
| **Düşük Etkileşimli Bar & Spor Barı** | `7.610` (`%14,6`) | `3,35` | `90` | `%87` Full bar · Maç günü ve etkinlik odaklı keşif kampanyaları |
| **Aile Dostu & Düşük Etkileşimli** | `8.940` (`%17,1`) | `3,75` | `19,35` | `%86,8` Çocuk dostu · Keşfedilebilirliği ve check-in'i artırma |
| **Düşük Etkileşimli ve Eksik Profilli** | `9.519` (`%18,2`) | `3,82` | `24,5` | `%76` Eksik bilgi · İşletme profilini zenginleştirme teşviki |

---

### 2. Kapanma Riski Tahmini & Erken Uyarı Sistemi (LightGBM + SHAP)
Aktif restoranların gelecekteki kapanma riskini önceden tespit etmek için geliştirilen sınıflandırma modeli:

- **Model & Performans:** **LightGBM** — **`ROC-AUC: 0,90`**
- **Aktif Restoran Risk Dağılımı (`31.315` izlenen aktif restoran):**
  - **Yüksek Riskli Aktif Restoran (`%70+`):** `1.679` işletme (**`%16`**)
  - **Orta Risk (`%40–70`):** **`%34,4`**
  - **Düşük Risk (`<%40`):** **`%49,6`**
  - **Ortalama Kapanma Riski:** **`%24,22`**
- **En Riskli Kategoriler:** `Vietnamese` (`%34,52`), `Cafes` (`%33,85`), `Barbeque` (`%31,29`), `Arts & Entertainment` (`%30,90`), `Seafood` (`%30,29`), `Buffets` (`%29,50`).
- **Kapanma Riskini Belirleyen En Kritik 6 Faktör (SHAP):**
  1. **Aktif Etkileşim Yılı (`active_checki...`)** — `9,5`
  2. **Teslimat Hizmeti (`has_delivery`)** — `6,8`
  3. **Yorum Sayısı (`review_count`)** — `5,2`
  4. **Toplam Tip (`total_tips`)** — `3,4`
  5. **Çocuk Dostu (`is_good_for_kids`)** — `2,1`
  6. **Rezervasyon (`accepts_reservati...`)** — `1,3`

---

## 📊 Looker Studio Dashboard Görselleri

<!-- Canlı Looker Studio linkiniz varsa ekleyebilirsiniz:
🔗 **[Canlı İnteraktif Looker Studio Raporunu Aç](LOOKER_STUDIO_LINKINIZ)** -->

### ⭐ Öne Çıkan Sayfalar

**Genel Bakış & Yıllara Göre Trend**
![Genel Bakış](assets/02_genel_bakis.png)

**K-Means Kümeleme Analizi ve Restoran Segmentasyonu**
![K-Means Segmentasyon](assets/14_kmeans_segmentasyon.png)

**ML Kapanma Riski ve Erken Uyarı Sistemi**
![ML Erken Uyarı](assets/15_ml_kapanma_riski.png)

<details>
<summary>📂 <b>Tüm Dashboard Sayfalarını Görüntülemek İçin Tıklayın</b></summary>

<br>

| Sayfa 1: Kapak | Sayfa 3: Bölgesel Harita Analizi |
| :---: | :---: |
| ![Kapak](assets/01_kapak.png) | ![Bölgesel Analiz](assets/03_bolgesel_analiz.png) |

| Sayfa 4: Eyalet Karşılaştırması | Sayfa 5: Şehir Karşılaştırması |
| :---: | :---: |
| ![Eyaletler](assets/04_eyaletler.png) | ![Şehirler](assets/05_sehirler.png) |

| Sayfa 6: Yoğunluk & Etkileşim | Sayfa 7: Kategori Yaygınlık & Puan |
| :---: | :---: |
| ![Yoğunluk](assets/06_yogunluk_etkilesim.png) | ![Kategori Puan](assets/07_kategori_puan.png) |

| Sayfa 8: Kategori Etkileşim & Süreklilik | Sayfa 9: Özellik Seçimi (%70 Eşik) |
| :---: | :---: |
| ![Kategori Süreklilik](assets/08_kategori_sureklilik.png) | ![Özellik Seçimi](assets/09_ozellik_secimi.png) |

| Sayfa 10: İkili Özellik Performansı | Sayfa 11: Açık Alan & Paket Servis |
| :---: | :---: |
| ![İkili Özellikler](assets/10_ikili_ozellikler.png) | ![Açık Alan Paket](assets/11_acik_alan_paket.png) |

| Sayfa 12: Fiyat Aralığı & WiFi | Sayfa 13: Alkol Servisi Analizi |
| :---: | :---: |
| ![Fiyat WiFi](assets/12_fiyat_wifi.png) | ![Alkol Servisi](assets/13_alkol_servisi.png) |

</details>

---

## 📁 Proje Klasör Yapısı

```text
├── notebooks/                 # BigQuery veri çekme, EDA, K-Means ve LightGBM + SHAP notebook'ları
├── sql/                       # BigQuery analitik sorguları
├── assets/                    # Looker Studio ekran görüntüleri (.png)
├── requirements.txt           # Python bağımlılıkları
└── README.md
```

---

## ⚙️ Kurulum ve Çalıştırma

1. **Repoyu klonlayın:**
   ```bash
   git clone https://github.com/omerinan54/<repo-adin>.git
   cd <repo-adin>
   ```

2. **Python bağımlılıklarını yükleyin:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Veri Seti & Notebook'lar:**
   - [Kaggle Yelp Dataset](https://www.kaggle.com/datasets/yelp-dataset/yelp-dataset) verilerini BigQuery'e yükledikten sonra `notebooks/` içindeki analiz, kümeleme ve kapanma riski modellerini çalıştırabilirsiniz.

---

## 👤 İletişim

- **Geliştirici:** Omer Faruk Inan
- **GitHub:** [omerinan54](https://github.com/omerinan54)
- **LinkedIn:** [omerfarukinan](https://www.linkedin.com/in/omerfarukinan)
