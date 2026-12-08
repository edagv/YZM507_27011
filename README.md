# Klasik Görüntü İşleme ile Hücre Segmentasyonu, Sayımı ve Zamansal Analizi

**YZM507 – Görüntü İşleme (Yüksek Lisans) ·  
Ara Sınav Projesi**  
Hazırlayan: `Eda Güvenç` ·   
Öğrenci no (son 5 hane): `27011`

Github: https://github.com/edagv/YZM507_27011

## 1. Projenin kısa açıklaması
Cell Tracking Challenge **Fluo-N2DH-GOWT1** veri setindeki floresan mikroskop görüntülerinde, her karedeki hücre sayısı **yalnızca klasik görüntü işleme yöntemleriyle** (OpenCV, scikit-image, SciPy) tahmin edilir. Derin öğrenme veya önceden eğitilmiş model kullanılmamıştır.

Çalışma akışı:
1. Seed ile tekrarlanabilir görüntü seçimi (10 geliştirme, 5 doğrulama, 3×5 ardışık test karesi).
2. Baseline: gri seviye → Otsu → bağlı bileşen analizi → sayım.
3. 25 kontrollü deney (yoğunluk dönüşümü, filtre, segmentasyon, morfoloji, watershed) ve 3 aday pipeline (A, B, C) — yalnızca geliştirme kümesinde.
4. Aday pipeline'ların doğrulama kümesinde karşılaştırılması ve nihai pipeline'ın seçilmesi.
5. Test tahminlerinin referanslar okunmadan kaydedilmesi (**kilit**), ardından bağımsız test değerlendirmesi ve zamansal analiz.

### Sonuç özeti (ortalama mutlak sayım hatası, MAE)
| Yöntem | Geliştirme (10) | Doğrulama (5) | Test (15) | Test RMSE | Test Bias |
|---|---|---|---|---|---|
| Baseline (Otsu + CC) | 3,9 | 7,4 | 6,60 | 7,90 | −2,73 |
| **Nihai: Pipeline B** | **1,5** | **4,0** | **1,67** | **2,05** | **−1,53** |

Ayrıntılı tablolar ve yorumlar teknik raporda, sayısal sonuçlar CSV dosyalarındadır.

## 2. Veri seti
- Veri seti sayfası: https://celltrackingchallenge.net/2d-datasets/
- **Resmî indirme bağlantısı (eğitim arşivi):** https://data.celltrackingchallenge.net/training-datasets/Fluo-N2DH-GOWT1.zip
- Notebook arşivi otomatik olarak `data/Fluo-N2DH-GOWT1/` klasörüne indirir ve açar. Resmî *test* arşivi kullanılmaz; 01 ve 02 sekansları **eğitim arşivinden** alınır.
- **Veri seti (görüntüler, referans maskeler veya kopyaları) bu repository'ye yüklenmemiştir** (`.gitignore`; ödev Madde 18.5).

## 3. Rastgele seed ve veri bölünmesi
**Seed = 29037** (öğrenci numarasının son 5 hanesi `27011` + 2026). Seçim algoritma geliştirilmeden önce yapılmış, ilk denemede tüm koşullar sağlanmıştır (`selected_frames.csv`).

| Veri grubu | Sekans | Kare numaraları |
|---|---|---|
| Geliştirme (10) | 01 | 21, 23, 58, 59, 61, 64, 66, 69, 77, 80 |
| Doğrulama (5) | 01 | 1, 4, 13, 34, 51 |
| Test, blok 1 (5 ardışık) | 02 | 20–24 |
| Test, blok 2 (5 ardışık) | 02 | 50–54 |
| Test, blok 3 (5 ardışık) | 02 | 66–70 |

Kurallar: doğrulama ile geliştirme kareleri arasında en az 5 kare boşluk; test blokları arasında en az 5 kare boşluk. Referans hücre sayısı, TRA etiket görüntüsündeki sıfırdan farklı benzersiz hücre kimlikleri sayısıdır.

## 4. Repository yapısı

.  
├── README.md                      # bu dosya  
├── FINAL                          # Deneyin final sonuçları  
├── TEST                           # Deneyin test sonuçları  
├── YZM507_1_27011.ipynb           # Google Colab / Jupyter uygulaması (çıktılar temizlenmiş)  
├── YZM507_Teknik_Rapor            # Deneyin teknik raporu  
├── .gitignore                     # veri seti, zip ve özel şekiller yüklenmez  
├── requirements.txt               # kütüphaneler ve sürümleri  



## 5. Yazılım gereksinimleri
Çalıştırma ortamı: Google Colab, **Python 3.13.18**.

| Kütüphane | Sürüm |
|---|---|
| numpy | 2.4.6 |
| scipy | 1.16.3 |
| scikit-image | 0.25.2 |
| opencv-python-headless | 5.1.0 |
| matplotlib | 3.10.0 |
| pandas | 2.2.3 |
| tifffile | 2026.11.26 |
| imagecodecs | (sıkıştırılmış TIFF için; notebook gerekirse kendisi kurar) |

Yerelde kurulum: `pip install -r requirements.txt`

## 6. Çalıştırma talimatları

### Google Colab
1. Rozet bağlantısıyla veya *Dosya → Not defteri yükle* ile `YZM507_1_27011.ipynb` dosyasını açın.
2. İlk hücrede `STUDENT_NO_LAST5` değerinin öğrenci numaranızın son 5 hanesi olduğunu kontrol edin (`"27011"`).
3. Hücreleri **yukarıdan aşağıya sırayla** çalıştırın. Veri seti ilk çalıştırmada otomatik indirilir; ek manuel işlem gerekmez.

### Jupyter (yerel)
`pip install -r requirements.txt`, ardından `jupyter notebook YZM507_1_27011.ipynb`. İnternet bağlantısı yalnızca veri setini indirmek için gerekir.

### Çalıştırma sırası ve aşamalar
| Aşama | İçerik | Ürettiği dosyalar |
|---|---|---|
| 0 – Kurulum | Kütüphaneler, seed, sabitler | `requirements.txt` |
| 1 – Veri | Veri setinin indirilmesi, ön inceleme | `dataset_summary.csv`, `figures/dataset_histograms.png` |
| 2 – Seçim | Seed ile kare seçimi, referans sayılar | `selected_frames.csv`, `reference_counts_dev_val.csv` |
| 3–4 – Baseline | İşlem fonksiyonları, baseline | — |
| 5–6 – Deneyler | Yoğunluk/filtre/segmentasyon/morfoloji deneyleri | `experiments.csv`, `figures/exp_mae_bar.png` |
| 7 – Doğrulama | A/B/C karşılaştırması, nihai seçim | `validation_results.csv`, `final_pipeline.json`, `figures/fig1_pipeline_flow.png`, `figures/min_area_sensitivity.png`, `min_area_sensitivity.csv` |
| 8 – **KİLİT** | Test tahminleri (referanslar okunmadan) | `test_predictions_locked.csv` |
| *Commit* | Kilit dosyalarını ayrı bir commit ile GitHub'a gönder | — |
| 9 – Test | Referansların açılması, metrikler, zamansal analiz | `test_results.csv`, `test_summary.csv`, `test_block_summary.csv`, `dev_val_test_comparison.csv`, `temporal_stats.csv`, `figures/fig5_temporal_counts.png` |


## 7. Nihai pipeline (kısa açıklama)
Doğrulamada en düşük MAE'yi veren **Pipeline B** (parametreler `final_pipeline.json` içinde):

CLAHE (clip=2,0; 8×8 karo) → Gauss 5×5 → adaptif eşik (Gauss ağırlıklı, blok=201, C=−5, ek koşul: piksel > 0,5·Otsu eşiği) → eliptik 5×5 açma → eliptik 5×5 kapama → delik doldurma → alanı 50 pikselden küçük bileşenleri at → 8-komşuluklu bağlı bileşen sayımı.

## 8. Üretilen dosyaların açıklaması
| Dosya | Açıklama |
|---|---|
| `selected_frames.csv` | Seçilen kareler: grup (geliştirme/doğrulama/test), blok, sekans, kare, dosya adı, seed |
| `reference_counts_dev_val.csv` | Geliştirme ve doğrulama karelerinin referans hücre sayıları |
| `dataset_summary.csv` | Her sekansın 3 örnek karesi için boyut, veri tipi, min/max/ortalama/std, %1 ve %99 dilimleri |
| `experiments.csv` | Her deney için yoğunluk, filtre, segmentasyon, morfoloji, seçilen parametreler, Count MAE, RMSE, Bias, sabit min_alan ile MAE, süre ve tam konfigürasyon (`config_json`) |
| `min_area_sensitivity.csv` | Baseline ve nihai pipeline için minimum nesne alanına karşı geliştirme MAE'si |
| `validation_results.csv` | A, B, C ve baseline için doğrulama MAE/RMSE/Bias/Exact, süre, karmaşıklık, seçim durumu |
| `final_pipeline.json` | Nihai ve baseline konfigürasyonu, seed, giriş ölçekleme, yazılım sürümleri |
| `test_predictions_locked.csv` | Test karelerinde baseline ve nihai pipeline tahminleri ve süreleri (referanssız) |
| `test_results.csv` | Gerçek sayı, tahminler, işaretli ve mutlak hatalar (kare bazında) |
| `test_summary.csv` | Test MAE, RMSE, Bias, Exact-count Accuracy, ortalama süre |
| `test_block_summary.csv` | Her test bloğu için baseline/nihai MAE ve ortalama gerçek sayı |
| `dev_val_test_comparison.csv` | Üç kümede MAE karşılaştırması |
| `temporal_stats.csv` | Blok içinde ardışık karelerdeki sayım değişimleri (gerçek, baseline, nihai) |
| `figures/*.png` | Veri seti görüntüsü içermeyen grafikler: histogramlar, deney MAE çubuk grafiği, pipeline akış diyagramı, zamansal sayım grafiği, min_alan duyarlılığı |


## 10. Tekrarlanabilirlik
- Aynı seed (29037) ve aynı veri seti ile kare seçimi ve tüm sayısal sonuçlar yeniden elde edilir.
- Yalnızca **işlem süreleri** çalıştırmadan çalıştırmaya değişir (Colab donanımına bağlıdır).
- Rapordaki tüm tablolar ve şekiller bu repository'deki CSV dosyaları ve `main.ipynb` çıktılarıyla tutarlıdır.
- Yazılım sürümleri `requirements.txt` ve `final_pipeline.json` içinde kayıtlıdır.

## 11. Yapay zekâ kullanım beyanı
Şeffaflık amacıyla beyan edilmiştir.

**Kullanılan araç:** Anthropic Claude (claude.ai üzerinden sohbet asistanı) 'dan destek alınarak hazırlanmıştır. 

**Sınırlar ve sorumluluk**
- Yapay zekâ asistanı Cell Tracking Challenge verisine erişmemiş; kodu yalnızca sentetik veriyle denemiştir. Raporlanan tüm sayısal sonuçlar öğrencinin Colab çalıştırmasından gelir.
- Kodda herhangi bir yapay zekâ / derin öğrenme modeli (önceden eğitilmiş dedektör, segmentasyon ağı vb.) **kullanılmamıştır**; yalnızca klasik algoritmalar kullanılmıştır.
- Test verileri algoritma seçimi veya parametre ayarı için kullanılmamıştır; test referansları kilit commit'inden sonra okunmuştur.
- Kod, rapor ve yorumların içeriğinden öğrenci sorumludur.

## 12. Veri seti atfı ve kaynaklar
- V. Ulman vd., "An objective comparison of cell-tracking algorithms", *Nature Methods* 14, 1141–1152 (2017).
- M. Maška vd., "The Cell Tracking Challenge: 10 years of objective benchmarking", *Nature Methods* 20, 1010–1020 (2023).
- Veri seti kendi lisans ve kullanım koşullarına tabidir; bu repository veri setini yeniden dağıtmaz.
