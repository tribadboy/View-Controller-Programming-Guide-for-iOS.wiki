#**iOS视图控制器程序设计向导**
## **_概述_**
## _**视图控制器的角色**_

***

视图控制器是你的app上内部结构的基础。每一款app都至少有一个视图控制器，并且大多数的app都有多个。每个视图控制器管理你的app上的用户界面的一部分，以及该接口与底层数据之间的交互。视图控制器也有助于你的用户界面不同部分之间的转换。

由于它们在你的app中扮演了如此重要的角色，视图控制器也几乎是你要做的所有事的中心。UIViewController类定义了一些方法和属性来管理你的视图、处理事件、从一个视图控制器到另一个的转换，并你的且协调你的app中的其他部分。 你将要给它的子类或它的子类之一添加一些代码来实现你的app中的某些行为。

有两种方式的视图控制器：
* _内容视图控制器_ 管理您的应用程序的内容的一个离散的一部分，并且是您创建的视图控制器的主要类型。
* _容器视图控制器_ 收集来自其他视图控制器（称为子视图控制器）的信息，并将其呈现在一种有利于导航的方式中，或者有所区分地展示那些视图控制器的内容。

大多数的app都是两种类型的视图控制器的混合体。

#### 视图管理

视图控制器的最重要的作用是管理一个分层次的视图。每一个视图控制器有一个根视图，它装入了所有的视图控制器的内容。在这种根视图中，您将添加视图来显示您要展示的内容。图1-1阐明了视图控制器和视图之间的内在关系。视图控制器总是参考其根视图，并且每个视图对它的子视图都有很高的参照性。

###### **图 1-1 视图控制器和它的子视图之间的关系**
![ Figure 1-1Relationship between a view controller and its views](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/Art/VCPG_ControllerHierarchy_fig_1-1_2x.png)

> NOTE

> 在视图控制器的视图层次结构中使用[outlets](https://developer.apple.com/library/ios/documentation/General/Conceptual/Devpedia-CocoaApp/Outlet.html#//apple_ref/doc/uid/TP40009071-CH4)访问其他视图是很常见的做法。因为一个视图控制器管理所有视图的内容，outlets可以让你存储这些视图的参照。当视图从storyboard中加载时，outlets可以自动地链接到那些真实的视图对象。


<br>
一个内容视图控制器管理着它的所有视图。一个容器视图控制器管理它自己的视图，以及它的一个或多个子视图控制器的根视图。容器不能管理其子视图的内容。它只管理根视图，根据容器的设计选择它的大小并且放置它。图1-2说明了拆分视图控制器和它的子视图控制器之间的关系。拆分视图控制器管理其子视图的整体大小和位置，但子视图控制器管理这些视图的实际内容。
<br>
###### **图 1-2 视图控制器管理其内容**
![Figure 1-2View controllers can manage content from other view controllers](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/Art/VCPG_ContainerViewController_fig_1-2_2x.png)

关于如何管理你的视图控制器的视图，请参看[view controller](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/DefiningYourSubclass.html#//apple_ref/doc/uid/TP40007457-CH7-SW6)。

<br>
#### 数据编组

视图控制器表现得就像它所管理的视图与您的应用程序的数据之间的中介。[UIViewController](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/cl/UIViewController)类提供的方法和属性，可以让你管理你的应用程序的视觉呈现。当你编写UIViewController的子类时，你可以添加任何所需变量来管理子类中的数据。添加自定义变量创建一个关系如图1-3，在视图控制器参照你提供的数据和视图所使用的数据来呈现。将数据如何在两者间来回移动是你的责任。

###### 图 1-3 视图控制器在数据对象和视图间调停
![1-3](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/Art/VCPG_CustomSubclasses_fig_1-3_2x.png)

<br>

对于视图控制器和数据对象，您应该始终保持一个完全的区分。大多数的逻辑是为了确保您的数据对象本身的那些数据结构的完整性。视图控制器可以验证视图的输入，然后以数据对象需要的那种格式进行封装，但是，在管理真实的数据时，您应该将视图控制器的作用最小化。

一个UIDocument对象是一种方式来管理你的数据并使之与视图控制器分离。一个文档对象是一个控制器对象，该对象知道如何读和写数据来持久存储。当您用一个子类，您将添加任何您需要的逻辑和方法来提取数据，并将其传递给一个视图控制器或应用程序的其他部分。视图控制器可以存储任何其接收到的数据的备份，以使其更容易更新视图，但该文档仍拥有真实的数据。
<br>

#### 用户的交互作用

视图控制器是一个[响应对象](https://developer.apple.com/library/ios/documentation/General/Conceptual/Devpedia-CocoaApp/Responder.html#//apple_ref/doc/uid/TP40009071-CH1)，并有能力处理响应链上的事件。虽然它们能够这样做，视图控制器也很少直接处理触摸事件。相反，视图通常处理自己的触摸事件，并将结果报告给相关[委托](https://developer.apple.com/library/ios/documentation/General/Conceptual/DevPedia-CocoaCore/Delegation.html#//apple_ref/doc/uid/TP40008195-CH14)或目标对象的方法，在视图控制器中通常也是如此。因此，在视图控制器中的大多数事件是使用委托方法或[动作方法](https://developer.apple.com/library/ios/documentation/General/Conceptual/Devpedia-CocoaApp/TargetAction.html#//apple_ref/doc/uid/TP40009071-CH3)来处理的。
<br>
  
有关在视图控制器中执行操作方法的更多信息，请参见[用户处理交互](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/DefiningYourSubclass.html#//apple_ref/doc/uid/TP40007457-CH7-SW11)。有关处理其他类型的事件信息，请参看[iOS事件处理指南](https://developer.apple.com/library/ios/documentation/EventHandling/Conceptual/EventHandlingiPhoneOS/Introduction/Introduction.html#//apple_ref/doc/uid/TP40009541)。

####资源管理
  
视图控制器对所有视图和它创建的任何对象的负责。[UIViewController](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/cl/UIViewController)类自动处理大多数的视图管理。例如，UIKit自动释放任何与视图相关且不再需要的资源。在你的UIViewController子类，您要对任何您显式创建的对象负责。
  
当可用内存不足时，UIKit要求应用程序释放其不再使用的资源。其中一种方法，它通过调用你的视图控制器的[didReceiveMemoryWarning](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instm/UIViewController/didReceiveMemoryWarning)方法。使用该方法来删除您不再需要的或者可以轻易在稍后重建的对象的引用。例如，您可以使用该方法来删除缓存的数据。重要的是要释放尽可能多的内存，因为你正处在内存不足的情况下。消耗过多的内存的应用程序可能会被系统彻底终止来恢复内存。
  
####自适应性

视图控制器负责展示其视图，并且调节呈现的方式来匹配当前潜在环境。每一个iOS应用程序可以运行在iPad和几种不同尺寸的iPhone上。不是为每个设备提供不同的视图控制器和视图层次，使用单独的一个视图控制器来适应变化的空间需求应是非常简单的。
  
在iOS中，视图控制器需要处理粗粒度和细粒度的多种变化。当视图控制器的特性发生改变时，粗粒度的变化将会发生。特性是指描述整体环境的属性，例如显示规模。两个最重要的特征是视图控制器的水平和垂直的尺寸级别，这指明了视图控制器在给定的容量中拥有多大的空间。你可以使尺寸级别改变来调整你展示视图的方式，正如图1-4所示。当水平的尺寸是规整的，视图控制器就要充分利用额外的水平空间来安排它的内容。当水平尺寸是紧凑的，视图控制器则要垂直地安排其内容。

######图 1-4 根据尺寸改变调整视图
![根据尺寸改变调整视图](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/Art/VCPG_SizeClassChanges_fig_1-4_2x.png)
  
在给定的大小级别下，在任何时间都可能发生更多的细粒度的尺寸变化。当用户转动一个iPhone从肖像到远景时，尺寸级别可能不会改变，但屏幕尺寸通常会改变。当你使用自动布局时，UIKit会自动调整大小和视图的位置来匹配新的尺寸。如有需要，视图控制器可以进行额外的调整。
  
关于自适应性的更多信息，请参看[自适应性模型](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/TheAdaptiveModel.html#//apple_ref/doc/uid/TP40007457-CH19-SW1)。

<br>
[<div align="right">下一篇：视图控制器层次</div>](https://github.com/tribadboy/View-Controller-Programming-Guide-for-iOS/wiki/The-View-Controller-Hierarchy)