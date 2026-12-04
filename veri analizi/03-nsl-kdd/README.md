# NSL-KDD ile Ağ Saldırısı Tespiti

Bu projede ağ trafiği kayıtları **normal** veya **saldırı** olarak sınıflandırılmış (ikili sınıflandırma) ve farklı makine öğrenmesi modelleri karşılaştırılmıştır.

## Veri Seti

[NSL-KDD](https://www.unb.ca/cic/datasets/nsl.html) (`KDDTrain+.txt`): 125.972 ağ bağlantı kaydı, 41 özellik + saldırı etiketi + zorluk seviyesi.

Veri boyutu nedeniyle repoya eklenmemiştir. Dosyayı indirip `KDDTrain+.txt` adıyla notebook ile aynı klasöre koy.

## Yöntem

1. **Etiketleme:** Tüm saldırı türleri tek `attack` sınıfında, trafik `normal` olarak birleştirildi.
2. **Ön işleme:** Sayısal özellikler `RobustScaler` (medyan tabanlı) ile ölçeklendi, kategorik özellikler (`protocol_type`, `service`, `flag`) one-hot kodlandı. Sonuçta 122 özellik elde edildi.
3. **Boyut indirgeme:** PCA ile 20 bileşene indirme denendi.
4. **Modeller:** Eğitim/test oranı %80/%20.

## Sonuçlar (test seti)

| Model | Doğruluk | Precision | Recall |
|-------|----------|-----------|--------|
| Logistic Regression | %88,3 | %88,7 | %86,1 |
| Gaussian Naive Bayes | %91,6 | %92,5 | %89,3 |
| Linear SVC | %97,0 | %97,6 | %95,9 |
| Decision Tree | %99,9 | %99,9 | %99,9 |
| Random Forest | %99,9 | %99,9 | %99,8 |
| Derin sinir ağı (Keras) | ~%98,0 (doğrulama) | - | - |

Derin öğrenme modeli: dropout ve L1/L2 düzenlileştirme içeren çok katmanlı bir ağ, 10 epoch ile eğitildi.

Ayrıca karar ağacı ve Random Forest için en önemli özellikler grafikle gösterilmiştir.

## Notlar

- Ağaç tabanlı modellerin eğitim ve test doğruluğunun çok yüksek olması, bu veri setinde sınıfların kolay ayrışabildiğini gösterir. Gerçek ağ trafiğinde sonuçlar farklı olabilir.
- Bu çalışmada yalnızca `KDDTrain+` dosyası kullanılmıştır, ayrı bir `KDDTest+` değerlendirmesi yapılmamıştır.

## Çalıştırma

```bash
pip install numpy pandas matplotlib seaborn scikit-learn tensorflow xgboost
```

`NSL.ipynb` dosyasını Jupyter'de açıp hücreleri sırayla çalıştır.
