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

## 1. 数据库的设计 ##

**library表设计**

	CREATE TABLE library (
		libId text PRIMARY KEY NOT NULL UNIQUE,
		name text NOT NULL,
		libDesc text NOT NULL,
		createTime text,
		maxReviewsPerDay integer DEFAULT 50,
		newCardsPerDay integer DEFAULT 50,
		easyInterval integer DEFAULT 3,
		maxInterval integer DEFAULT 3650,
		maxAnswerTime integer DEFAULT 30,
		isShowAnswerTime boolean DEFAULT True,
		isShowInterval boolean DEFAULT True,
		isShowRest boolean DEFAULT True,
		isShowDuration boolean DEFAULT True,
		fontSize integer DEFAULT 14
	)

**record表设计**

	CREATE TABLE record (
		recordId text PRIMARY KEY NOT NULL UNIQUE,
		ques text,
		ans text,
		addTime text,
		reviewTime text,
		alertTime text,
		interval integer DEFAULT -1,
		EF integer DEFAULT 2.5,
		isPaused boolean DEFAULT FALSE
	)

## 2. 界面设计 ##

![](http://pymemo.55442a75b49ed.d01.nanoyun.com/memo.png)

**新建词库**

![](http://pymemo.55442a75b49ed.d01.nanoyun.com/newlib.png)

**新建记录**

![](http://pymemo.55442a75b49ed.d01.nanoyun.com/newrecord.png)

**导入导出**

![导入](http://pymemo.55442a75b49ed.d01.nanoyun.com/import.png)

![导出](http://pymemo.55442a75b49ed.d01.nanoyun.com/export.png)

**设置**

![](http://pymemo.55442a75b49ed.d01.nanoyun.com/setting.png)

**学习**

![](http://pymemo.55442a75b49ed.d01.nanoyun.com/studyques.png)

![](http://pymemo.55442a75b49ed.d01.nanoyun.com/studyans.png)

**关于**

![](http://pymemo.55442a75b49ed.d01.nanoyun.com/about.png)

**帮助**

![](http://pymemo.55442a75b49ed.d01.nanoyun.com/guide.png)


## 3. 功能设计 ##

**管理逻辑**

- 增加词库：
	- 填写词库名称和描述（可为空）
	- 检测词库名称是否唯一
	- 插入library表
	- `insert`
	- 刷新左侧ListCtrl
- 删除词库：
	- 选中词库进行删除
	- 对话框确认
	- 将词库中的记录移至孤儿院（词库ID为000），然后删除该词库
	- 孤儿院（属于默认词库）不能被删除
	- `delete`
	- 刷新左侧ListCtrl
	- 刷新右侧ListCtrl
- 修改词库：
	- 改名
	- 改描述
	- 修改时候，会将原信息予以显示。修改则修改，不修改则“不修改”
	- `update`
	- 刷新左侧ListCtrl
- 查询词库：
	- 根据词库ID获取词库的基本信息
	- 显示词库中记录的学习情况（新？学习？复习？）
	- `select`

- 设置词库：
	- 修改设置
	- `update`

---

- 增加记录：
	- 选择词库，填写记录的question和answer
	- 两个词库中存在相同的记录时不会提示
	- 插入新纪录时不会检测记录重复，而是在 `OptimizeDB`
	- `insert`
	- 刷新右侧ListCtrl

- 删除/挂起记录：
	- 选择记录，删除？挂起？
	- 删除是彻底地消失了，挂起是暂时不学习这个词（原因可能是这个词太容易，或太难）
	- `delete` / `update`
	- 刷新右侧ListCtrl

- 修改记录：
	- 修改所属词库
	- 修改question
	- 修改answer
	- `update`
	- 刷新右侧ListCtrl

- 查询记录：
	- 根据记录ID获取记录详细信息
	- `select`

**学习逻辑**

Alogrithm SM-2

	I(1) = 1
	I(2) = 6
	for n>2 : I(n) = I(n-1) × EF

	EF = 2.5
	EF' = EF - 0.8 + 0.25 × q - 0.02 × q^2

	if EF < 1.3 : EF = 1.3

	EXPLAIN: 
	q is the quality of repetition response in 0 ~ 5 grade scale.

	5: perfect Respose.
	.
	.
	.
	.
	0: complete blackout.


	REDUCED FORM：

	Easy(5)
	Good(4)
	Hard(3)
	Again(2/1/0)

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