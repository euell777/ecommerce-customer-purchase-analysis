# 电商客户购买行为分析

## 项目背景

基于某电商平台50万条客户购买行为数据，分析影响客户购买决策的关键因素，为运营团队提供数据驱动的决策建议。

## 数据概况

- **数据来源**：Kaggle - Customer Purchase Behavior Dataset (E-Commerce)
- **原始数据量**：500,000条记录，17个字段
- **清洗后数据量**：472,565条记录（删除4个字段中的负数异常值27,435条，占比5.5%）

## 字段说明

| 字段 | 含义 | 类型 |
|------|------|------|
| Age | 客户年龄（15-81岁） | 整数 |
| AnnualIncome | 年收入（美元） | 浮点数 |
| NumberOfPurchases | 历史购买次数 | 整数 |
| TimeSpentOnWebsite | 每次访问平均停留时间（分钟） | 浮点数 |
| CustomerTenureYears | 客户注册时长（年） | 浮点数 |
| LastPurchaseDaysAgo | 距上次购买天数 | 整数 |
| Gender | 性别 | 分类 |
| ProductCategory | 商品类别 | 分类 |
| PreferredDevice | 常用设备 | 分类 |
| Region | 所在地区 | 分类 |
| ReferralSource | 获客渠道 | 分类 |
| CustomerSegment | 客户分层（Regular/Premium/VIP） | 分类 |
| LoyaltyProgram | 是否加入忠诚度计划（0/1） | 二元 |
| DiscountsAvailed | 使用优惠券次数 | 整数 |
| SessionCount | 访问会话次数 | 整数 |
| CustomerSatisfaction | 满意度评分（1-5） | 整数 |
| PurchaseStatus | 是否购买（0/1）— 目标变量 | 二元 |

## 分析工具

- **Python**：pandas、matplotlib（数据处理、可视化）
- **SQL**：SQLite（数据查询、分组统计）
- **环境**：Jupyter Notebook

## 分析流程

### 1. 数据清洗
- 检查缺失值：无缺失
- 发现4个字段存在负数异常值（NumberOfPurchases、TimeSpentOnWebsite、CustomerTenureYears、LastPurchaseDaysAgo）
- 删除含负数的行共27,435条（占总数据5.5%），清洗后剩余472,565条

### 2. 整体购买率
- 购买率约 **41%**（194,071人购买 / 472,565人总计）

### 3. 单变量分析 — 各因素对购买率的影响

#### 强影响因素

| 因素 | 发现 | 影响幅度 |
|------|------|----------|
| LastPurchaseDaysAgo | 距上次购买越近，购买率越高 | 96.4%（7天内）→ 4.5%（30天+），**影响最大** |
| CustomerSatisfaction | 满意度越高，购买率越高 | 26.4%（1分）→ 51.4%（5分） |
| AnnualIncome | 收入越高，购买率越高 | 33.4%（0-2万）→ 49.5%（20万+） |
| Age | 年龄越小，购买率越高 | 45.5%（15-25岁）→ 36.1%（65+） |
| TimeSpentOnWebsite | 停留时间越长，购买率越高 | 36.8%（15分钟以下）→ 46.7%（60分钟以上） |
| NumberOfPurchases | 历史购买次数越多，购买率越高 | 36.5%（1-5次）→ 46.3%（21+次） |
| LoyaltyProgram | 加入忠诚度计划的购买率更高 | 45.3%（会员）vs 36.8%（非会员） |

#### 无明显影响因素

Gender、Region、ReferralSource、PreferredDevice、ProductCategory、SessionCount — 各组购买率差异均在1-2%以内。

### 4. 交叉分析

- 年龄 × 收入交叉分析：两个因素各自独立起作用，年轻+高收入群体购买率最高
- VIP客户购买率（37%）反而低于Regular客户（43.5%），但VIP在年龄、收入、历史购买次数上与其他群体无明显差异，**建议与业务方确认VIP划分标准**

### 5. SQL验证

使用SQLite对核心分析进行SQL验证（GROUP BY、CASE WHEN分箱），结果与Python一致。

## 业务建议

1. **重点关注近期活跃客户**：距上次购买7天内的客户购买率高达96%，建议对沉默超过14天的客户触发召回策略
2. **提升客户满意度**：满意度从1分到5分，购买率翻倍，满意度是可运营的杠杆
3. **针对年轻高收入用户加大投放**：该群体转化率最高
4. **推广忠诚度计划**：会员购买率高出8.5个百分点
5. **优化网站体验延长停留时间**：停留时间与购买率正相关
6. **重新审视VIP分层逻辑**：当前VIP标签与购买行为不一致，需与业务方确认

## 局限性

- 数据无时间维度，无法做趋势分析和复购分析
- 无订单金额字段，无法计算客户价值（LTV）
- CustomerSegment（VIP/Premium/Regular）划分标准不明，限制了客户分层分析的深度
- 数据为模拟数据，部分字段分布过于均匀（如性别、地区对购买率几乎无影响），可能与真实业务场景有差异

## 文件结构

```
├── README.md                          # 项目说明
├── ecommerce_purchase_analysis.ipynb  # 分析代码（Python + SQL）
└── customerData_500k.csv              # 原始数据集
```
