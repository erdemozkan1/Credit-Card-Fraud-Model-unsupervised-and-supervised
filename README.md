# Credit Card Fraud Detection (Supervised & Unsupervised Learning)

Bu proje, kredi kartı işlemlerinde dolandırıcılık (fraud) faaliyetlerini tespit etmek amacıyla hem **Gözetimli (Supervised)** hem de **Gözetimsiz (Unsupervised)** makine öğrenmesi algoritmalarını karşılaştırmalı olarak uygulayan uçtan uca bir veri bilimi çalışmasıdır.

Proje, özellikle finansal veri setlerinde sıkça karşılaşılan **aşırı sınıf dengesizliği (highly imbalanced data)** problemiyle başa çıkmak için çeşitli örnekleme (sampling) tekniklerini ve model performans metriklerini optimize etmeye odaklanmıştır.

---

## 🚀 Proje Özellikleri

- **Veri Önişleme & Keşifsel Veri Analizi (EDA):** Eksik değer kontrolü, `Time` ve `Amount` özniteliklerinin ölçeklendirilmesi (RobustScaler/StandardScaler), sınıf dağılımlarının ve korelasyon matrislerinin görselleştirilmesi.
- **Boyut Azaltma (Dimensionality Reduction):** Gizlilik nedeniyle PCA (Temel Bileşen Analizi) dönüşümü uygulanmış özniteliklerin yapısal analizi.
- **Sınıf Dengesizliği Çözümleri:**
  - Rastgele Alt Örnekleme (Random Under-sampling)
  - SMOTE (Synthetic Minority Over-sampling Technique) ile yapay veri üretimi
- **Gözetimli Öğrenme Modelleri:**
  - Lojistik Regresyon (Logistic Regression)
  - Destek Vektör Makineleri (SVM)
  - Karar Ağaçları (Decision Trees)
  - Rastgele Orman (Random Forest)
  - XGBoost Sınıflandırıcısı
- **Gözetimsiz Öğrenme (Anomali Tespiti):**
  - Isolation Forest
  - Local Outlier Factor (LOF)
- **Performans Değerlendirme:** Doğruluk (Accuracy) metriğinin yanı sıra dolandırıcılık vakalarında hayati önem taşıyan **Precision (Kesinlik), Recall (Duyarlılık), F1-Score** ve **ROC-AUC** metriklerinin analizi.

---

## 📊 Veri Seti Hakkında

Projede, Avrupa'daki kart sahiplerinin Eylül 2013'teki kredi kartı işlemlerini içeren popüler Kaggle Kredi Kartı Dolandırıcılığı veri seti kullanılmıştır.
- **Toplam İşlem Sayısı:** 284.807
- **Dolandırıcılık (Fraud) Sayısı:** 492 (Tüm veri setinin yalnızca %0.172'si)
- **Öznitelikler:** Güvenlik ve gizlilik nedeniyle arka planda PCA ile dönüştürülmüş `V1` - `V28` arası sayısal bileşenler, işlemin zamanını belirten `Time`, işlem tutarını belirten `Amount` ve hedef değişken olan `Class` (0: Normal İşlem, 1: Dolandırıcılık).

---

## 🛠️ Kurulum ve Gereksinimler

Projeyi yerel ortamınızda çalıştırmak veya test etmek için aşağıdaki adımları takip edebilirsiniz.

1. Bu depoyu bilgisayarınıza klonlayın:
```bash
git clone [https://github.com/erdemozkan1/Credit-Card-Fraud-Model-unsupervised-and-supervised.git](https://github.com/erdemozkan1/Credit-Card-Fraud-Model-unsupervised-and-supervised.git)
cd Credit-Card-Fraud-Model-unsupervised-and-supervised
```
2. Gerekli kütüphaneleri yükleyin:
```Bash
pip install numpy pandas scikit-learn matplotlib seaborn xgboost imbalanced-learn
```
3. Jupyter Notebook'u başlatarak projeyi inceleyin:
```Bash
jupyter notebook "credit card fraud detecttion.ipynb"
```
## 💻 Kullanılan Teknolojiler
**Dil**: Python 3.x  
**Veri Analizi & Manipülasyon**: Pandas, NumPy  
**Görselleştirme**: Matplotlib, Seaborn  
**Makine Öğrenmesi (ML):** Scikit-learn, XGBoost, Imbalanced-learn (SMOTE için)  
## 📈 Model Sonuçları ve Çıkarımlar
**Sınıf Dengesizliğinin Etkisi:** Ham veri seti üzerinde doğrudan eğitilen modellerin %99.9 gibi yüksek Accuracy oranları vermesine rağmen, hedef anomali sınıfını (Fraud) yakalamada (Recall) başarısız olduğu ve yanıltıcı sonuçlar ürettiği doğrulanmıştır.
SMOTE ve Örnekleme Başarısı: Dengeli örnekleme (özellikle SMOTE ve akıllı Under-sampling) teknikleri uygulandıktan sonra modellerin anomali yakalama yeteneği (Recall değeri) ve F1-skorları ciddi ölçüde optimize edilmiştir.
Gözetimli ve Gözetimsiz Karşılaştırması: Ensemble gözetimli modeller (Random Forest, XGBoost) etiketli verilerle en yüksek başarıyı yakalarken; Isolation Forest gibi gözetimsiz yöntemlerin, gelecekte etiketlenmemiş yeni dolandırıcılık varyasyonlarını yakalamada ne kadar güçlü bir alternatif yapı sunduğu analiz edilmiştir.
