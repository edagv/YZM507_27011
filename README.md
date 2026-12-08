# Klasik Görüntü İşleme ile Hücre Segmentasyonu, Sayımı ve Zamansal Analizi

Görüntü İşleme Yüksek Lisans Ara Sınav Projesi. Cell Tracking Challenge **Fluo-N2DH-GOWT1** veri setinde, yalnızca klasik yöntemlerle (OpenCV, scikit-image, SciPy) hücre sayımı yapılır; yöntemler kontrollü deneylerle karşılaştırılır, nihai pipeline doğrulama kümesiyle seçilir ve bağımsız test kümesinde değerlendirilir. Derin öğrenme / önceden eğitilmiş model **kullanılmamıştır**.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KULLANICI_ADI/REPO_ADI/blob/main/main.ipynb)
> Yukarıdaki bağlantıda `KULLANICI_ADI/REPO_ADI` kısmını kendi GitHub bilgilerinizle değiştirin.

## Veri seti
- Sayfa: https://celltrackingchallenge.net/2d-datasets/
- Eğitim arşivi (resmî): https://data.celltrackingchallenge.net/training-datasets/Fluo-N2DH-GOWT1.zip
- Veri seti **bu repoda yoktur**; notebook arşivi otomatik indirir (`data/` klasörü `.gitignore`'dadır). Resmî test arşivi kullanılmaz; 01 ve 02 sekansları eğitim arşivinden alınır.

## Rastgele seed
`seed = (öğrenci numarasının son 5 hanesi) + 2026` — değer `selected_frames.csv` ve `final_pipeline.json` içinde kayıtlıdır. Seçim, algoritma geliştirilmeden önce yapılır ve aynı seed ile her çalıştırmada aynı görüntüleri verir.

| Küme | Adet | Kaynak |
|---|---|---|
| Geliştirme | 10 | Sekans 01 |
| Doğrulama | 5 | Sekans 01 (geliştirmeden ≥5 kare uzakta) |
| Test | 15 (3 blok × 5 ardışık kare) | Sekans 02 (bloklar arası ≥5 kare boşluk) |

## Yazılım gereksinimleri
Python 3.10+ ve `requirements.txt` (notebook çalışınca tam sürümlerle yeniden yazılır). Google Colab'da ek kurulum gerekmez.

## Çalıştırma (Google Colab)
1. `main.ipynb` dosyasını Colab'da açın (rozet bağlantısı veya *Dosya → Not defteri yükle*).
2. İlk hücredeki `STUDENT_NO_LAST5` değerine öğrenci numaranızın **son 5 hanesini** yazın.
3. Hücreleri **yukarıdan aşağıya sırayla** çalıştırın (*Çalışma zamanı → Tümünü çalıştır* "kilit" hücresinde bilerek durur):
   - Aşama 0–2: kurulum, veri indirme, seçim → `selected_frames.csv`
   - Aşama 3–6: baseline, yoğunluk/filtre/segmentasyon/morfoloji deneyleri → `experiments.csv`
   - Aşama 7: doğrulama ve nihai seçim → `validation_results.csv`, `final_pipeline.json`
   - Aşama 8: **kilitli test tahminleri** → `test_predictions_locked.csv` (referanslar okunmaz)
4. **Dur ve ayrı bir commit yapın** (aşağıya bakın), sonra `LOCK_COMMITTED = True` yapıp devam edin.
5. Aşama 9: test metrikleri, tablolar ve grafikler → `test_results.csv`, `test_summary.csv`, `figures/…`

### Test güvenliği (commit protokolü)
```bash
# Aşama 8 bittikten sonra, test referansları açılmadan:
git add main.ipynb final_pipeline.json test_predictions_locked.csv experiments.csv validation_results.csv selected_frames.csv
git commit -m "LOCK: nihai pipeline ve test tahminleri (test referansları okunmadan)"
git push
# Ardından Aşama 9 çalıştırılır; sonuç dosyaları İKİNCİ bir commit ile gönderilir:
git add test_results.csv test_summary.csv test_block_summary.csv dev_val_test_comparison.csv temporal_stats.csv figures/
git commit -m "Test sonuçları ve analizler"
git push
```
Notebook'u GitHub'a yüklemeden önce **tüm çıktıları temizleyin** (Colab: *Düzenle → Tüm çıktıları temizle*); veri seti görüntüleri repoya girmemelidir.

## Nihai pipeline (kısa)
`final_pipeline.json` dosyasındaki konfigürasyon: yoğunluk dönüşümü → uzamsal filtre → segmentasyon → morfoloji → (gerekirse) mesafe dönüşümü + watershed → minimum alan süzgeci → bağlı bileşen sayımı. Seçilen pipeline ve tüm parametreler, doğrulama MAE'sine göre notebook tarafından otomatik belirlenir.

## Dosyalar
| Dosya | İçerik |
|---|---|
| `main.ipynb` | Tüm uygulama (Colab/Jupyter) |
| `requirements.txt` | Kütüphane sürümleri |
| `selected_frames.csv` | Seçilen kareler, gruplar, seed |
| `reference_counts_dev_val.csv` | Geliştirme/doğrulama referans hücre sayıları |
| `dataset_summary.csv` | Görüntü boyutu, veri tipi, yoğunluk istatistikleri |
| `experiments.csv` | ≥10 kontrollü deney (yöntem, parametre, MAE …) |
| `min_area_sensitivity.csv` | Minimum alan parametresine duyarlılık |
| `validation_results.csv` | A/B/C aday pipeline doğrulama sonuçları |
| `final_pipeline.json` | Sabitlenmiş nihai ve baseline konfigürasyonu |
| `test_predictions_locked.csv` | Referanslar okunmadan kaydedilen test tahminleri |
| `test_results.csv` | Test referansları ve kare bazında hatalar |
| `test_summary.csv`, `test_block_summary.csv` | Özet test metrikleri (MAE, RMSE, Bias, Exact, süre) |
| `dev_val_test_comparison.csv` | Geliştirme / doğrulama / test MAE karşılaştırması |
| `temporal_stats.csv` | Ardışık karelerdeki sayım değişimi |
| `figures/` | Veri görüntüsü içermeyen grafikler (akış diyagramı, zamansal grafik, deney çubuk grafiği …) |

`figures_private/` (veri seti görüntüsü içeren şekiller) GitHub'a yüklenmez; raporda kullanılır.

## Veri seti atfı
V. Ulman et al., "An objective comparison of cell-tracking algorithms", *Nature Methods* 14, 1141–1152 (2017); M. Maška et al., "The Cell Tracking Challenge: 10 years of objective benchmarking", *Nature Methods* 20, 1010–1020 (2023).
