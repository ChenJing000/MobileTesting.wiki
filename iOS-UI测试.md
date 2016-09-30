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

