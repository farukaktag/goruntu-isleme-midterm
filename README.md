# Hücre Segmentasyonu ve Sayımı – Görüntü İşleme Ara Sınav Projesi

Cell Tracking Challenge Fluo-N2DH-GOWT1 veri setindeki floresan mikroskop görüntülerinde hücreleri klasik görüntü işleme yöntemleriyle sayan bir pipeline. Derin öğrenme kullanılmadı.

## Sonuçlar

| Yöntem | Doğrulama MAE | Test MAE |
|---|---|---|
| Baseline (Otsu + bağlı bileşen) | 8.4 | 7.2 |
| Nihai pipeline | 1.4 | 1.8 |

Nihai pipeline: histogram eşitleme → Gaussian 9×9 → K-means (k=3) → dilation (5×5) + delik doldurma → 250 pikselden küçük nesnelerin elenmesi → bağlı bileşen sayımı. Parametreler `final_pipeline.json` dosyasında.

## Çalıştırma

Python 3.13 ile çalıştırıldı.

```
pip install -r requirements.txt
```

Veri seti `data/Fluo-N2DH-GOWT1/` klasöründe yoksa notebook kendisi indiriyor. `main.ipynb` yukarıdan aşağı çalıştırılıyor.

Seed: 29050 (27024 + 2026). Seçilen kareler `selected_frames.csv` dosyasında.

## Commit sırası

- `50a650b`: nihai pipeline ve test tahminleri, test referansları okunmadan kaydedildi.
- Sonraki commit: test değerlendirmesi, zamansal analiz, notebook açıklamalarının düzenlenmesi.

## Dosyalar

- `experiments.csv`: geliştirme kümesindeki deneyler
- `validation_results.csv`: aday pipeline'ların doğrulama sonuçları
- `final_pipeline.json`: nihai pipeline ve baseline parametreleri, kütüphane sürümleri
- `test_predictions_locked.csv`: kilitli test tahminleri
- `test_results.csv`: test referanslarıyla karşılaştırma
- `plots/`, `results/`: grafikler ve ek tablolar

Veri setine ait görüntüler repoya eklenmedi.
