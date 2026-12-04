# YSA ile El Yazısı Rakam Tanıma (MNIST)

Bu projede, **Yapay Sinir Ağı (YSA)** kullanılarak 0-9 arasındaki el yazısı rakamlar sınıflandırılmıştır. Model Keras/TensorFlow ile oluşturulmuş ve MNIST veri seti üzerinde eğitilmiştir.

## Veri Seti

[MNIST](http://yann.lecun.com/exdb/mnist/) veri seti, `keras.datasets` üzerinden otomatik olarak indirilir (ayrıca veri dosyası yüklemeye gerek yoktur).

| Küme | Görüntü sayısı | Boyut |
|------|----------------|-------|
| Eğitim | 60.000 | 28x28 piksel (gri tonlama) |
| Test | 10.000 | 28x28 piksel (gri tonlama) |

## Model Mimarisi

| Katman | Açıklama |
|--------|----------|
| `Flatten` | 28x28 görüntüyü 784 uzunluğunda vektöre çevirir |
| `Dense(16)` | 16 nöronlu gizli katman, `sigmoid` aktivasyonu |
| `Dense(10)` | 10 nöronlu çıkış katmanı, `softmax` aktivasyonu (her rakam için olasılık) |

**Eğitim ayarları:**
- Kayıp fonksiyonu: `categorical_crossentropy`
- Optimizasyon: `adam`
- Metrik: doğruluk (accuracy)
- Epoch sayısı: 15
- Etiketler `to_categorical` ile one-hot formatına çevrilmiştir

## Sonuçlar

15 epoch sonunda:

| | Doğruluk | Kayıp |
|--|----------|-------|
| Eğitim | ~%89,4 | ~0,359 |
| Doğrulama (test) | ~%89,9 | ~0,351 |

Notebook'un sonunda test kümesindeki ilk 10 görüntü, modelin tahminleriyle birlikte görselleştirilmiştir.

## Kullanılan Kütüphaneler

- Python 3
- NumPy
- Matplotlib
- TensorFlow / Keras

Kurulum:

```bash
pip install numpy matplotlib tensorflow
```

## Nasıl Çalıştırılır?

1. Bu repoyu indir veya klonla.
2. Jupyter Notebook'u aç:
   ```bash
   jupyter notebook
   ```
3. `ysa_ile_el_yazisi_rakam_analizi.ipynb` dosyasını açıp hücreleri sırayla çalıştır.

## Geliştirme Fikirleri

- Piksel değerlerini 0-1 aralığına normalize etmek (`X_train / 255.0`); doğruluğu belirgin şekilde artırabilir.
- Gizli katman nöron sayısını artırmak veya birden fazla gizli katman eklemek.
- `sigmoid` yerine `relu` aktivasyonunu denemek.
- Evrişimli sinir ağı (CNN) ile karşılaştırma yapmak.
- Karışıklık matrisi (confusion matrix) ile hangi rakamların karıştırıldığını incelemek.
