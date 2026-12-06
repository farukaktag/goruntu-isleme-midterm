# Hücre Segmentasyonu ve Sayımı – Görüntü İşleme Ara Sınav Projesi

Cell Tracking Challenge Fluo-N2DH-GOWT1 veri setindeki floresan mikroskop görüntülerinde hücreleri klasik görüntü işleme yöntemleriyle sayan bir pipeline. Derin öğrenme kullanılmadı.

## Sonuçlar

| Yöntem | Doğrulama MAE | Test MAE |
|---|---|---|
| Baseline (Otsu + bağlı bileşen) | 8.4 | 7.2 |
| Nihai pipeline | 1.4 | 1.8 |

Nihai pipeline: histogram eşitleme → Gaussian 9×9 → K-means (k=3) → dilation (5×5) + delik doldurma → 250 pikselden küçük nesnelerin elenmesi → bağlı bileşen sayımı. Parametreler `final_pipeline.json` dosyasında.

## Veri seti

- Veri seti sayfası: https://celltrackingchallenge.net/2d-datasets/
- Resmî indirme bağlantısı (eğitim verisi): https://data.celltrackingchallenge.net/training-datasets/Fluo-N2DH-GOWT1.zip
- Arşiv `data/` klasörüne açılmalıdır (`data/Fluo-N2DH-GOWT1/01`, `.../02`, `.../01_GT`, `.../02_GT`). Klasör yoksa notebook arşivi kendisi indirir.
- Veri setine ait görüntüler ve anotasyonlar repoya eklenmedi.

## Tekrarlanabilirlik

- Seed: 29050 (öğrenci numarasının son 5 hanesi 27024 + 2026)
- Seçilen kareler ve veri grupları: `selected_frames.csv`
- Yazılım: Python 3.13.17, numpy 2.5.5, scipy 1.18.1, pandas 3.1.2, matplotlib 3.11.2, opencv-python-headless 5.1.0.95, scikit-image 0.26.0, tifffile 2026.11.26, imagecodecs 2026.11.11 (`requirements.txt`). Python 3.15 ile bazı paketlerin hazır kurulum dosyaları bulunmadığı için Python 3.13 önerilir.

## Çalıştırma (Jupyter)

```
python -m venv .venv
.venv\Scripts\activate          # Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook main.ipynb
```

`main.ipynb` yukarıdan aşağı (Run All) çalıştırılır. Bölüm sırası: veri inceleme → kare seçimi → referans sayılar → baseline → kontrollü deneyler → doğrulama ve nihai seçim → test tahminlerinin kilitlenmesi → test değerlendirmesi → zamansal analiz. Kilitli tahmin dosyası mevcutsa üzerine yazılmaz; yeniden hesaplanan tahminlerin kilitli dosyayla aynı olduğu kontrol edilir.

Google Colab'da: notebook'u açıp ilk hücreden önce `!pip install -q tifffile imagecodecs` çalıştırmak yeterlidir; veri seti otomatik indirilir.

## Commit sırası

- `50a650b`: nihai pipeline ve test tahminleri, test referansları okunmadan kaydedildi.
- Sonraki commit: test değerlendirmesi, zamansal analiz, notebook açıklamalarının düzenlenmesi.

## Dosyalar

| Dosya | İçerik |
|---|---|
| `main.ipynb` | Bütün kod: veri seçimi, deneyler, doğrulama, kilit, test ve grafikler |
| `selected_frames.csv` | Seçilen kareler, veri grupları, test blokları ve seed |
| `experiments.csv` | 59 kontrollü deneyin yöntemleri, parametreleri ve geliştirme metrikleri |
| `validation_results.csv` | Aday pipeline'ların ve baseline'ın doğrulama sonuçları |
| `final_pipeline.json` | Nihai pipeline ve baseline parametreleri, kütüphane sürümleri |
| `test_predictions_locked.csv` | Test referansları okunmadan kaydedilen tahminler |
| `test_results.csv` | Test referansları, tahminler ve hatalar |
| `results/` | Veri inceleme istatistikleri, kare bazında doğrulama, test özeti, zamansal analiz tabloları |
| `plots/` | Deney grafikleri, parametre taramaları, akış diyagramı, zamansal sayım ve hata grafikleri |
