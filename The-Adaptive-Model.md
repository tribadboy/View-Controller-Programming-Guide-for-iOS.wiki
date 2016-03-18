#**iOS视图控制器程序设计向导**
## **_自适应和尺寸变化_**
## _**自适应模型**_

***
  
自适应界面是一个可用空间的充分利用。自适应意味着能够调整你的内容，所以它适合于任何iOS设备。iOS的自适应模型支持简单而动态的方式来重新安排和调整您的内容以响应变化。当你利用这个模型时，一个单一的应用程序可以适应非常不同的屏幕尺寸（如图12-1所示）用很少的额外代码。
  
######适应不同的设备和方向
![图12-1 适应不同的设备和方向](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/Art/VCPG_AdaptiveModel_13-1_2x.png)
  
自适应界面的一个重要工具是自动布局（Auto Layout）。使用自动布局，您定义了规则（称为约束），来控制您的视图控制器的视图布局。你可以创建这些规则以可见的方式在界面生成器中或以程序方式在代码中编写。当父视图的尺寸变化时，iOS自动根据您指定的约束重新调整剩余视图的大小并重新定位。
  
特征（Traits）是自适应模型的另一个重要组成部分。特征描述了您的视图控制器和视图必须操作的环境。特征帮助你在更高层次定义你的界面。
  
  
######特征的地位
  
当约束不足以管理布局时，您的视图控制器有几个机会作出改变。视图控制器、视图和其他一些其他对象管理一个特征集合，该集合指定了关于那个对象的当前环境。表12-1描述了特征以及如何使用它们来影响你的用户界面。
  
######表12-1 特征
  
特征              |   例子                          | 描述
------------------|--------------------------------|-------------------------------------------------------------
[horizontalSizeClass](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UITraitCollection_ClassReference/index.html#//apple_ref/occ/instp/UITraitCollection/horizontalSizeClass)|[UIUserInterfaceSizeClassCompact](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIKitDataTypesReference/index.html#//apple_ref/c/econst/UIUserInterfaceSizeClassCompact)|这个特点告知了你的界面的一般宽度。用它来做粗糙的布局决策，例如，是否视图是垂直堆叠、并排显示、完全隐藏或以另一种方式显示。
[verticalSizeClass](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UITraitCollection_ClassReference/index.html#//apple_ref/occ/instp/UITraitCollection/verticalSizeClass)|[UIUserInterfaceSizeClassRegular](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIKitDataTypesReference/index.html#//apple_ref/c/econst/UIUserInterfaceSizeClassRegular)|这个特点告知了你的界面的一般高度。如果你的设计要求你的所有内容都能填充在屏幕上，而不需要滚动条，就可以使用这个特征来进行布局决策。
[displayScale](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UITraitCollection_ClassReference/index.html#//apple_ref/occ/instp/UITraitCollection/displayScale)|2.0 |这个特征告知了是否内容显示在Retina屏上或是一个标准分辨率屏上。使用它（如有需要—）来做像素级的布局决策或选择一张图像的哪个版本来显示。
[userInterfaceIdiom](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UITraitCollection_ClassReference/index.html#//apple_ref/occ/instp/UITraitCollection/userInterfaceIdiom)|[UIUserInterfaceIdiomPhone](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIDevice_Class/index.html#//apple_ref/c/econst/UIUserInterfaceIdiomPhone)|这种特点提供了向后兼容的能力，并传告知你的应用程序正在运行的设备类型。尽可能避免使用这个特征。对于布局决策，使用水平和垂直大尺寸类来代替。
  
使用特征来决定如何呈现你的用户界面。当在界面生成器中建立界面时，使用特征来改变你显示的视图和图像，或者使用它们来申用不同的约束集。许多UIKit类，像UIImageAsset，使用您指定的特征来剪裁它们生成的信息。
  
这里有一些提示帮助你理解何时使用不同种类的特征：
  
* 使用尺寸类来对你的界面进行粗略的修改。尺寸类改变，是一个适当的时间添加或删除视图，添加或删除子视图控制器，或更改你的布局约束。你也可以什么都不做，然后使用它现成的布局约束让你的界面适应自动适应。
  
* 永远不要假设一个尺寸类与一个视图特定的宽度或高度相一致。您的视图控制器的尺寸类可以因为许多原因改变。例如，苹果手机上的一个容器视图控制器可以使其一个子视图在水平上经常强制它来显示各种内容。
  
* 视情况使用界面生成器为每个尺寸类指定不同的不拘约束。使用界面生成器指定约束比你自己添加和删除约束要简单得多。视同控制器通过在故事版申用合适的约束来自动处理尺寸类的改变。有关给不同尺寸类配置布局约束的信息，请参看[Configuring Your Storyboard to Handle Different Size Classes](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/BuildinganAdaptiveInterface.html#//apple_ref/doc/uid/TP40007457-CH32-SW2)。
  
* 避免使用习语信息来做有关你界面的布局和内容的决定。运行在iPad和iPhone上的应用程序通常显示相同的信息并且应该使用尺寸类进行布局。
  
