# 机器学习的建模流程(generally)
## 第一步建立数据集
Pytorch提供了一个类来实现数据的封装：Dataset和Dataloader
本次数据集来自SVHN，包含不定长的字符图片。
## 第二步搭建模型
the model needs to detect images which contains one or more characters.  
## 思路一
### 假定每个图片含有 a fixed number of characters, denoted by m 
因此一个图片涉及 m 个字符的分类，总共11个类，包括**空字符**类
### 