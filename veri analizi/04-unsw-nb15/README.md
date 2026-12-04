# UNSW-NB15 ile Ağ Saldırısı Tespiti

Bu projede UNSW-NB15 veri seti kullanılarak ağ trafiği **normal** veya **saldırı** olarak sınıflandırılmış ve birkaç makine öğrenmesi modeli karşılaştırılmıştır.

## Veri Seti

[UNSW-NB15](https://research.unsw.edu.au/projects/unsw-nb15-dataset): eğitim ve test olarak ayrılmış iki dosya (`UNSW_NB15_training-set.csv`, `UNSW_NB15_testing-set.csv`). Toplam yaklaşık 257.000 kayıt, saldırı oranı yaklaşık %64.

Veri boyutu nedeniyle repoya eklenmemiştir. İki dosyayı indirip notebook ile aynı klasöre koy.

## Yöntem

1. **Keşifsel analiz:** Eksik değer ve yinelenen kayıt kontrolü, sınıf dengesi grafiği.
2. **Özellik temizleme:** `id` ve `attack_cat` sütunları çıkarıldı. Korelasyonu 0,98'in üzerinde olan özellikler elendi.
3. **Kodlama ve ölçekleme:** Kategorik değişkenler `LabelEncoder`, sayısal değişkenler `StandardScaler` ile işlendi.
4. **Modeller:** Decision Tree, Random Forest, Gaussian Naive Bayes ve Recursive Feature Elimination (RFE) ile Random Forest. Eğitim/test oranı %70/%30.
5. **Değerlendirme:** Doğruluk, precision, recall ve eğitim süresi karşılaştırması.

## Sonuçlar

> Model karşılaştırma tablosunu ekle: notebook'taki son hücreyi (`df_models`) çalıştırdıktan sonra sonuçları buraya yaz.

| Model | Doğruluk | Precision | Recall | Eğitim süresi |
|-------|----------|-----------|--------|---------------|
| Decision Tree | | | | |
| Random Forest | | | | |
| Gaussian Naive Bayes | | | | |
| Random Forest + RFE | | | | |

## Çalıştırma

```bash
pip install numpy pandas matplotlib seaborn scikit-learn
```

`unsw-nb15.ipynb` dosyasını Jupyter'de açıp hücreleri sırayla çalıştır.
