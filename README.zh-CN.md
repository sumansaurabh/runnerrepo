# 机器学习数据集项目

## 项目概述

本项目包含用于机器学习任务的数据集文件。数据集由特征矩阵和对应的标签组成，适用于分类或回归任务。

## 数据集结构

### 📊 文件说明

#### X.csv
- **类型**: 特征数据文件
- **大小**: 0.46 MB
- **维度**: 1777 行 × 64 列
- **格式**: CSV (逗号分隔值)
- **内容**: 包含64个特征的数值数据
- **数值范围**: 0.0 到 16.0
- **用途**: 机器学习模型的输入特征

#### y.csv
- **类型**: 标签数据文件
- **大小**: 0.00 MB
- **维度**: 1777 行 × 1 列
- **格式**: CSV (逗号分隔值)
- **内容**: 分类标签 (0, 1, 2, 3, 4...)
- **用途**: 机器学习模型的目标变量

#### v2_data/
- **类型**: 数据目录
- **内容**: 包含额外的数据文件
  - `data.csv`: 数据集文件
  - `MLTable`: 机器学习表格配置文件

## 数据特征

- **样本总数**: 1,777 个样本
- **特征数量**: 64 个特征
- **特征类型**: 数值型 (浮点数)
- **标签类型**: 分类标签 (整数)
- **数据完整性**: 所有样本都有对应的特征和标签

## 使用方法

### 1. 加载数据

使用 Python 和 pandas 库加载数据:

```python
import pandas as pd
import numpy as np

# 加载特征数据
X = pd.read_csv('X.csv', header=None)

# 加载标签数据
y = pd.read_csv('y.csv', header=None)

print(f"特征矩阵形状: {X.shape}")
print(f"标签向量形状: {y.shape}")
```

### 2. 数据探索

```python
# 查看数据统计信息
print(X.describe())

# 查看标签分布
print(y.value_counts())

# 检查缺失值
print(f"特征缺失值: {X.isnull().sum().sum()}")
print(f"标签缺失值: {y.isnull().sum().sum()}")
```

### 3. 数据预处理

```python
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler

# 分割训练集和测试集
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)

# 特征标准化
scaler = StandardScaler()
X_train_scaled = scaler.fit_transform(X_train)
X_test_scaled = scaler.transform(X_test)
```

### 4. 模型训练示例

```python
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import accuracy_score, classification_report

# 创建并训练模型
model = RandomForestClassifier(n_estimators=100, random_state=42)
model.fit(X_train_scaled, y_train.values.ravel())

# 预测
y_pred = model.predict(X_test_scaled)

# 评估
accuracy = accuracy_score(y_test, y_pred)
print(f"准确率: {accuracy:.4f}")
print("\n分类报告:")
print(classification_report(y_test, y_pred))
```

## 依赖项

建议安装以下 Python 库:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn
```

或使用 requirements.txt:

```bash
pip install -r requirements.txt
```

## 项目结构

```
.
├── X.csv                 # 特征数据
├── y.csv                 # 标签数据
├── v2_data/             # 额外数据目录
│   ├── data.csv         # 数据集文件
│   └── MLTable          # ML表格配置
├── README.md            # 英文说明文档
├── README.zh-CN.md      # 中文说明文档
└── README.hi.md         # 印地语说明文档
```

## 数据集应用场景

此数据集可用于:

- ✅ 监督学习分类任务
- ✅ 特征工程和特征选择
- ✅ 模型性能比较
- ✅ 机器学习算法教学
- ✅ 数据预处理技术演示
- ✅ 交叉验证和模型调优

## 注意事项

1. **数据隐私**: 使用数据前请确保遵守相关数据隐私法规
2. **数据版本**: 注意 v2_data 目录可能包含数据集的不同版本
3. **特征含义**: 特征列以数字命名 (0-63)，具体含义需参考数据源文档
4. **数据规模**: 1777个样本适合快速原型开发和算法测试

## 常见问题

### Q: 特征列的含义是什么?
A: 特征列以数字 0-63 命名。具体含义取决于原始数据源。建议进行探索性数据分析以了解特征分布和相关性。

### Q: 这是什么类型的机器学习任务?
A: 基于标签数据 (y.csv) 包含离散整数值，这是一个多分类任务。

### Q: 数据是否需要预处理?
A: 建议进行以下预处理:
- 特征标准化或归一化
- 检查并处理异常值
- 特征选择或降维 (如需要)

### Q: 如何处理 v2_data 目录?
A: v2_data 目录可能包含数据集的更新版本或额外信息。建议检查该目录内容并与主数据文件比较。

## 贡献

欢迎提交问题报告和改进建议！

## 许可证

请参考项目许可证文件了解使用条款。

## 联系方式

如有问题或建议，请通过项目仓库提交 Issue。

---

**最后更新**: 2025年12月25日
