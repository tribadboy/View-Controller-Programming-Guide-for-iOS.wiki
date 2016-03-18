#**iOS视图控制器程序设计向导**
## **_自适应和尺寸变化_**
## _**建立一个自适应界面**_

***自适应接口应响应的特点和尺寸的变化。在视图控制器级别，你使用特性来对要显示的内容和内容的布局进行粗级别的确定。例如，当尺寸类更改时，您可以选择更改视图属性、显示或隐藏视图，或显示一个完全不同的视图集。在做出这些大的决定之后，你可以使用尺寸改变来调整你的内容。
  
  
##适应特征改变
  
特性给你一种方式来根据不同的环境有所区别地配置你的应用程序，你可以用它们来做粗略调整到你的界面。大多数你做的有关特性的改变可以直接在你的故事板文件中操作，但是一些需要额外的代码。
  
###配置你的故事板来处理不同的尺寸类
  
界面生成器可以很容易地使你的界面适应不同的尺寸类。故事板编辑器包括了一些支持，为了在不同的尺寸配置中显示你的界面，为了在特定的配置中移除视图，为了指定不同的布局约束。您还可以创建用于传送不同大小级别图片的图像资产。使用这些工具，意味着你不需要以编程方式在运行时做同样的改变。相反，当目前的尺寸级别改变时，UIKit会自动更新你的界面。
　　
图13-1说明你在界面生成器（Interface Builder）中配置界面所使用的工具。尺寸级别视图控制改变你界面的外观。使用那个控制来看看你的界面如何找到一个给定的级别。个人观点，使用安装器控制配置不论是否存在一个为了给定的尺寸级别配置的视图。使用加号（+）按钮，在复选框的左边添加新配置。
  
######图13-1 针对不同的尺寸级别定制你的界面
  
![图13-1 针对不同的尺寸级别定制你的界面](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/Art/size_class_ib_setting_2x.png)
  
> NOTE
>   
> 卸载遗留在视图层次中的视图，可能会操作正常，但它们不出现在屏幕上。
  
图像资料是存储你的应用程序的图像资源的首选途径。每个图像资料包含同一幅图像的多个版本，每个版本都设计为一个特定的配置。除了给标准和Retina显示指定不同的图像，你可以给不同的水平和垂直尺寸级别指定不同的图像。当配置一个图像资料时，一个[UIImageView](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIImageView_Class/index.html#//apple_ref/occ/cl/UIImageView)对象自动选择与当前的大小和分辨率相关的图像。
  
图13-2显示图片资料的属性。改变宽度和高度属性给许多目录中的图片添加了位置。对于每个尺寸级别的组合，使用图片填补来这些位置。
  
######图13-2 对于不同尺寸级别配置图像资料
  
![图13-2 对于不同尺寸级别配置图像资料](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/Art/size_class_image_asset_2x.png)
  
##改变子视图控制器的特征
  
子视图控制器默认继承父视图控制器的属性。像尺寸级别属性，子视图控制器与父视图控制器具有相同的属性可能没什么意义。例如，在一个常规的环境视图控制器可能需要指定一个紧凑的尺寸类给一个或多个字视图控制器来反映减少的空间量。当实现一个容器视图控制器时，你修改字视图控制器的属性通过调用容器视图控制器的[setOverrideTraitCollection:forChildViewController:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instm/UIViewController/setOverrideTraitCollection:forChildViewController:)方法。
  
清单13-1说明如何创建一组新的特征并把它们与其子视图控制器相联系。你执行这个父视图控制器的代码，并只需要做一次。重写的属性保留在子视图控制器中直到你再次改变它们或直到你从你的视图控制器层次结构中移除了字视图控制器。
  
######清单13-1 改变字视图控制器的属性
  
    UITraitCollection* horizTrait =                [UITraitCollection      
                 traitCollectionWithHorizontalSizeClass:UIUserInterfaceSizeClassRegular];
    UITraitCollection* vertTrait = [UITraitCollection
                 traitCollectionWithVerticalSizeClass:UIUserInterfaceSizeClassCompact];
    UITraitCollection* childTraits = [UITraitCollection
                 traitCollectionWithTraitsFromCollections:@[horizTrait, vertTrait]];
 
    [self setOverrideTraitCollection:childTraits forChildViewController:self.childViewControllers[0]];   
  
当父视图控制器的属性改变时，子视图控制器继承了任何不回被其父视图控制器明确重写的属性。例如，当父视图的水平尺寸级别从常规变到紧凑时，在前面的例子中的子视图控制器保留其常规水平尺寸级别。然而，如果[displayScale](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UITraitCollection_ClassReference/index.html#//apple_ref/occ/instp/UITraitCollection/displayScale)属性变化，字视图控制器继承新值。
  
##呈现的视图控制器适应一个新风格
  
呈现的视图控制器在水平上常规和紧凑环境之间自动适应。当从一个水平上常规环境到紧凑环境转换时，UIKit默认改变了内置演示风格到[UiModalPresentationFullScreen](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/c/econst/UIModalPresentationFullScreen)。对于自定义呈现风格，你的演示控制器可以确定适应行为，并相应调整呈现。
  
对于某些应用程序，适应一个全屏风格可能是一个现实的问题。例如，一个弹出通常通过敲击它的外部边界而消除，但这样做在一个弹出覆盖了整个屏幕的紧凑的环境中是不可能的 ，如图13-3所示。当默认的适应方式是不合适的，你可以告诉UIKit使用不同的风格或呈现完全不同的视图控制器，那更适合于全屏幕方式。
  
图13-3 在常规和紧凑环境中的弹出
![图13-3 在常规和紧凑环境中的弹出](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/Art/VCPG_popover-in-regular-and-compact-views_13_3_2x.png)
  
为一个呈现风格改变一个默认的自适应行为，分配一个[委托](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIPresentationController_class/index.html#//apple_ref/occ/instp/UIPresentationController/delegate)给相关的演示控制器。你可以使用呈现的视图控制器的[presentationController](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instp/UIViewController/presentationController)属性来访问演示控制器。演示控制器在做任何与适应性相关的改变前要询问你的委托对象。比起默认方式，该委托可以返回不同的呈现风格，它可以提供另一个视图控制器给呈现控制器来演示。
  
使用委托的[adaptivePresentationStyleForPresentatioCcontroller：](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIAdaptivePresentationControllerDelegate_protocol/index.html#//apple_ref/occ/intfm/UIAdaptivePresentationControllerDelegate/adaptivePresentationStyleForPresentationController:)方法指定不同的呈现风格而非默认风格。当转换到一个紧凑的环境中时，唯一支持的方式便是两个全屏幕方式或[UiModalPresentationNone](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/c/econst/UIModalPresentationNone)。返回UIModalPresentationNone告诉演示控制器忽略紧凑的环境，继续使用过去的呈现风格。在弹出的情况下，忽略变化给你在所有的设备上同样的iPad样式的弹出行为。图13-4显示默认的全屏适应与并排不适应，这样你可以比较结果的展示。
  
######图13-4 为一个呈现的视图控制器改变自适应行为
  
![图13-4 为一个呈现的视图控制器改变自适应行为](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/Art/VCPG_changing-adaptive-behavior-for-presented-view-controller_13-4_2x.png)
  
未来完全替换视图控制器，实现委托的[presentationController：ViewControllerForAdaptivePresentationStyle：](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIAdaptivePresentationControllerDelegate_protocol/index.html#//apple_ref/occ/intfm/UIAdaptivePresentationControllerDelegate/presentationController:viewControllerForAdaptivePresentationStyle:)方法。当适应一个紧凑的环境时，您可能会使用这种方法将导航控制器插入到您的视图层次结构中，或者加载专为较小的空间设计的视图控制器。
  
##实现适应性弹出的提示
  
当在水平方向上从常规改变到紧凑时，弹出需要进行额外的操作。水平方向上紧凑的默认行为弹出它，为了改变成全屏的呈现。因为弹出通常通过敲击弹出的外部边界来解除，改变成全屏幕的显示忽略了消除弹出的主要技术。你可以补偿通过做下述的一件事来补偿那个行为：
  
* 将弹出的视图控制器压入到现有导航栈。当有一个可用的父导航控制器时，消除弹出并且将弹它的视图控制器压入导航栈。
  
* 添加控件将弹出消除当它以全屏幕呈现时。您可以将控件添加到弹出的视图控制器中，但更好的选择是把使用[viewControllerForAdaptivePresentationStyle：](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIAdaptivePresentationControllerDelegate_protocol/index.html#//apple_ref/occ/intfm/UIAdaptivePresentationControllerDelegate/presentationController:viewControllerForAdaptivePresentationStyle:)方法来给导航控制器交换弹出。使用导航控制器为您提供了一个模型接口和空间来添加一个按钮或其他控件来消除一个内容。
  
* 使用演示控制器委托来消除任何适应性变化。获得弹出演示控制器然后分配一个委托给它来实现[adaptivePresentationStyleForPresentationController：](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIAdaptivePresentationControllerDelegate_protocol/index.html#//apple_ref/occ/intfm/UIAdaptivePresentationControllerDelegate/adaptivePresentationStyleForPresentationController:)方法。从该方法返回UIModalPresentationNone导致弹出继续作为一个弹出被显示。对于更多的信息，参看[Adapting Presented View Controller to a New Style](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/BuildinganAdaptiveInterface.html#//apple_ref/doc/uid/TP40007457-CH32-SW6)。
  
##响应尺寸变化
  
尺寸变化可能因为许多原因发生，包括下列因素：
  
* 基本窗口的尺寸变化，通常是因为方向变化。
* 一个父视图控制器调整了它的一个子视图控制器的大小。
* 一个演示控制器改变了它的呈现的视图控制器的尺寸。
  
当尺寸发生变化时，UIKit通过标准的布局过程来自动更新可见的视图控制器层次的尺寸和位置。如果您使用自动布局约束来指定你的视图的大小和位置，您的应用程序自动适应任何尺寸的变化，并在不同屏幕大小的设备上运行。
  
如果你的自动布局约束是不足以实现你想要的样子，你可以用[viewWillTransitionToSize：withTransitionCoordinator：](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIContentContainer_Ref/index.html#//apple_ref/occ/intfm/UIContentContainer/viewWillTransitionToSize:withTransitionCoordinator:)方法来给你的布局做出改变。您还可以使用该方法来创建额外的动画，来与尺寸改变的动画一起运行。例如，一个接口旋转过程中，你可以使用过渡协调者的[targetTransform](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewControllerTransitionCoordinatorContext_Protocol/index.html#//apple_ref/occ/intfm/UIViewControllerTransitionCoordinatorContext/targetTransform)属性来创建一个你的部分界面的计数器旋转矩阵。
  
<br>
[<div align="right">上一篇：自适应模型</div>](https://github.com/tribadboy/View-Controller-Programming-Guide-for-iOS/wiki/The-Adaptive-Model)