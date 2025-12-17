# 🚗 Car Price Prediction System: A Machine Learning Approach

### 📋 Project Abstract (Proje Özeti)

Bu proje, ikinci el araç piyasasındaki fiyatlandırma dinamiklerini analiz etmek ve yüksek doğruluklu fiyat tahmini yapabilmek amacıyla geliştirilmiş bir makine öğrenmesi (Machine Learning) çalışmasıdır.

Çalışmada, **Kaggle** veri havuzundan temin edilen geniş kapsamlı ve çok değişkenli bir veri seti kullanılmıştır. Ham veri üzerinde istatistiksel analizler, veri ön işleme, aykırı değer tespiti ve öznitelik mühendisliği süreçleri titizlikle uygulanmıştır. Elde edilen temiz veri seti üzerinden Regresyon algoritmaları eğitilmiş ve modelin başarısı test verileriyle doğrulanmıştır.

---

### 🛠️ Technical Architecture
* **Dataset Source:** Kaggle Open Datasets
* **Data Manipulation:** Pandas, NumPy
* **Machine Learning Models:** Scikit-Learn (Random Forest Regressor)
* **Visualization & UI:** Streamlit

---

### 🧪 Model Validation Case Study (Model Doğrulama Çalışması)

Modelin gerçek hayat performansını test etmek için canlı satış sitelerinden alınan rastgele bir araç ilanı test edilmiştir.

**Step 1: The Ground Truth (Gerçek Piyasa Verisi)**
Aşağıda, popüler bir araç satış sitesinden alınan gerçek bir ilan bulunmaktadır.
<br>
<img src="assets/real-listing.jpeg" width="600">
<br>
*(Figure 1: Real-world listing used for validation.)*

**Step 2: Data Input (Veri Girişi)**
Aracın özellikleri (Yıl, KM, Model, Vites Tipi vb.) geliştirilen arayüze girilmiştir.
<br>
<img src="assets/app-interface.jpeg" width="600">
<br>
*(Figure 2: Streamlit interface designed for user input.)*

**Step 3: Prediction Result (Tahmin Sonucu)**
Modelin bu araç için ürettiği fiyat tahmini aşağıdadır. Model, piyasa gerçeklerine son derece yakın bir sonuç üretmiştir.
<br>
<img src="assets/prediction-result.jpeg" width="600">
<br>
<br>
<img src="assets/prediction-result-2.jpeg" width="600">
<br>
*(Figure 3: The model's predicted price output.)*

---

### ⚠️ Confidentiality (Gizlilik)
Bu çalışma, akademik kapsamda gerçekleştirilmiş olup, model mimarisi ve kaynak kodlar veri gizliliği nedeniyle bu repository üzerinde açık kaynak olarak paylaşılmamıştır.

---
### 👤 Author
**[Berat Gültekin]**
Software Engineering Student
