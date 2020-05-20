# 机器学习的建模流程(generally)
## 第一步建立数据集
Pytorch提供了一个类来实现数据的封装：Dataset和Dataloader
本次数据集来自SVHN，包含不定长的字符图片(横向字符)。
 
## 解题思路
### 1. 假定每个图片含有 a fixed number of characters, denoted by m 
因此每个图片涉及 m 个字符的分类，总共11个类，包括**空字符**类
### 2. 文字识别
a. 文字区域检测，进行Text Proposal, 可以参考 CTPN (Connectionist Text Proposal Network), 待学习

b. 对定位好的区域进行character recognition, 涉及CRNN, 需要注意字符之间的blank的问题, 可以参考CTC, 待学习

### 3. 用经典的YOLO or SSD 进行目标检测
由于字符在图片中的位置已经给定，可以搭建YOLO模型对字符区域进行分类识别, 待了解

## 第二步搭建模型
