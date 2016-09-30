##XCUITest功能简介

![自动生成代码](http://img1.tuicool.com/yMJJFvQ.gif)

上面这个动图展示了在Xcode下，测试人员只需要对屏幕对象进行点击和输入即可自动生成代码的功能，将光标放置在测试用例对应的测试方法中，点击下方的小红球即可开始自动录制屏幕操作并自动生成代码。这个就是苹果自Xcode7开始引进的XCTest/XCUITest框架。
直观的解释上述生成的代码可以看到：XCUIApplication是整个受测应用的句柄，首先将该值赋给一个叫做app的引用，随后即可在app当前屏幕拥有的textFields数组中根据名字查询到相应的输入框对象，然后看到tap即点击动作，typetext就是输入文字... 
有了上述脚本以后，再次执行就会按照上述指令自动执行，如果界面和录制的时候保持一致，则测试就会顺利进行。如果还涉及后台逻辑，则测试成败就会跟具体数据相关。

下面我们来详细介绍一下该框架的使用。

##创建步骤

###第一步：添加UI Tests
如果是新项目，则创建工程的时候可以直接勾选选项，如下图 

![创建项目](http://cc.cocimg.com/api/uploads/20150701/1435721007417584.png)

如果是已有的项目，可以通过添加target的方式添加一个UI Tests，点击xcode的菜单，找到target栏

![已有项目添加Target](http://cc.cocimg.com/api/uploads/20150701/1435721039222717.png)

在Test选项中选择Cocoa Touch UI Testing Bundle 

![选择测试类型](http://cc.cocimg.com/api/uploads/20150701/1435721045957787.png)

这时候test组件添加成功，它在项目中的位置如下图所示

![文件结构](http://cc.cocimg.com/api/uploads/20150701/1435721055950990.png)

###第二步：创建测试代码
手动创建测试代码（适用于已经了解测试代码结构的） 

打开测试文件，在testExample()方法中添加测试代码 

![手动创建](http://cc.cocimg.com/api/uploads/20150701/1435721111430047.png)

如果不知道如何写测试代码，则可以参考自动生成的代码样式

自动生成测试步骤 

选择测试文件后，点击录制按钮

![录制脚本](http://cc.cocimg.com/api/uploads/20150701/1435721145107681.png)

这时候开始进行操作，它会记录你的操作步骤，并生成测试代码 

下图就是在一些操作后自动生成的测试代码 

![生成代码](http://cc.cocimg.com/api/uploads/20150701/1435721179778188.png)

这时候可以分析测试代码的语法，以便你自己手动修改或者手写测试代码

开始测试 
点击testExample方法旁边的播放按钮，它就开始进行自动测试了，这时候你会看到app在自动操作 

![开始测试](http://cc.cocimg.com/api/uploads/20150701/1435721216756283.png)

也可以按下左侧.m文件旁的按钮，对该文件中所有的测试用例都自动执行

##测试元素涉及的语法

XCUIApplication： 
继承XCUIElement，这个类掌管应用程序的生命周期，里面包含两个主要方法 
launch(): 
启动程序 
terminate(): 
终止程序

XCUIElement: 
继承NSObject，实现协议XCUIElementAttributes, XCUIElementTypeQueryProvider 
可以表示系统的各种UI元素 
exist: 
可以让你判断当前的UI元素是否存在，如果对一个不存在的元素进行操作，会导致测试组件抛出异常并中断测试 
descendantsMatchingType(type:XCUIElementType)->XCUIElementQuery: 
取某种类型的元素以及它的子类集合 
childrenMatchingType(type:XCUIElementType)->XCUIElementQuery: 
取某种类型的元素集合，不包含它的子类

这两个方法的区别在于，你仅使用系统的UIButton时，用childrenMatchingType就可以了，如果你还希望查询自己定义的子Button，就要用descendantsMatchingType

###UI元素的基本交互方法

以下即为我们测试中经常使用的操作命令：

```
tap(): 点击 
doubleTap(): 双击 
pressForDuration(duration: NSTimeInterval): 长按一段时间，在你需要进行延时操作时，这个就派上用场了 
swipeUp(): 向上滑
swipeLeft(): 向左滑
swipeRight(): 向右滑
typeText(text: String): 用于textField和textView输入文本时使用，使用前要确保文本框获得输入焦点，可以使用tap()函数使其获得焦点
```

由于不太方便贴图，这里就不再给出完整的例子了，拿一个别人的例子供参考：

测试中，如果是手动编写用例，要注意，每个测试对象，尤其是文本输入框，在输入内容之前，一定不能省去获取焦点的tap动作，切记！


 