### # glob 用于查找目标文件
`glob.glob(r'../*.py')` 查找该目录下的所有.py。 因此， 可以用于收集所有训练 images， 但是有可能images are not sorted 因此需要用 sort()函数
### 假定每个图片含有 a fixed number of characters, denoted by m

根据给定的数据集, m 可以设定为5. 每个图片的维度为[H, W, C], 经过卷积层后从 3 channels 变成 512 channels, 
最后连接全连接层, 映射到 11 维。由于每个图片需要实现 5 个字符的识别，因此搭建 5 个全连接层。
```
self.fc1 = nn.Linear(512, 11)
self.fc2 = nn.Linear(512, 11)
self.fc3 = nn.Linear(512, 11)
self.fc4 = nn.Linear(512, 11)
self.fc5 = nn.Linear(512, 11)
```
ps： 注意此时，loss 应该是 5 个 fully-connected layers 的 loss 总和。
ps： 有个困惑，对于不规整的字符，字符间隔过大怎么办， 会影响测试精度吧？
### 给定文字区域，在识别的时候可以视字符为一个句子， 考虑用LSTM，具体如下



ps：中途出现了cv2导入失败，显示的是numpy出了问题，暂时没有解决