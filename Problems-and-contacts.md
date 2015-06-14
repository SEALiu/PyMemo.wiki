- EVT_LIST_ITEM_RIGHT_CLICK事件会触发EVT_LIST_ITEM_SELECT，如何去避免这种冲突！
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