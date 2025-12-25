# हस्तलिखित अंक पहचान डेटासेट

## परियोजना परिचय

यह परियोजना मशीन लर्निंग के लिए हस्तलिखित अंक पहचान डेटासेट प्रदान करती है। डेटासेट 8x8 पिक्सेल के ग्रेस्केल चित्रों पर आधारित है, जहाँ प्रत्येक चित्र एक हस्तलिखित अंक (0-9) को दर्शाता है।

## डेटासेट संरचना

```
/vercel/sandbox/
├── X.csv              # फीचर डेटा (64 फीचर्स)
├── y.csv              # लक्ष्य लेबल (अंक 0-9)
└── v2_data/           # संस्करण 2 डेटासेट
    ├── data.csv       # पूर्ण डेटा (फीचर्स + लेबल)
    └── MLTable        # Azure ML टेबल कॉन्फ़िगरेशन फ़ाइल
```

## डेटा विवरण

### X.csv - फीचर डेटा
- **पंक्तियाँ**: 1,777 नमूने
- **स्तंभ**: 64 फीचर्स (कॉलम इंडेक्स 0-63)
- **डेटा प्रारूप**: प्रत्येक पंक्ति एक 8x8 पिक्सेल चित्र को दर्शाती है, जिसे 64 फीचर मानों में समतल किया गया है
- **पिक्सेल मान सीमा**: 0-16 (ग्रेस्केल मान)
- **डेटा प्रकार**: फ्लोटिंग पॉइंट संख्या

### y.csv - लेबल डेटा
- **पंक्तियाँ**: 1,777 लेबल
- **स्तंभ**: 1 स्तंभ (लेबल मान)
- **लेबल सीमा**: 0-9 (अंक 0 से 9 को दर्शाता है)
- **डेटा प्रकार**: पूर्णांक

### v2_data/data.csv - पूर्ण डेटासेट
- **पंक्तियाँ**: 1,778 (हेडर सहित)
- **स्तंभ**: 65 स्तंभ (64 फीचर्स + 1 लेबल स्तंभ)
- **प्रारूप**: CSV फ़ाइल, कॉमा से अलग
- **एन्कोडिंग**: ASCII

## उपयोग विधि

### Python उदाहरण

```python
import pandas as pd
import numpy as np
from sklearn.model_selection import train_test_split
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import accuracy_score, classification_report

# डेटा लोड करें
X = pd.read_csv('X.csv')
y = pd.read_csv('y.csv')

# या पूर्ण डेटासेट लोड करें
data = pd.read_csv('v2_data/data.csv')
X_full = data.iloc[:, :-1]  # पहले 64 स्तंभ फीचर्स हैं
y_full = data.iloc[:, -1]   # अंतिम स्तंभ लेबल है

# प्रशिक्षण और परीक्षण सेट में विभाजित करें
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)

# मॉडल प्रशिक्षित करें
model = RandomForestClassifier(n_estimators=100, random_state=42)
model.fit(X_train, y_train.values.ravel())

# भविष्यवाणी और मूल्यांकन
y_pred = model.predict(X_test)
accuracy = accuracy_score(y_test, y_pred)
print(f'सटीकता: {accuracy:.4f}')
print('\nवर्गीकरण रिपोर्ट:')
print(classification_report(y_test, y_pred))
```

### विज़ुअलाइज़ेशन उदाहरण

```python
import matplotlib.pyplot as plt

# एकल अंक को विज़ुअलाइज़ करें
def visualize_digit(index):
    digit = X.iloc[index].values.reshape(8, 8)
    label = y.iloc[index].values[0]
    
    plt.figure(figsize=(4, 4))
    plt.imshow(digit, cmap='gray', interpolation='nearest')
    plt.title(f'लेबल: {label}')
    plt.axis('off')
    plt.show()

# पहले 9 अंक प्रदर्शित करें
fig, axes = plt.subplots(3, 3, figsize=(8, 8))
for i, ax in enumerate(axes.flat):
    digit = X.iloc[i].values.reshape(8, 8)
    label = y.iloc[i].values[0]
    ax.imshow(digit, cmap='gray')
    ax.set_title(f'लेबल: {label}')
    ax.axis('off')
plt.tight_layout()
plt.show()
```

## Azure ML एकीकरण

`v2_data/MLTable` फ़ाइल Azure Machine Learning के डेटा पढ़ने के तरीके को कॉन्फ़िगर करती है:

```yaml
paths:
  - file: ./data.csv
transformations:
  - read_delimited:
        delimiter: ','
        encoding: 'ascii'
```

### Azure ML में उपयोग

```python
from azure.ai.ml import MLClient
from azure.ai.ml.entities import Data
from azure.ai.ml.constants import AssetTypes

# MLTable डेटा एसेट बनाएं
data_asset = Data(
    path="./v2_data",
    type=AssetTypes.MLTABLE,
    description="हस्तलिखित अंक पहचान डेटासेट",
    name="digits_dataset_v2"
)

# डेटासेट पंजीकृत करें
ml_client.data.create_or_update(data_asset)
```

## डेटासेट विशेषताएं

- ✅ **छोटा डेटासेट**: त्वरित प्रोटोटाइप विकास और सीखने के लिए उपयुक्त
- ✅ **संतुलित डेटा**: विभिन्न श्रेणियों के नमूनों का अपेक्षाकृत समान वितरण
- ✅ **मानक प्रारूप**: CSV प्रारूप, लोड और प्रोसेस करने में आसान
- ✅ **कम आयामी फीचर्स**: 64 फीचर्स, उच्च कम्प्यूटेशनल दक्षता
- ✅ **बहु-वर्ग वर्गीकरण**: 10 श्रेणियाँ (अंक 0-9)

## उपयुक्त परिदृश्य

1. **मशीन लर्निंग की शुरुआत**: वर्गीकरण एल्गोरिदम सीखने के लिए आदर्श डेटासेट
2. **एल्गोरिदम तुलना**: विभिन्न वर्गीकरण एल्गोरिदम के प्रदर्शन का परीक्षण और तुलना
3. **फीचर इंजीनियरिंग**: फीचर निष्कर्षण और आयाम कमी तकनीकों का अभ्यास
4. **मॉडल ट्यूनिंग**: हाइपरपैरामीटर अनुकूलन और क्रॉस-वैलिडेशन प्रयोग
5. **डीप लर्निंग**: सरल न्यूरल नेटवर्क का प्रशिक्षण और परीक्षण

## अनुशंसित एल्गोरिदम

- **पारंपरिक मशीन लर्निंग**:
  - सपोर्ट वेक्टर मशीन (SVM)
  - रैंडम फॉरेस्ट (Random Forest)
  - के-निकटतम पड़ोसी (KNN)
  - लॉजिस्टिक रिग्रेशन (Logistic Regression)
  - ग्रेडिएंट बूस्टिंग ट्री (Gradient Boosting)

- **डीप लर्निंग**:
  - मल्टी-लेयर परसेप्ट्रॉन (MLP)
  - कन्वोल्यूशनल न्यूरल नेटवर्क (CNN)
  - ऑटोएनकोडर (Autoencoder)

## प्रदर्शन बेंचमार्क

इस डेटासेट पर विशिष्ट एल्गोरिदम की अपेक्षित सटीकता:

| एल्गोरिदम | अपेक्षित सटीकता |
|-----------|-----------------|
| रैंडम फॉरेस्ट | 95-98% |
| SVM | 94-97% |
| KNN | 92-96% |
| लॉजिस्टिक रिग्रेशन | 90-94% |
| सरल न्यूरल नेटवर्क | 95-98% |

## डेटा स्रोत

यह डेटासेट क्लासिक हस्तलिखित अंक पहचान डेटासेट पर आधारित है, जहाँ प्रत्येक नमूना 8x8 पिक्सेल का ग्रेस्केल चित्र है, जिसका व्यापक रूप से मशीन लर्निंग शिक्षण और अनुसंधान में उपयोग किया गया है।

## आवश्यक पुस्तकालय

```bash
# Python पैकेज इंस्टॉल करें
pip install pandas numpy scikit-learn matplotlib seaborn

# Azure ML के लिए (वैकल्पिक)
pip install azure-ai-ml
```

## त्वरित शुरुआत

```python
# 1. डेटा लोड करें
import pandas as pd
X = pd.read_csv('X.csv')
y = pd.read_csv('y.csv')

# 2. डेटा का आकार जांचें
print(f"फीचर्स का आकार: {X.shape}")
print(f"लेबल का आकार: {y.shape}")

# 3. पहला नमूना देखें
print(f"पहला नमूना:\n{X.iloc[0].values.reshape(8, 8)}")
print(f"पहला लेबल: {y.iloc[0].values[0]}")
```

## डेटा विश्लेषण

```python
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

# लेबल वितरण
y = pd.read_csv('y.csv')
plt.figure(figsize=(10, 6))
y.value_counts().sort_index().plot(kind='bar')
plt.title('अंकों का वितरण')
plt.xlabel('अंक')
plt.ylabel('आवृत्ति')
plt.xticks(rotation=0)
plt.show()

# फीचर सांख्यिकी
X = pd.read_csv('X.csv')
print("फीचर सांख्यिकी:")
print(X.describe())
```

## मॉडल प्रशिक्षण पाइपलाइन

```python
from sklearn.model_selection import cross_val_score
from sklearn.preprocessing import StandardScaler
from sklearn.pipeline import Pipeline
from sklearn.svm import SVC

# पाइपलाइन बनाएं
pipeline = Pipeline([
    ('scaler', StandardScaler()),
    ('classifier', SVC(kernel='rbf', C=10, gamma=0.001))
])

# क्रॉस-वैलिडेशन
scores = cross_val_score(pipeline, X, y.values.ravel(), cv=5)
print(f"क्रॉस-वैलिडेशन स्कोर: {scores}")
print(f"औसत सटीकता: {scores.mean():.4f} (+/- {scores.std() * 2:.4f})")
```

## सामान्य समस्याएं और समाधान

### समस्या 1: डेटा लोड नहीं हो रहा
```python
# समाधान: सही पथ सुनिश्चित करें
import os
print(os.getcwd())  # वर्तमान निर्देशिका जांचें
```

### समस्या 2: आयाम बेमेल
```python
# समाधान: y को ravel() करें
y_train_flat = y_train.values.ravel()
model.fit(X_train, y_train_flat)
```

### समस्या 3: कम सटीकता
```python
# समाधान: डेटा को स्केल करें
from sklearn.preprocessing import StandardScaler
scaler = StandardScaler()
X_scaled = scaler.fit_transform(X)
```

## योगदान दिशानिर्देश

हम योगदान का स्वागत करते हैं! कृपया निम्नलिखित करें:

1. रिपॉजिटरी को फोर्क करें
2. एक नई ब्रांच बनाएं (`git checkout -b feature/amazing-feature`)
3. अपने परिवर्तन कमिट करें (`git commit -m 'Add amazing feature'`)
4. ब्रांच को पुश करें (`git push origin feature/amazing-feature`)
5. एक पुल रिक्वेस्ट खोलें

## लाइसेंस

कृपया अपनी परियोजना की आवश्यकताओं के अनुसार उपयुक्त लाइसेंस जानकारी जोड़ें।

## संपर्क जानकारी

यदि आपके कोई प्रश्न या सुझाव हैं, तो कृपया निम्नलिखित तरीकों से संपर्क करें:
- Issue सबमिट करें
- Pull Request भेजें

## अतिरिक्त संसाधन

- [Scikit-learn दस्तावेज़ीकरण](https://scikit-learn.org/)
- [Pandas दस्तावेज़ीकरण](https://pandas.pydata.org/)
- [Azure ML दस्तावेज़ीकरण](https://docs.microsoft.com/azure/machine-learning/)

## अक्सर पूछे जाने वाले प्रश्न (FAQ)

**प्रश्न: यह डेटासेट किस लिए उपयुक्त है?**  
उत्तर: यह डेटासेट मशीन लर्निंग की शुरुआत, एल्गोरिदम तुलना, और शैक्षिक उद्देश्यों के लिए आदर्श है।

**प्रश्न: क्या मैं इसे वाणिज्यिक परियोजनाओं में उपयोग कर सकता हूं?**  
उत्तर: कृपया लाइसेंस अनुभाग की जांच करें और उपयुक्त अनुमति प्राप्त करें।

**प्रश्न: डेटासेट का आकार क्या है?**  
उत्तर: 1,777 नमूने, प्रत्येक में 64 फीचर्स (8x8 पिक्सेल चित्र)।

**प्रश्न: कौन सा एल्गोरिदम सबसे अच्छा काम करता है?**  
उत्तर: रैंडम फॉरेस्ट और SVM आमतौर पर 95%+ सटीकता प्राप्त करते हैं।

---

**अंतिम अपडेट**: 25 दिसंबर 2025  
**संस्करण**: 1.0  
**भाषा**: हिंदी
