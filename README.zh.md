# 机器学习数据集

## 项目概述

本项目包含用于机器学习模型训练的数据集。数据集似乎是用于手写数字识别任务的图像数据。

## 文件结构

```
/vercel/sandbox/
├── X.csv           # 特征数据（64个特征，代表8x8像素图像）
├── y.csv           # 目标标签（分类标签）
└── v2_data/        # Azure ML表格格式数据
    ├── data.csv    # 数据文件
    └── MLTable     # Azure ML表格配置
```

## 数据说明

### X.csv
- **格式**: CSV文件
- **维度**: 1777行 × 64列
- **内容**: 每行代表一个8x8像素的图像，展平为64个特征值
- **数值范围**: 0-16（灰度值）
- **用途**: 模型训练的输入特征

### y.csv
- **格式**: CSV文件
- **维度**: 1777行 × 1列
- **内容**: 对应X.csv中每个样本的分类标签
- **标签**: 数字类别（0-9）
- **用途**: 模型训练的目标变量

### v2_data/
包含Azure机器学习格式的数据表：
- **MLTable**: 定义数据读取方式的配置文件
- **data.csv**: 原始数据文件
- **编码**: ASCII
- **分隔符**: 逗号

## 使用方法

### 加载数据（Python）

```python
import pandas as pd
import numpy as np

# 加载特征数据
X = pd.read_csv('X.csv')

# 加载标签数据
y = pd.read_csv('y.csv')

print(f"特征矩阵形状: {X.shape}")
print(f"标签向量形状: {y.shape}")
```

### 可视化示例

```python
import matplotlib.pyplot as plt

# 将第一个样本重塑为8x8图像
first_image = X.iloc[0].values.reshape(8, 8)

plt.imshow(first_image, cmap='gray')
plt.title(f'标签: {y.iloc[0, 0]}')
plt.colorbar()
plt.show()
```

### Azure ML集成

```python
import mltable

# 从v2_data目录加载MLTable
tbl = mltable.load('./v2_data/')
df = tbl.to_pandas_dataframe()
```

## 数据集特点

- **样本数量**: 1,777个样本
- **特征数量**: 64个特征（8×8像素）
- **任务类型**: 多分类问题
- **应用场景**: 手写数字识别、图像分类
- **数据格式**: 标准CSV格式，易于处理

## 建议的机器学习模型

1. **支持向量机（SVM）**: 适合小规模图像分类
2. **随机森林**: 处理非线性关系
3. **神经网络**: 深度学习方法
4. **K近邻（KNN）**: 简单基线模型
5. **逻辑回归**: 快速原型验证

## 数据预处理建议

- 特征标准化/归一化
- 训练集/测试集划分（建议80/20或70/30）
- 交叉验证以评估模型性能
- 处理可能的类别不平衡问题

## 许可证

请根据您的项目需求添加适当的许可证信息。

## 贡献

欢迎提交问题报告和改进建议。

---

*最后更新: 2025年12月25日*
