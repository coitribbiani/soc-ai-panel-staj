# SOC Yapay Zekâ Tehdit Analiz Paneli

Güvenlik Operasyon Merkezi (SOC) süreçlerini desteklemek amacıyla geliştirilmiş; başarısız kimlik doğrulama logları üzerinde anomali tespiti, dinamik IP risk skorlaması, açıklanabilir yapay zekâ (XAI) görselleştirmesi ve canlı alarm izleme sunan **Streamlit** tabanlı bir analiz panelidir.

---

## Temel Özellikler

### 1. İnteraktif SOC Paneli (`app.py`)
Streamlit arayüzü üzerinden altı farklı analiz görünümü sunar:

- **Canlı Tehdit Akışı:** Harici JSON alarm uç noktasından (Ngrok köprüsü üzerinden `alarms.json`) alınan canlı olayları sınıflandırarak gösterir (`INFO`, `FAILED_LOGIN`, `SUCCESSFUL_LOGIN`, `BRUTE_FORCE`, `COMMAND_EXECUTED`).
- **Saldırı Haritası:** Canlı alarmlardaki benzersiz IP adreslerinin coğrafi konumlarını (`ip-api.com`) harita üzerinde görselleştirir.
- **Geçmiş AI Alarmları:** `risk_skorlari.csv` üzerinden tespit edilen saldırgan IP'leri risk seviyesi ve deneme hızına göre listeler.
- **Risk Skorları:** IP bazlı risk dağılımını ve tablosunu sunar.
- **Analiz Grafikleri:** Üretilen statik analiz görsellerini panel içerisinde görüntüler.
- **Açıklanabilir AI (XAI):** Modelin bir IP'yi neden anomali olarak işaretlediğini hız, hacim ve `root` hedefleme faktörleri üzerinden açıklar.

### 2. Veri Hazırlama ve Tehdit İstihbaratı
- `veri_zenginlestirme.py` ve `veri_olustur.py`: Küresel tehdit istihbaratı listesinden (`stamparm/ipsum`) alınan bilinen saldırgan IP'ler ile normal trafik simülasyonunu (hızlı brute-force, yavaş/sinsi ve sadece `root` hedefleyen senaryolar) birleştirerek büyük ölçekli log veri seti üretir.
- `veri_birlestirme.py`: Orijinal logları (`veriler.csv`) ve zenginleştirilmiş veriyi (`veriler_bigdata.csv`) birleştirip (`veriler_birlesik.csv`) IP bazlı anomali ve risk skorlama çıktıları (`saldirgan_ip_raporu.csv`, `risk_skorlari.csv`) oluşturur.

### 3. Davranışsal Anomali Tespiti (`model_v2.py`)
- Zaman pencereli özellik mühendisliği uygular:
  - `attempts_in_window`: 1 dakikalık penceredeki deneme sayısı
  - `unique_users_in_window`: Pencere içinde denenen farklı kullanıcı sayısı
  - `seconds_since_last_attempt`: Son denemeden bu yana geçen süre
  - `hour`: Olayın gerçekleştiği saat
  - `targets_root`: `root` kullanıcısının hedeflenip hedeflenmediği
- Kural tabanlı referans etiket (`attempts_in_window >= 5`) üzerinden farklı `contamination` değerlerini (`0.02` – `0.50`) deneyerek **Isolation Forest** modelini kalibre eder.

### 4. Dinamik Risk Skorlama ve XAI
- `risk_skorlama.py`: Saldırgan olarak işaretlenen IP'lere **0–100** aralığında skor atar (temel puan + saldırı hızı + `root` hedefleme oranı + toplam hacim) ve `Güvenli`, `Düşük`, `Orta`, `Yüksek`, `Kritik` seviyelerine ayırır.
- `xai_analizi.py`: Normalize edilmiş saldırı hızı, hacmi ve `root` hedefleme oranlarının karar üzerindeki yüzdesel katkısını yığılmış yatay çubuk grafik olarak üretir.

---

## Proje Yapısı

```text
soc-ai-panel-staj/
├── app.py                              # Streamlit SOC analiz paneli
├── model_v2.py                         # Davranışsal özellik mühendisliği ve Isolation Forest kalibrasyonu
├── veri_zenginlestirme.py              # ipsum tehdit istihbaratı ile sentetik büyük veri üretimi
├── veri_olustur.py                     # Birleşik simülasyon veri seti oluşturma betiği
├── veri_birlestirme.py                 # Veri birleştirme, IP analizi ve risk skorlama akışı
├── risk_skorlama.py                    # 0-100 dinamik risk skorlama ve seviye grafiği
├── xai_analizi.py                      # Açıklanabilir AI (XAI) katkı oranı analizi
├── gorsellestirme.py                   # Analiz grafiklerinin üretimi
├── requirements.txt                    # Panel bağımlılıkları
├── veriler.csv / veriler_bigdata.csv / veriler_birlesik.csv
├── anomaliler_raporu_v2.csv            # Model v2 log bazlı anomali çıktısı
├── saldirgan_ip_raporu.csv             # IP bazlı özellik ve anomali raporu
├── risk_skorlari.csv                   # Risk skorları ve seviyeleri
└── gorsel_1..6_*.png                   # Üretilen analiz grafikleri
```

---

## Kurulum ve Çalıştırma

### Gereksinimler

- Python 3.9+
- `requirements.txt` içinde yer alan paketler (`streamlit`, `pandas`, `Pillow`) ile paneldeki HTTP istekleri ve analiz betikleri için ek paketler (`requests`, `numpy`, `scikit-learn`, `matplotlib`).

### Adımlar

1. Depoyu klonlayın:
   ```bash
   git clone https://github.com/coitribbiani/soc-ai-panel-staj.git
   cd soc-ai-panel-staj
   ```

2. Bağımlılıkları yükleyin:
   ```bash
   pip install -r requirements.txt requests numpy scikit-learn matplotlib
   ```

3. *(İsteğe bağlı)* Veri ve analiz çıktılarını yeniden üretin:
   ```bash
   python veri_birlestirme.py
   python risk_skorlama.py
   python gorsellestirme.py
   python xai_analizi.py
   ```

4. Streamlit panelini başlatın:
   ```bash
   streamlit run app.py
   ```

> **Not:** *Canlı Tehdit Akışı* ve *Saldırı Haritası* sekmeleri harici bir canlı alarm köprüsüne (Ngrok `alarms.json` uç noktası) bağlanır. Köprü aktif olmadığında panel bekleme uyarısı gösterir; diğer tüm sekmeler depodaki CSV ve grafik dosyalarıyla çevrimdışı çalışır.

---

## Üretilen Analiz Grafikleri

| Dosya | İçerik |
| --- | --- |
| `gorsel_1_top_ipler.png` | En çok deneme yapan ilk 10 IP ve AI sınıflandırması |
| `gorsel_2_zaman_serisi.png` | Zaman içinde 1 dakikalık penceredeki giriş denemesi yoğunluğu |
| `gorsel_3_davranis_haritasi.png` | Toplam deneme sayısı ve saldırı hızına göre IP davranış haritası |
| `gorsel_4_yontem_karsilastirma.png` | AI ve kural tabanlı yöntemin IP düzeyinde uyumu |
| `gorsel_5_risk_skorlari.png` | En riskli 10 IP'nin dinamik tehdit skoru |
| `gorsel_6_xai_faktörleri.png` | XAI model karar faktörlerinin yüzdesel katkıları |

---

## Teknolojiler

- **Dil:** Python
- **Web Arayüzü:** Streamlit
- **Makine Öğrenmesi:** Scikit-learn (`IsolationForest`, `MinMaxScaler`)
- **Veri İşleme & Görselleştirme:** Pandas, NumPy, Matplotlib, Pillow, Requests
