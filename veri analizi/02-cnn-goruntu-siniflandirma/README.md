# CNN ile Görüntü Sınıflandırma (CIFAR-10)

Bu projede **evrişimli sinir ağı (CNN)** ile CIFAR-10 veri setindeki görüntüler 10 sınıfa ayrılmıştır.

## Veri Seti

[CIFAR-10](https://www.cs.toronto.edu/~kriz/cifar.html): 32x32 piksel renkli görüntüler, 50.000 eğitim ve 10.000 test örneği, 10 sınıf (uçak, otomobil, kuş, kedi, geyik, köpek, kurbağa, at, gemi, kamyon). Veri Keras ile otomatik indirilir.

## Ön İşleme

- Piksel değerleri 255'e bölünerek 0-1 aralığına ölçeklendi.
- Etiketler `to_categorical` ile one-hot formata çevrildi.

## Model Mimarisi

| Katman | Açıklama |
|--------|----------|
| `Conv2D(32, 3x3)` + `ReLU` | İlk özellik çıkarımı |
| `MaxPooling2D(2x2)` | Boyut azaltma |
| `Conv2D(64, 3x3)` + `ReLU` | |
| `MaxPooling2D(2x2)` | |
| `Conv2D(64, 3x3)` + `ReLU` | |
| `Flatten` | |
| `Dense(64)` + `ReLU` | |
| `Dense(10)` + `softmax` | Sınıf olasılıkları |

Optimizasyon: `adam`, kayıp: `categorical_crossentropy`, 15 epoch.

## Sonuçlar

| | Doğruluk |
|--|----------|
| Eğitim (15. epoch) | ~%83,2 |
| Test | ~%69,3 |

E�itim ve test doğruluğu arasındaki fark, modelin **aşırı öğrenme (overfitting)** eğiliminde olduğunu gösteriyor.

## Geliştirme Fikirleri

- Veri artırma (data augmentation) uygulamak
- `Dropout` ve `BatchNormalization` katmanları eklemek
- Early stopping kullanmak
- Daha derin bir mimari veya transfer learning (örn. ResNet, MobileNet) denemek

## Çalıştırma

```bash
pip install tensorflow matplotlib
```

`cnn_ile_goruntu_siniflandirma.ipynb` dosyasını Jupyter'de açıp hücreleri sırayla çalıştır.
