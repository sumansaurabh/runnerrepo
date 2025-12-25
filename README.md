# 手写数字识别数据集

## 项目简介

本项目包含手写数字识别的训练数据集。数据集使用像素值表示8x8的数字图像，适用于机器学习和深度学习的分类任务。

## 数据集说明

### 文件结构

```
.
├── X.csv           # 训练特征数据
├── y.csv           # 标签数据
└── v2_data/
    └── data.csv    # 第二版数据集
```

### 数据格式

#### X.csv
- **维度**: 1797行 × 64列
- **内容**: 每行代表一个8x8像素的数字图像
- **特征编号**: 0-63（共64个特征）
- **像素值范围**: 0-16（灰度值）
- **用途**: 输入特征矩阵，用于训练模型

#### y.csv
- **维度**: 1778行 × 1列
- **内容**: 对应X.csv中每个样本的真实标签
- **标签范围**: 0-9（十个数字类别）
- **用途**: 训练和验证的目标变量

#### v2_data/data.csv
- **维度**: 50行 × 65列
- **内容**: 包含特征和标签的完整数据
- **列0-63**: 像素特征（与X.csv相同格式）
- **列64**: 标签值（0-9）
- **用途**: 测试或额外的训练数据

## 数据特点

### 图像格式
- 每个样本是8x8 = 64个像素点
- 像素值已标准化到0-16范围
- 数据呈现黑白灰度图像

### 类别分布
数据集包含10个类别（0-9的阿拉伯数字）：
- 0: 数字零
- 1: 数字一
- 2: 数字二
- 3: 数字三
- 4: 数字四
- 5: 数字五
- 6: 数字六
- 7: 数字七
- 8: 数字八
- 9: 数字九

## 使用方法

### 数据加载示例

```python
import pandas as pd
import numpy as np

# 加载训练数据
X = pd.read_csv('X.csv')
y = pd.read_csv('y.csv')

# 加载v2数据
data_v2 = pd.read_csv('v2_data/data.csv')
X_v2 = data_v2.iloc[:, :-1]  # 前64列是特征
y_v2 = data_v2.iloc[:, -1]   # 最后一列是标签

print(f"训练集形状: X={X.shape}, y={y.shape}")
print(f"V2数据集形状: {data_v2.shape}")
```

### 数据可视化示例

```python
import matplotlib.pyplot as plt

# 将一维特征重塑为8x8图像
def plot_digit(data, index):
    image = data.iloc[index].values.reshape(8, 8)
    plt.imshow(image, cmap='gray')
    plt.title(f'数字图像 (索引: {index})')
    plt.colorbar()
    plt.show()

# 显示第一个样本
plot_digit(X, 0)
```

### 简单分类模型示例

```python
from sklearn.model_selection import train_test_split
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import accuracy_score, classification_report

# 分割训练集和测试集
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)

# 训练随机森林分类器
clf = RandomForestClassifier(n_estimators=100, random_state=42)
clf.fit(X_train, y_train.values.ravel())

# 预测和评估
y_pred = clf.predict(X_test)
accuracy = accuracy_score(y_test, y_pred)

print(f"模型准确率: {accuracy:.4f}")
print("\n分类报告:")
print(classification_report(y_test, y_pred))
```

## 推荐的机器学习算法

本数据集适合以下算法：

1. **逻辑回归** (Logistic Regression)
2. **支持向量机** (SVM)
3. **K近邻** (K-Nearest Neighbors)
4. **随机森林** (Random Forest)
5. **梯度提升树** (Gradient Boosting)
6. **神经网络** (Neural Networks)
7. **卷积神经网络** (CNN) - 重塑为8x8图像后

## 项目应用场景

- 机器学习入门教学
- 图像分类算法练习
- 特征工程实验
- 模型性能对比研究
- OCR（光学字符识别）原型开发

## 数据来源

该数据集类似于经典的手写数字数据集（如sklearn的digits数据集），适用于教育和研究目的。

## 注意事项

1. X.csv和y.csv的行数略有差异（1797 vs 1778），使用时需要注意数据对齐
2. 像素值范围是0-16，而非常见的0-255或0-1
3. 图像分辨率较低（8x8），适合快速原型开发
4. v2_data目录包含少量数据（50个样本），可用于快速测试

## 许可证

请根据您的具体情况添加适当的许可证信息。

## 贡献

欢迎提交问题报告和改进建议！

---

**最后更新**: 2025年12月
