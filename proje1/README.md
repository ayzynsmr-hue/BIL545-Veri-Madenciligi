# Proje 1 – Makine Öğrenmesi ile Obezite Sınıflandırması

## 1. Proje Bilgileri

- **Üniversite:** Üsküdar Üniversitesi
- **Eğitim Düzeyi:** Yüksek Lisans
- **Ders:** BIL545 – Veri Madenciliğinde İleri Konular
- **Ders Sorumlusu:** Selma Güzel
- **Hazırlayan:** Yunus Emre Ayaz
- **Çalışma Türü:** Bireysel Proje

## 2. Projenin Amacı

Bu çalışmanın amacı, bireylerin demografik özellikleri, beslenme alışkanlıkları ve fiziksel aktivite düzeylerinden yararlanarak obezite düzeylerinin makine öğrenmesi algoritmaları ile sınıflandırılmasıdır.

Çalışma kapsamında veri ön işleme, keşifsel veri analizi, sentetik veri incelemesi, sınıflandırma algoritmalarının karşılaştırılması, hiperparametre optimizasyonu ve nihai model değerlendirmesi gerçekleştirilmiştir.

## 3. Veri Kümesi

Çalışmada UCI Machine Learning Repository tarafından yayımlanan *Estimation of Obesity Levels Based On Eating Habits and Physical Condition* veri kümesi kullanılmıştır.

| Özellik | Değer |
|---|---:|
| Orijinal gözlem sayısı | 2111 |
| Temizlenmiş gözlem sayısı | 2087 |
| Orijinal bağımsız değişken sayısı | 16 |
| Senaryo B bağımsız değişken sayısı | 14 |
| Hedef sınıf sayısı | 7 |
| Eksik değer sayısı | 0 |

**Hedef değişken:** `NObeyesdad`

Veri kümesi kaynağı:

https://archive.ics.uci.edu/dataset/544

## 4. Araştırma Metodolojisi

- Veri kalitesi ve eksik değer kontrolleri
- Tekrarlanan kayıtların temizlenmesi
- Keşifsel veri analizi
- Sentetik veri kaynaklı metodolojik risklerin incelenmesi
- Hedef değişken sızıntısı riskinin değerlendirilmesi
- Boy ve ağırlık değişkenlerinin çıkarılması (Senaryo B)
- Sayısal değişkenlerin ölçeklendirilmesi
- Kategorik değişkenlerin One-Hot Encoding ile dönüştürülmesi
- Pipeline tabanlı veri ön işleme
- Beş katlı tabakalı çapraz doğrulama
- İç içe çapraz doğrulama ile hiperparametre optimizasyonu
- Sınıf bazlı performans değerlendirmesi
- Karmaşıklık matrisi analizi

## 5. Kullanılan Makine Öğrenmesi Algoritmaları

1. Logistic Regression
2. K-Nearest Neighbors (KNN)
3. Gaussian Naive Bayes
4. Decision Tree
5. Random Forest
6. Support Vector Machine (SVM)
7. Gradient Boosting

Ayrıca temel referans modelleri ve Python–WEKA karşılaştırmaları değerlendirilmiştir.

## 6. Performans Değerlendirme Ölçütleri

- Accuracy
- Balanced Accuracy
- Macro Precision
- Macro Recall
- Macro F1-Score
- Weighted F1-Score

Çok sınıflı sınıflandırma probleminde her sınıfın eşit ağırlıkla değerlendirilmesi amacıyla temel model seçim ölçütü olarak Macro F1-Score kullanılmıştır.

## 7. Hiperparametre Optimizasyonu

İlk model karşılaştırmalarında öne çıkan Random Forest ve Gradient Boosting algoritmaları GridSearchCV yöntemiyle optimize edilmiştir.

Optimizasyon sürecinde beş katlı dış ve üç katlı iç tabakalı çapraz doğrulama kullanılmıştır.

Nihai model olarak Random Forest algoritması seçilmiş ve eğitilen model JOBLIB formatında kaydedilmiştir.

## 8. Proje Dosyaları

| Dosya | Açıklama |
|---|---|
| BIL545_Proje1_Obezite.ipynb | Projenin ana Jupyter Notebook dosyası |
| Obesity_Original_Dataset.csv | Orijinal veri kümesi |
| obesity_scenario_B.arff | WEKA analizleri için veri kümesi |
| 01_Model_Performans_Karsilastirmasi.csv | Model performans karşılaştırmaları |
| 02_Hiperparametre_Optimizasyon_Sonuclari.csv | Optimizasyon sonuçları |
| 03_Optimizasyon_Performans_Tablosu.csv | Optimize edilen modellerin performansı |
| 04_Optimizasyon_Oncesi_Sonrasi.csv | Optimizasyon öncesi ve sonrası karşılaştırma |
| 05_En_Iyi_Hiperparametreler.csv | En iyi hiperparametre kombinasyonları |
| 06_Sinif_Bazli_Performans.csv | Sınıf bazlı performans ölçütleri |
| 07_Karmasiklik_Matrisi.csv | Karmaşıklık matrisi |
| 08_Normalize_Karmasiklik_Matrisi.csv | Normalize edilmiş karmaşıklık matrisi |
| 09_Nihai_Model_Hiperparametreleri.csv | Nihai model parametreleri |
| 10_Nihai_Model_OOF_Tahminleri.csv | Çapraz doğrulama dış kat tahminleri |
| Random_Forest_Senaryo_B.joblib | Eğitilmiş nihai model |

## 9. Kullanılan Teknolojiler

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- WEKA
- GitHub

## 10. Projenin Çalıştırılması

Proje dosyaları aynı klasöre indirilmelidir.

Gerekli Python kütüphaneleri kurulduktan sonra `BIL545_Proje1_Obezite.ipynb` dosyası Jupyter Notebook ortamında açılarak hücreler sırasıyla çalıştırılabilir.

Hiperparametre optimizasyonu, donanım özelliklerine bağlı olarak uzun sürebilir.

## 11. Çalışmanın Sınırlılıkları

Veri kümesinin önemli bir bölümünün sentetik olarak üretilmiş olması, modellerin gerçek yaşam verilerine genellenebilirliğini sınırlayabilir.

Boy ve ağırlık değişkenleri, hedef değişken sızıntısı riskini azaltmak amacıyla temel sınıflandırma senaryosundan çıkarılmıştır.

Model seçimi ve performans değerlendirmesinin aynı veri kümesine dayanması nedeniyle elde edilen sonuçlar bağımsız bir dış doğrulama olarak değerlendirilmemelidir.

Çalışma akademik araştırma amaçlıdır ve klinik tanı aracı olarak kullanılmak üzere geliştirilmemiştir.

## 12. Sonuç

Bu çalışmada obezite düzeylerinin makine öğrenmesi yöntemleriyle sınıflandırılması sistematik bir veri madenciliği yaklaşımıyla ele alınmıştır.

Veri ön işleme, model karşılaştırması, hiperparametre optimizasyonu ve ayrıntılı performans değerlendirmeleri sonucunda Random Forest algoritması nihai model olarak belirlenmiştir.

Çalışmanın tüm analiz kodları, performans tabloları ve model çıktıları araştırmanın tekrarlanabilirliğini desteklemek amacıyla bu GitHub deposunda paylaşılmıştır.

---

Üsküdar Üniversitesi – BIL545 Veri Madenciliğinde İleri Konular – 2026
https://colab.research.google.com/drive/1nOTQBvIyfGgFcB3T97z9QWi_PitXS_GK
