# 数字识别数据集

## 项目概述

本项目包含用于手写数字识别的机器学习数据集。数据集基于 8x8 像素的灰度图像,每个图像代表一个手写数字(0-9)。

## 数据集结构

### 文件说明

- **X.csv**: 特征数据文件
  - 包含 1,777 个样本
  - 每个样本有 64 个特征(对应 8x8 像素网格)
  - 像素值范围: 0-16(灰度值)
  
- **y.csv**: 标签数据文件
  - 包含 1,777 个标签
  - 标签值范围: 0-9(对应数字类别)

- **v2_data/**: 版本化数据目录
  - `data.csv`: 完整数据集(特征 + 标签)
  - `MLTable`: Azure ML 表格配置文件

## 数据格式

### 特征矩阵 (X.csv)

```
列索引: 0, 1, 2, ..., 63
每行代表一个 8x8 图像的展平向量
像素排列: 从左到右,从上到下
```

### 标签向量 (y.csv)

```
每行对应 X.csv 中的一个样本
值: 0-9 的整数,表示图像中的数字
```

## 使用方法

### Python 示例

```python
import pandas as pd
import numpy as np

# 加载数据
X = pd.read_csv('X.csv')
y = pd.read_csv('y.csv')

# 查看数据形状
print(f"特征矩阵形状: {X.shape}")
print(f"标签向量形状: {y.shape}")

# 可视化单个样本
import matplotlib.pyplot as plt

def show_digit(index):
    # 将 64 维向量重塑为 8x8 图像
    image = X.iloc[index].values.reshape(8, 8)
    label = y.iloc[index].values[0]
    
    plt.imshow(image, cmap='gray')
    plt.title(f'标签: {label}')
    plt.axis('off')
    plt.show()

# 显示第一个样本
show_digit(0)
```

### 使用 scikit-learn 训练模型

```python
from sklearn.model_selection import train_test_split
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import accuracy_score, classification_report

# 准备数据
X_train, X_test, y_train, y_test = train_test_split(
    X, y.values.ravel(), test_size=0.2, random_state=42
)

# 训练模型
model = RandomForestClassifier(n_estimators=100, random_state=42)
model.fit(X_train, y_train)

# 预测和评估
y_pred = model.predict(X_test)
accuracy = accuracy_score(y_test, y_pred)

print(f"模型准确率: {accuracy:.4f}")
print("\n分类报告:")
print(classification_report(y_test, y_pred))
```

## 数据集特点

- **样本数量**: 1,777 个手写数字图像
- **特征维度**: 64 (8×8 像素)
- **类别数量**: 10 (数字 0-9)
- **数据类型**: 灰度图像数据
- **像素值范围**: 0-16

## 应用场景

1. **机器学习入门**: 适合初学者练习分类算法
2. **模型比较**: 测试不同分类器的性能
3. **特征工程**: 实验图像特征提取方法
4. **深度学习**: 作为简单的神经网络训练数据
5. **模式识别**: 研究手写数字识别技术

## 推荐算法

- 支持向量机 (SVM)
- 随机森林 (Random Forest)
- K近邻 (K-Nearest Neighbors)
- 逻辑回归 (Logistic Regression)
- 神经网络 (Neural Networks)
- 卷积神经网络 (CNN)

## 数据预处理建议

1. **归一化**: 将像素值缩放到 [0, 1] 范围
   ```python
   X_normalized = X / 16.0
   ```

2. **标准化**: 使用 Z-score 标准化
   ```python
   from sklearn.preprocessing import StandardScaler
   scaler = StandardScaler()
   X_scaled = scaler.fit_transform(X)
   ```

3. **数据增强**: 对于深度学习,可以考虑旋转、平移等增强技术

## 性能基准

典型分类器在此数据集上的预期准确率:

- 随机森林: ~95-97%
- SVM (RBF核): ~96-98%
- 神经网络: ~97-99%
- K近邻: ~95-97%

## 依赖库

```bash
pip install pandas numpy matplotlib scikit-learn
```

对于深度学习:
```bash
pip install tensorflow
# 或
pip install torch torchvision
```

## 许可证

请根据您的项目需求添加适当的许可证信息。

## 贡献

欢迎提交问题报告和改进建议!

## 联系方式

如有问题或建议,请通过以下方式联系:
- 提交 Issue
- 发送 Pull Request

---

**注意**: 本数据集基于经典的手写数字识别数据集,适用于教育和研究目的。
