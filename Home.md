移动测试领域尤其是UI界面测试的自动化一直是测试的痛点，本文根据我们实际使用中的情况进行一些记录和总结，供后来者参考，少走弯路。

##安卓界面测试
安卓端的界面测试，我们目前一直在使用的是Monkeyrunner，这个目前比较成熟，使用的是Python进行解释执行。monkeyrunner工具提供了一个API，运用该API编写的程序可以不用通过android代码来直接控制android设备和模拟器，我们可以写一个python程序对android应用程序或测试包进行安装、运行、发送模拟击键，对用户界面进行截图并将截图存储等操作。monkeyrunner工具的主要设计目的是用于测试application/framework层上的应用程序和设备、或用于运行单元测试套件，也可以用于其它目的。

而另外一个叫monkey的工具，是直接运行在设备或模拟器的adb shell中，生成用户或系统的伪随机事件流。

网上有很多资料，大家可以自行搜索使用即可，我们在实际使用当中，录制屏幕脚本实际效果较好，回放执行的稳定程度有一些问题，有时候首次连接会遇到抛异常，连接两次以后就正常了。

另外录屏（触屏事件跟坐标相关）在不同分辨率手机之间不能通用，因此我们只是固定一款手机，做基本的功能回归测试。

另外一个工具，下面讲calabash会提到，那个工具可以跨安卓和iOS。

##iOS界面测试

目前我们研究了由Xamarin维护的测试框架中的[Calabash](http://calaba.sh)，这个框架能够通过在app中嵌入server，使得测试方通过与server通信来达到测试的目的。进而，与自动化BDD框架[Cucumber](https://cucumber.io)结合，可以做到用例的类自然语言描述和执行，底层引擎是ruby。（当然，有人不太乐意使用ruby，相对应的有python框架[Lettuce](http://pythonhosted.org/lettuce/)）

下面，我们先介绍基本的Calabash。（参考文献：[calabash-ios-example](https://github.com/calabash/calabash-ios-example)）

### 安装环境需求

* MacOS 10.10 or 10.11
* Xcode 6 or 7
* iOS Devices >= 7.1
* iOS Simulators >= 8.0
* ruby >= 2.0 (latest is preferred)

推荐使用rbenv或rvm管理ruby环境。 另外，推荐不要使用sudo来安装gems, 请查阅[为何不使用sudo安装gems](https://github.com/calabash/calabash-ios/wiki/Best-Practice:--Never-install-gems-with-sudo).

接下来需要安装Bundler：

```
$ gem install bundler
```

### 第一步: 安装calabash.framework

完整的指南在 [Tutorial: How to add Calabash to
Xcode](https://github.com/calabash/calabash-ios/wiki/Tutorial%3A-How-to-add-Calabash-to-Xcode)

```
# 安装必要的gems
$ bundle update

# 确保能编译app
$ make app

# 下载最新的 calabash.framework
$ bundle exec calabash-ios download
```

打开Xcode并更新Linker Flags，注意，为了不影响release版在app store中的发布，这个选项的更改仅限于Debug配置下.

![alt text](https://cloud.githubusercontent.com/assets/466104/10670656/c9c97312-78e6-11e5-8214-750a47a065eb.png "Link calabash.framework")

如下为需加入的linker flags:

```
-ObjC -force_load "$(SOURCE_ROOT)/calabash.framework/calabash" -framework CFNetwork
```

接下来，就可以在Xcode中编译和运行iOS模拟器了，运行起来以后，在控制台能看见如下输出：

```
DEBUG CalabashServer:222 | Creating the server: <LPHTTPServer: 0x7fe97a507ef0>
DEBUG CalabashServer:223 | Calabash iOS server version: CALABASH VERSION: 0.16.4
```

### 第二步: 启动cucumber(暂时不使用的时候可以跳过)

```
# Generate a features dir
$ bundle exec calabash-ios gen

# 告诉Calabash你的app所在路径(see Where is are the .app and ipa? below)
$ export APP=Products/app/<YourApp>.app

# 尝试运行cucumber
$ bundle exec cucumber
```

### 第三步：打开控制台

```
# The console is a ruby irb
$ bundle exec calabash-ios console
# 也可以直接运行 calabash-ios console

# Launch the app with Calabash.
> start_test_server_in_background

# 可以逐行输入交互命令
# 查询标记有"Name"的界面对象，如视图、按钮等等，该命令返回所有符合条件的对象
> query("* marked:'Name'")
# 对符合括号中条件的对象进行点击，如果符合的对象有多个，则点击第一个（后面会解释，其实就是index为0的对象）
> touch("* marked:'Name'")
# 输入文字 "Hello!"
> keyboard_enter_text("Hello!")
```

### Calabash交互语法简介

#### 基本概念
查询（Query）表达式即字符串，例如`"button"`匹配当前界面下的所有按钮对象（Class名为button）

通常，查询表达式可以为一系列子表达式组成的序列，由空格分隔，例如： `"e0 e1 e2 ... en"`。这些子表达式的类型可以为： `ClassName`, `Filter`, `DOM`。并且计算匹配过程是自左至右。这也意味着，如果给定的是一组view，则匹配的方向是逐渐下降和深入。

### 过滤条件（Filter）

Filter用于根据一定条件筛选出符合条件的视图。一般形式如下:

    prop:val

其中`prop`是一个属性（property）的名字，而`val`则可以是一个字符串、整数或者布尔值。字符串由单引号进行定界，例如`'Cell 2'`表示字符串"Cell 2"。布尔值则通过`true`和`false`表示。

The property names map to "getter"-methods of the view objects. In general `prop:val` will try to call:

- `prop()`
- `getProp()`
- `isProp()`

in that order. If no method is found, the view object is not included. If one of the methods is found, it is called, and the result is compared to `val`. If they are equals values, the view is included.

Some names have special meaning. These are `marked`, `index` and `id`, and their meaning is explained below. 
 
`marked`: The simplest and most common filter is `marked`.

    "button marked:'Login'"

This filters by `id`, `contentDescription` or `text`. In the example, first all button views are found. Then only those which have `id`, `contentDescription` or `text` equal to 'Login' are selected (i.e., "filtered" out).

`index`: Filters by index:

    "button index:0"

returns the first button found. We recommend only using `index` in rare cases. The reason is that using `index` leads to fragile tests that often break if the UI changes slightly. 

`id`: A special construct that supports views by string id.

    "button id:'login_button'"

In general, you can filter on any method which returns a simple result like a integer, string or boolean.

    "button isEnabled:true"