# 宇宙泰坦尼克号幸存者预测

基于 Kaggle [Spaceship Titanic](https://www.kaggle.com/competitions/spaceship-titanic) 竞赛的机器学习预测项目。

## 项目简介

宇宙泰坦尼克号是一艘载有乘客前往附近星系的星际飞船。本项目通过分析乘客信息（年龄、消费金额、船舱等级等），预测每位乘客是否在事故中被传送到另一个维度（即"幸存"）。

## 文件说明

| 文件 | 说明 |
|------|------|
| `train.csv` | 训练集，包含乘客特征及标签（Transported） |
| `test.csv` | 测试集，包含乘客特征 |
| `sample_submission.csv` | 提交样本 |
| `lastspaceship-tanic2.ipynb` | 数据分析与模型训练代码 |

## 技术栈

- Python 3
- NumPy / Pandas — 数据处理
- Scikit-learn — 机器学习模型
- Matplotlib / Seaborn — 数据可视化

## 使用方法

```bash
pip install numpy pandas scikit-learn matplotlib seaborn
jupyter notebook lastspaceship-tanic2.ipynb
```
