# 手写数字识别数据集

## 项目简介

本项目包含用于机器学习的手写数字识别数据集。数据集基于 8x8 像素的灰度图像,每个图像代表一个手写数字(0-9)。

## 数据集结构

```
/vercel/sandbox/
├── X.csv              # 特征数据(64个特征)
├── y.csv              # 目标标签(数字 0-9)
└── v2_data/           # 版本2数据集
    ├── data.csv       # 完整数据(特征 + 标签)
    └── MLTable        # Azure ML 表格配置文件
```

## 数据说明

### X.csv - 特征数据
- **行数**: 1,777 条样本
- **列数**: 64 个特征(列索引 0-63)
- **数据格式**: 每行代表一个 8x8 像素的图像,展平为 64 个特征值
- **像素值范围**: 0-16(灰度值)
- **数据类型**: 浮点数

### y.csv - 标签数据
- **行数**: 1,777 条标签
- **列数**: 1 列(标签值)
- **标签范围**: 0-9(代表数字 0 到 9)
- **数据类型**: 整数

### v2_data/data.csv - 完整数据集
- **行数**: 1,778 条(包含表头)
- **列数**: 65 列(64 个特征 + 1 个标签列)
- **格式**: CSV 文件,逗号分隔
- **编码**: ASCII

## 使用方法

### Python 示例

```python
import pandas as pd
import numpy as np
from sklearn.model_selection import train_test_split
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import accuracy_score, classification_report

# 加载数据
X = pd.read_csv('X.csv')
y = pd.read_csv('y.csv')

# 或者加载完整数据集
data = pd.read_csv('v2_data/data.csv')
X_full = data.iloc[:, :-1]  # 前64列为特征
y_full = data.iloc[:, -1]   # 最后一列为标签

# 划分训练集和测试集
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)

# 训练模型
model = RandomForestClassifier(n_estimators=100, random_state=42)
model.fit(X_train, y_train.values.ravel())

# 预测和评估
y_pred = model.predict(X_test)
accuracy = accuracy_score(y_test, y_pred)
print(f'准确率: {accuracy:.4f}')
print('\n分类报告:')
print(classification_report(y_test, y_pred))
```

### 可视化示例

```python
import matplotlib.pyplot as plt

# 可视化单个数字
def visualize_digit(index):
    digit = X.iloc[index].values.reshape(8, 8)
    label = y.iloc[index].values[0]
    
    plt.figure(figsize=(4, 4))
    plt.imshow(digit, cmap='gray', interpolation='nearest')
    plt.title(f'标签: {label}')
    plt.axis('off')
    plt.show()

# 显示前9个数字
fig, axes = plt.subplots(3, 3, figsize=(8, 8))
for i, ax in enumerate(axes.flat):
    digit = X.iloc[i].values.reshape(8, 8)
    label = y.iloc[i].values[0]
    ax.imshow(digit, cmap='gray')
    ax.set_title(f'标签: {label}')
    ax.axis('off')
plt.tight_layout()
plt.show()
```

## Azure ML 集成

`v2_data/MLTable` 文件配置了 Azure Machine Learning 的数据读取方式:

```yaml
paths:
  - file: ./data.csv
transformations:
  - read_delimited:
        delimiter: ','
        encoding: 'ascii'
```

### 在 Azure ML 中使用

```python
from azure.ai.ml import MLClient
from azure.ai.ml.entities import Data
from azure.ai.ml.constants import AssetTypes

# 创建 MLTable 数据资产
data_asset = Data(
    path="./v2_data",
    type=AssetTypes.MLTABLE,
    description="手写数字识别数据集",
    name="digits_dataset_v2"
)

# 注册数据集
ml_client.data.create_or_update(data_asset)
```

## 数据集特点

- ✅ **小型数据集**: 适合快速原型开发和学习
- ✅ **平衡数据**: 各类别样本分布相对均衡
- ✅ **标准化格式**: CSV 格式,易于加载和处理
- ✅ **低维特征**: 64 个特征,计算效率高
- ✅ **多类分类**: 10 个类别(数字 0-9)

## 适用场景

1. **机器学习入门**: 学习分类算法的理想数据集
2. **算法比较**: 测试和比较不同分类算法的性能
3. **特征工程**: 实践特征提取和降维技术
4. **模型调优**: 超参数优化和交叉验证实验
5. **深度学习**: 简单神经网络的训练和测试

## 推荐算法

- **传统机器学习**:
  - 支持向量机(SVM)
  - 随机森林(Random Forest)
  - K近邻(KNN)
  - 逻辑回归(Logistic Regression)
  - 梯度提升树(Gradient Boosting)

- **深度学习**:
  - 多层感知机(MLP)
  - 卷积神经网络(CNN)
  - 自编码器(Autoencoder)

## 性能基准

典型算法在此数据集上的预期准确率:

| 算法 | 预期准确率 |
|------|-----------|
| 随机森林 | 95-98% |
| SVM | 94-97% |
| KNN | 92-96% |
| 逻辑回归 | 90-94% |
| 简单神经网络 | 95-98% |

## 数据来源

本数据集基于经典的手写数字识别数据集,每个样本是 8x8 像素的灰度图像,已被广泛用于机器学习教学和研究。

## 许可证

请根据您的项目需求添加适当的许可证信息。

## 贡献

欢迎提交问题报告和改进建议!

## 联系方式

如有任何问题或建议,请通过以下方式联系:
- 提交 Issue
- 发送 Pull Request

---

**最后更新**: 2025年12月25日
