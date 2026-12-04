# Spam Yorum Tespiti

Bu projede YouTube yorumları **spam** veya **spam değil** olarak sınıflandırılmıştır.

## Veri Seti

[YouTube Spam Collection](https://archive.ics.uci.edu/dataset/380/youtube+spam+collection) veri setinden `Youtube01-Psy.csv` dosyası (Psy kanalına ait yaklaşık 350 yorum). Dosyayı indirip notebook ile aynı klasöre koy.

## Yöntem

1. Yalnızca `CONTENT` (yorum metni) ve `CLASS` (0 = spam değil, 1 = spam) sütunları kullanıldı.
2. Yorumlar `CountVectorizer` ile kelime sayım vektörlerine dönüştürüldü.
3. Veri %80 eğitim, %20 test olarak bölündü.
4. **Bernoulli Naive Bayes** modeli eğitildi.

## Sonuç

| Model | Test doğruluğu |
|-------|----------------|
| Bernoulli Naive Bayes | ~%98,6 |

E�itilen model yeni bir yorum için de tahmin yapabilir:

```python
sample = "Lack of information!"
model.predict(cv.transform([sample]).toarray())   # ['Not Spam']
```

## Not

Veri seti küçük olduğu için sonuç yüksek çıkmış olabilir. Daha güvenilir bir değerlendirme için çapraz doğrulama ve diğer YouTube spam dosyalarıyla (Youtube02-05) test etmek faydalı olur.

## Çalıştırma

```bash
pip install numpy pandas scikit-learn
```

`spam_yorumlari_tespiti.ipynb` dosyasını Jupyter'de açıp hücreleri sırayla çalıştır.
