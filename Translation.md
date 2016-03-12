#**iOS视图控制器程序设计向导**
***
## **_概述_**
### _视图控制器的地位_

视图控制器是你的app上内部结构的基础。每一款app都至少有一个视图控制器，并且大多数的app都有多个。每个视图控制器管理你的app上的用户界面的一部分，以及该接口与底层数据之间的交互。视图控制器也有助于你的用户界面不同部分之间的转换。

由于它们在你的app中扮演了如此重要的角色，视图控制器也几乎是你要做的所有事的中心。UIViewController类定义了一些方法和属性来管理你的视图、处理事件、从一个视图控制器到另一个的转换，并你的且协调你的app中的其他部分。 你将要给它的子类或它的子类之一添加一些代码来实现你的app中的某些行为。

有两种方式的视图控制器：
* _内容视图控制器_ 管理您的应用程序的内容的一个离散的一部分，并且是您创建的视图控制器的主要类型。
* _容器视图控制器_ 收集来自其他视图控制器（称为子视图控制器）的信息，并将其呈现在一种有利于导航的方式中，或者有所区分地展示那些视图控制器的内容。

大多数的app都是两种类型的视图控制器的混合体。

#### 视图管理

视图控制器的最重要的作用是管理一个分层次的视图。每一个视图控制器有一个根视图，它装入了所有的视图控制器的内容。在这种根视图中，您将添加视图来显示您要展示的内容。图1-1阐明了视图控制器和视图之间的内在关系。视图控制器总是参考其根视图，并且每个视图对它的子视图都有很高的参照性。

##### **Figure 1**-1Relationship between a view controller and its views
![ Figure 1-1Relationship between a view controller and its views](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/Art/VCPG_ControllerHierarchy_fig_1-1_2x.png)

> NOTE

> 在视图控制器的视图层次结构中使用[outlets](https://developer.apple.com/library/ios/documentation/General/Conceptual/Devpedia-CocoaApp/Outlet.html#//apple_ref/doc/uid/TP40009071-CH4)访问其他视图是很常见的做法。因为一个视图控制器管理所有视图的内容，outlets可以让你存储这些视图的参照。当视图从storyboard中加载时，outlets可以自动地链接到那些真实的视图对象。


<br>
一个内容视图控制器管理着它的所有视图。一个容器视图控制器管理它自己的视图，以及它的一个或多个子视图控制器的根视图。容器不能管理其子视图的内容。它只管理根视图，根据容器的设计选择它的大小并且放置它。图1-2说明了拆分视图控制器和它的子视图控制器之间的关系。拆分视图控制器管理其子视图的整体大小和位置，但子视图控制器管理这些视图的实际内容。
<br>
##### **Figure 1-2View controllers can manage content from other view controllers**
![Figure 1-2View controllers can manage content from other view controllers](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/Art/VCPG_ContainerViewController_fig_1-2_2x.png)

