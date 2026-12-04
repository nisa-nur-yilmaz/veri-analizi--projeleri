# Otel Öneri Sistemi

Bu projede, kullanıcının gideceği **ülke** ve **isteğini anlatan kısa bir metin** (örneğin "balayı için suit oda") alınarak uygun oteller öneren **içerik tabanlı** bir sistem geliştirilmiştir.

## Veri Seti

`Hotel_Reviews.csv`: Avrupa'daki otellere ait yorum ve puan verileri (Kaggle'daki "515K Hotel Reviews Data in Europe" veri seti). Dosya büyük olduğu için repoya eklenmemiştir. İndirip notebook ile aynı klasöre koy.

## Yöntem

1. Otel adresinden ülke bilgisi çıkarıldı.
2. Gereksiz sütunlar silindi, otellere ait etiketler (`Tags`) metne dönüştürülüp küçük harfe çevrildi.
3. NLTK ile metin işleme: tokenizasyon, durak kelimelerin (stopwords) çıkarılması, lemmatization.
4. Kullanıcının yazdığı metin ile otel etiketleri arasındaki ortak kelime sayısı **benzerlik skoru** olarak hesaplandı.
5. Seçilen ülkedeki oteller benzerliğe göre sıralanıp ortalama puana göre listelendi, ilk 5 otel önerildi.

## Kullanım Örnekleri

```python
recommend_hotel('Italy', 'I am going for a business trip')
recommend_hotel('UK', 'I am going on a honeymoon, I need a honeymoon suite room for 3 nights')
```

Fonksiyon otel adı, ortalama puan ve adres bilgisini döndürür.

## Geliştirme Fikirleri

- Ortak kelime sayısı yerine TF-IDF ve kosinüs benzerliği kullanmak
- Kullanıcı yorumlarındaki duygu analizini de skora katmak
- Basit bir arayüz (Streamlit vb.) eklemek

## Çalıştırma

```bash
pip install numpy pandas nltk
```

`otel_oneri_sistemi.ipynb` dosyasını Jupyter'de açıp hücreleri sırayla çalıştır. İlk çalıştırmada NLTK için `stopwords` ve `punkt` paketlerinin indirilmesi gerekebilir.
