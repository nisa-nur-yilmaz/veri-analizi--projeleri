Veri Analizi ve Makine Öğrenmesi Projeleri
Bu repoda makine öğrenmesi, derin öğrenme, siber güvenlik ve doğal dil işleme alanlarında yaptığım projeler yer alıyor. Her proje kendi klasöründe, Jupyter Notebook ve açıklayıcı bir README ile bulunuyor.

Projeler
#	Proje	Konu	Yöntem	Sonuç
1	YSA ile El Yazısı Rakam Tanıma	Görüntü sınıflandırma	Yapay sinir ağı (Keras)	~%89,9 doğruluk
2	CNN ile Görüntü Sınıflandırma	Görüntü sınıflandırma (CIFAR-10)	Evrişimli sinir ağı	~%69,3 test doğruluğu
3	NSL-KDD Saldırı Tespiti	Siber güvenlik	Karar ağacı, Random Forest, SVM, derin öğrenme vb.	~%99,9 doğruluk (Random Forest)
4	UNSW-NB15 Saldırı Tespiti	Siber güvenlik	Karar ağacı, Random Forest, Naive Bayes, RFE	-
5	Otel Öneri Sistemi	Öneri sistemi	İçerik tabanlı öneri, NLP	-
6	Spam Yorum Tespiti	Metin sınıflandırma	Naive Bayes	~%98,6 doğruluk
Kullanılan Teknolojiler
Python, Pandas, NumPy, Scikit-learn, TensorFlow/Keras, XGBoost, NLTK, Matplotlib, Seaborn, Jupyter Notebook

Nasıl Çalıştırılır?
Repoyu indir veya klonla.
Gerekli kütüphaneleri kur:
pip install numpy pandas matplotlib seaborn scikit-learn tensorflow xgboost nltk
İlgili proje klasöründeki README'yi oku. Veri seti gerekiyorsa README'deki bağlantıdan indirip notebook ile aynı klasöre koy.
Notebook'u Jupyter ile aç ve hücreleri sırayla çalıştır.
Veri setleri boyutları nedeniyle repoya eklenmemiştir. MNIST ve CIFAR-10 verileri Keras ile otomatik indirilir.
