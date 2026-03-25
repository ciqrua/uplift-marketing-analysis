# 基于 Uplift Modeling 的邮件营销增量效果分析

## 项目简介

本项目基于 Kevin Hillstrom MineThatData E-Mail Analytics 数据集，分析邮件营销对用户转化的**增量影响**。与传统响应率预测不同，本项目关注的是：**哪些用户会因为收到营销邮件而额外产生转化**，也就是 uplift modeling / treatment effect estimation 的核心问题。

项目首先对邮件实验数据进行探索性分析，定义 treatment / control 与 outcome，再构建可用于建模的特征表，并使用 **T-Learner + Logistic Regression** 作为 baseline，对用户层级的 uplift score 进行估计。最后通过 top-decile targeting 和分桶可视化验证模型排序是否具备业务价值。

## 项目目标

- 评估营销邮件是否带来正向增量转化
- 从“平均投放有效”进一步推进到“哪些用户更值得投放”
- 构建一个可解释、可复现的 uplift baseline，为后续更复杂的因果推断 / uplift 方法提供参考

## 数据集说明

- 数据集：Kevin Hillstrom MineThatData E-Mail Analytics
- 样本规模：64,000 条用户记录
- 实验分组：
  - Mens E-Mail
  - Womens E-Mail
  - No E-Mail

### 主要字段

- `segment`：原始实验组别
- `visit`：是否访问
- `conversion`：是否转化
- `spend`：消费金额
- `recency` / `history` / `history_segment` / `mens` / `womens` / `zip_code` / `newbie` / `channel`：用户历史行为与属性特征

## 方法流程

### 1. 问题定义

- Treatment：用户是否收到任意邮件
- Outcome：用户是否发生转化（`conversion`）
- Features：用户历史消费、偏好、渠道、地区、新老客等特征

### 2. 探索性分析

先比较原始三组在转化率和平均消费上的差异，再将两类邮件组并为二分类 treatment：

- `treatment = 1`：收到邮件
- `treatment = 0`：未收到邮件

### 3. 数据预处理

- 选择建模字段
- 对类别变量做 one-hot encoding
- 划分训练集 / 测试集
- 对齐 train / test 列空间

### 4. Baseline 模型：T-Learner

分别训练两个逻辑回归模型：

- 一个拟合 treatment 组用户的转化概率
- 一个拟合 control 组用户的转化概率

对每个用户分别预测：

- 收到邮件时的转化概率
- 未收到邮件时的转化概率

两者之差定义为该用户的 `uplift_score`。

### 5. 结果评估

- 计算整体测试集 uplift
- 比较 top-decile 高 uplift 用户与总体用户的 observed uplift
- 按 uplift score 分桶，验证模型排序是否与真实增量效果一致

## 关键结果

### 平均增量效果

- Overall uplift：**0.0050**
- 即 treatment 组转化率相比 control 组提升约 **0.50 个百分点**

### Top-decile 定向投放效果

- Top-decile uplift：**0.0118**
- Lift multiple：**2.34x**

这说明：模型筛出的前 10% 高 uplift 用户，其真实 observed uplift 约为总体平均水平的 **2.34 倍**，说明模型能够识别更值得触达的人群。

## 可视化结论

- 大多数用户的预测 uplift 为小幅正值
- 少部分用户 uplift 显著更高
- 分位数结果显示，高分桶用户整体 observed uplift 高于低分桶用户

这说明 baseline 模型不仅估计了平均处理效应，还具备了初步的**用户优先级排序能力**。

## 项目价值

从业务角度看，本项目说明：

- 邮件营销整体有效，但效果存在显著用户异质性
- 不是所有用户都值得投放
- 如果按 uplift 进行定向筛选，可以将营销资源更多集中在真正能带来增量转化的人群上

## 技术栈

- Python
- pandas
- scikit-learn
- matplotlib
- Jupyter / Kaggle Notebook

## 可改进方向

- 尝试 S-Learner / X-Learner / Uplift Tree 等方法
- 使用 Qini / AUUC 等 uplift 专用指标做更系统评估
- 增加特征工程与模型调参
- 进一步区分 Mens / Womens E-Mail 的多处理组效果

## 文件说明

- `kevin_hillstrom_professionalized.ipynb`：项目 notebook 主体
- `README_hillstrom_uplift.md`：英文版 README
- `README_hillstrom_uplift_CN.md`：中文版 README
