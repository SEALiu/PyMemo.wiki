Welcome to the PyMemo wiki!

###主要的功能分为两大块——管理和学习

####管理
---

- 用户自己添加词库（或导入词库）
- 用户自己向词库中添加记录（单词）
- 对词库/记录进行管理（其中包括）
    - 修改词库/记录的部分可以允许被修改的一些内容
    - 查看词库/记录的详细信息
    - 删除词库/记录，（记录可以被挂起：暂停学习）
    - 对指定的词库进行学习偏好的设置
    - 对数据库的优化操作
    - 导出词库，以便于和朋友/同学共享，提高学习的效率

#### 学习
---

- 主动召回测试
    - 主动召回测试比较被动的学习更有效地建立强有力的记忆
    - 召回模式通过持续的增加再次记忆的机会来增强记忆
    - 当用户无法回答一个问题的时候，学习的内容将被主动召回以便再次复习或者重新学习它。
- 间隔重复（采用SM-2算法）

### 目录

---

- 数据库的设计
    - library
    - record

- 界面设计
    - 新建词库
    - 新建记录
    - 导入/导出
    - 设置
    - 开始学习
    - 关于
    - 帮助

- 功能设计
    - 管理逻辑
    - 学习逻辑

- 目前的一些问题

---







## 目前的一些问题！ ##

- 删除一个词库后，左侧ListCtrl正常刷新显示。但是之后会提示错误，如下：
	- ![](http://pymemo.55442a75b49ed.d01.nanoyun.com/error.png)
	- 对应的代码为：
	- memo.py(`ListCtrlLeft.on_lib_delete`)
	- Dialog.py(`Dialog.DeleteLib`)

- 无论是增加还是删除，还是修改凡是刷新左侧ListCtrl之后，下方会出现水平滚动条。
	- ![](http://pymemo.55442a75b49ed.d01.nanoyun.com/before.png)
	- 删除CET-6之后就变成：
	- ![](http://pymemo.55442a75b49ed.d01.nanoyun.com/after.png)
	- 对应的代码**可能**是：
	- memo.py(`ListCtrlLeft.load_data_left`, `ListCtrlLeft.on_size`)
- 有知道怎么解决的高手求告知！感谢！
- 下面就是联系方式

---

## ♥ 联系方式 ♥ ##
- 邮箱：iliuyang@foxmail.com
- 豆瓣：[请在此帖下留言](http://www.douban.com/group/topic/72255077/)