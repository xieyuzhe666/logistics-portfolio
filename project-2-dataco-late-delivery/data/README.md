# 数据说明

## 1. 数据来源

- 数据集：DataCo SMART SUPPLY CHAIN FOR BIG DATA ANALYSIS
- 平台：Kaggle
- 链接：https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis
- 原始文件：
  - `data/raw/DataCoSupplyChainDataset.csv`（主数据，180,519 行 × 53 列，ISO-8859-1 编码）
  - `data/raw/DescriptionDataCoSupplyChain.csv`（字段说明）
- 数据覆盖：2015-01 至 2018-01，65,752 个订单、20,652 位客户

原始 CSV（约 95 MB）和处理后的 `orders.csv`（约 12 MB）未提交到仓库，`.gitignore` 已排除 `data/**/*.csv`。按下面的步骤下载原始文件并运行 notebook 即可复现。

## 2. 下载与放置

1. 打开上面的 Kaggle 页面，登录后点击 Download 下载压缩包；
2. 解压得到 `DataCoSupplyChainDataset.csv` 和 `DescriptionDataCoSupplyChain.csv`；
3. 放到本目录的 `raw/` 下：

```
data/
├── raw/
│   ├── DataCoSupplyChainDataset.csv
│   └── DescriptionDataCoSupplyChain.csv
└── processed/          # 运行 notebook 后自动生成 orders.csv
```

读取时注意编码：

```python
df = pd.read_csv("data/raw/DataCoSupplyChainDataset.csv", encoding="ISO-8859-1")
```

## 3. 目标变量

- `Late_delivery_risk`：1 = 延迟交付，0 = 未延迟
- 原始数据延迟 98,977 行（54.83%），未延迟 81,542 行（45.17%）
- 同一订单内目标完全一致（`groupby('Order Id')['Late_delivery_risk'].nunique().max() == 1`）

## 4. 清洗口径

1. 排除 `Order Status` 为 `CANCELED`、`SUSPECTED_FRAUD` 的订单（7,754 行；它们永远不会判为延迟）；
2. 删除 21 列：隐私字段（Customer Email/Password/Fname/Lname/Street 等）、泄漏字段（`Delivery Status`、`Days for shipping (real)`、`shipping date (DateOrders)`、`Order Status`）、高缺失/无意义字段（Product Description、Order Zipcode、各类 ID、经纬度等）；
3. 按 `Order Id` 聚合成订单级数据：目标取 max；订单属性取 first；销售额/数量/折扣/利润求和；商品行数取 nunique；品类/部门取众数；平均单价取 mean；计划运输天数取 max；
4. 结果：`data/processed/orders.csv`，62,897 个订单 × 21 列，延迟率 57.31%。

## 5. 特征与划分

- 15 个特征：运输方式、市场、区域、客户细分、支付方式、商品行数、商品总数、销售额、折扣额、计划运输天数、平均单价、商品品类、部门、下单月份、折扣率；
- 7:3 分层划分：训练集 44,027 行、测试集 18,870 行；One-Hot 后 144 列。

## 6. 数据质量提示

- 原始 `Delivery Status` 与目标完全对应，属于数据泄漏，建模时必须删除；
- 原始数据是商品行级，直接建模会重复计算同一订单并导致训练/测试泄漏，必须先聚合到订单级。
