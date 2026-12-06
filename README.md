# Klasik Görüntü İşleme ile Hücre Segmentasyonu, Sayımı ve Zamansal Analizi

Görüntü İşleme dersi, yüksek lisans ara sınav projesi.
Cell Tracking Challenge **Fluo-N2DH-GOWT1** veri setindeki floresan mikroskop görüntülerinde hücreleri
yalnızca klasik yöntemlerle (yoğunluk dönüşümü, uzamsal filtreleme, eşikleme, morfoloji,
distance transform + watershed) segmente edip sayan bir sistemdir. Derin öğrenme kullanılmaz.

## Veri seti

- Sayfa: https://celltrackingchallenge.net/2d-datasets/
- Eğitim arşivi: https://data.celltrackingchallenge.net/training-datasets/Fluo-N2DH-GOWT1.zip
- Notebook, veri seti `data/Fluo-N2DH-GOWT1/` altında yoksa arşivi kendisi indirip açar.
  Farklı bir konum kullanmak için `CTC_DATA_ROOT` ortam değişkeni tanımlanabilir.
- Veri setinin görüntüleri ve anotasyonları bu repoya **yüklenmez** (`.gitignore`).

## Tekrarlanabilirlik

- **Random seed:** `27024 + 2026 = 29050` (öğrenci numarasının son 5 hanesi + 2026)
- Geliştirme: sekans 01'den 10 kare, doğrulama: sekans 01'den 5 kare, test: sekans 02'den 3 × 5 ardışık kare
- Seçim kuralları ve deterministik tekrar prosedürü notebook'un 2. bölümünde açıklanır. Sonuç: `selected_frames.csv`

## Kurulum ve çalıştırma

```bash
python -m venv .venv && source .venv/bin/activate     # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook main.ipynb
```

Google Colab'da: notebook'u açın, ilk hücreden önce `!pip install -q tifffile` çalıştırın.
Veri seti otomatik indirilir. Üretilen CSV/JSON dosyalarını GitHub'a eklemek için indirin.

### Çalıştırma sırası (tek notebook, yukarıdan aşağı)

1. **Bölüm 0–7:** veri seçimi, referanslar, baseline, deneyler, doğrulama ve nihai pipeline seçimi
2. **Bölüm 8 (kilit):** test tahminleri referanslar okunmadan `test_predictions_locked.csv` dosyasına yazılır.
   Ardından **ayrı bir commit** atılır:
   ```bash
   git add final_pipeline.json test_predictions_locked.csv experiments.csv validation_results.csv selected_frames.csv main.ipynb plots/ results/
   git commit -m "Lock final pipeline and test predictions (before reading test references)"
   git push
   ```
3. **Bölüm 9–10:** `RUN_TEST_EVALUATION = True` yapılır ve notebook yeniden çalıştırılır. Kilitli tahminler
   yeniden hesaplananlarla birebir karşılaştırılır (farklıysa hata verir). Test metrikleri, zamansal analiz
   ve hata örnekleri üretilir. Ardından ikinci commit atılır.

GitHub'a göndermeden önce notebook çıktılarını temizleyin (veri seti görüntüleri gömülmesin):
```bash
jupyter nbconvert --clear-output --inplace main.ipynb
```

## Nihai pipeline

Aşamaların sırası `final_pipeline.json` içinde kayıtlıdır:
yoğunluk dönüşümü → filtre → segmentasyon → morfoloji → (delik doldurma) → küçük nesne eleme →
(distance transform + watershed) → etiket sayımı.
Seçilen yöntem ve parametreler doğrulama MAE'sine göre otomatik belirlenir. Ayrıntılar raporda ve
`validation_results.csv` dosyasındadır.

## Üretilen dosyalar

| Dosya | İçerik |
|---|---|
| `selected_frames.csv` | Seçilen kareler, veri grubu, test bloğu, seed |
| `experiments.csv` | Kontrollü deneyler: yöntem, parametre, dev MAE/RMSE/Bias/süre |
| `validation_results.csv` | 3 aday pipeline + baseline doğrulama sonuçları ve seçim |
| `final_pipeline.json` | Nihai ve baseline konfigürasyonları, kütüphane sürümleri |
| `test_predictions_locked.csv` | Test referansları okunmadan kaydedilen tahminler |
| `test_results.csv` | Kilitli tahminler + referans sayılar + hatalar |
| `results/` | Ek tablolar (veri inceleme, kare bazında doğrulama, test özeti, zamansal analiz) |
| `plots/` | Grafikler: deney MAE'leri, parametre taramaları, akış diyagramı, zamansal sayım, hata grafiği |
| `figures/` | Veri setinden görüntü içeren rapor şekilleri (GitHub'a yüklenmez) |
