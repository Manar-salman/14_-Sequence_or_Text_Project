# Sequence / Text Model – Project Report
## تم بواسطة: منار سلمان

### 1. Problem and Dataset | المشكلة والبيانات
الهدف من المشروع هو تصنيف مراجعات الأفلام إلى إيجابية أو سلبية. استخدمت مجموعة بيانات **IMDB Movie Reviews** التي تحتوي على 50,000 مراجعة.
- **Task:** Binary Sentiment Analysis.
- **Data Source:** `tf.keras.datasets.imdb`.

### 2. Model Architecture | هيكلية النموذج
اخترت نموذج **LSTM** (Long Short-Term Memory) لأنه يتفوق في فهم السياق والترابط بين الكلمات في النصوص الطويلة مقارنة بالشبكات العادية.
- **Embedding Layer:** 64 dimensions.
- **LSTM Layers:** طبقتين (64 وحدة ثم 32 وحدة) لمعالجة التسلسل.
- **Dropout:** بنسبة 0.3 لمنع الإفراط في التعلم (Overfitting).
- **Output:** طبقة Dense مع دالة Sigmoid للتصنيف الثنائي.

### 3. Results | النتائج
حقق النموذج نتائج قوية جداً بعد 5 دورات تدريبية (Epochs):
- **Final Test Accuracy:** 83.63%.
- **Observations:** لاحظت أن استخدام الـ **GPU** قلل وقت التدريب بشكل كبير جداً مقارنة بالـ CPU. كما أن منحنى الدقة (Accuracy Plot) أظهر تحسناً مستمراً مما يدل على كفاءة النموذج.

### 4. Limitations | القيود والتطوير المستقبلي
- النموذج الحالي يعمل جيداً على النصوص الإنجليزية فقط.
- يمكن تحسين الدقة أكثر عبر تجربة نموذج **BERT** (Transformers) كما هو مقترح في دليل المشروع، لكنه يتطلب موارد حسابية أعلى.

---
**Developed by: Manar Salman**
