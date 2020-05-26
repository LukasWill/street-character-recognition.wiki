暂时电脑坏了，无法跑模型，但是自己针对模型重温了一下如何用pytorch搭建模型，包括train model 和 val model，下期补上具体细节。关键是搭建一个输出5分类的分类器, as follows:
```
self.fc1 = nn.Linear(512, 11)
self.fc2 = nn.Linear(512, 11)
self.fc3 = nn.Linear(512, 11)
self.fc4 = nn.Linear(512, 11)
self.fc5 = nn.Linear(512, 11)
```