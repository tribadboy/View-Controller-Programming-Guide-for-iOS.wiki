#**iOS视图控制器程序设计向导**
## **_展示和过渡_**
## _**定制过渡动画**_

***
过渡动画提供你的应用程序界面变化的视觉反馈。UIKit框架提供了一套标准的过渡方式来使用当呈现视图控制器的时候，并且你可以用你自己的自定义过渡来补充标准过渡。
  
##过渡动画序列
  
一个过渡动画交换了一个视图控制器和另一个视图控制器的内容。有两种类型的过渡：演示和解除。演示过渡为您的应用程序的视图控制器层次增加了一个新的视图控制器，然而一个解除过渡从该层次中移除了一个或多个视图控制器。
  
实现一个过渡动画需要很多对象。UIKit提供所有涉及过渡对象的默认版本，你可以自定义它们所有或只是其中一小部分。如果你选择了一组合适的对象，你应该能够用少量的代码来创建你的动画。即使是包含了交互的动画也可以很容易实现，如果你充分利用UIKit提供的现有代码。
  
####过渡位图
  
过渡委托是过渡动画和自定义演示的出发点。过渡委托是一个对象，你可以给它定义，并符合[UIViewControllerTransitioningDelegate](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewControllerTransitioningDelegate_protocol/index.html#//apple_ref/occ/intf/UIViewControllerTransitioningDelegate)协议。它的工作是提供给UIKit以下对象：
  
* **动画对象**。一个动画对象负责创建用于显示或隐藏一个视图控制器的视图的动画。过渡委托可以提供单独的动画对象来呈现和解聘视图控制器。动画对象遵守[UIViewControllerAnimatedTransitioning](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewControllerAnimatedTransitioning_Protocol/index.html#//apple_ref/occ/intf/UIViewControllerAnimatedTransitioning)协议。
  
* **交互动画对象**。一个交互式的动画对象使用触摸事件和手势识别驱动自定义动画的时间。交互式动画对象遵守[UIViewControllerIteractiveTransitioning](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewControllerInteractiveTransitioning_protocol/index.html#//apple_ref/occ/intf/UIViewControllerInteractiveTransitioning)协议。
  
创建交互式动画的最简单方法是子类[UIPercentDrivenInteractiveTransition](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIPercentDrivenInteractiveTransition_class/index.html#//apple_ref/occ/cl/UIPercentDrivenInteractiveTransition)类和添加事件处理代码到你的子类。那个类控制的使用现有的动画对象创建的动画的时间。如果你创建自己的交互式动画，你必须渲染你自己动画的每一帧。
  
* **演示控制器**。当视图控制器在屏幕上时，演示控制器管理着演示风格。该系统为内置的演示样式提供演示控制器，并且您可以为自己的演示样式提供自定义的演示控制器。有关创建自定义演示控制器的更多信息，请参见[Creating Custom Presentations](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/DefiningCustomPresentations.html#//apple_ref/doc/uid/TP40007457-CH25-SW1)。
  
对一个视图控制器的transitioningdelegate属性分配过渡的代表告诉UIKit你想要执行一个自定义过渡或演示。你的代表可以有选择性地选择它所提供的对象。如果你不提供动画对象，UIKit使用标准的过渡动画视图控制器的modaltransitionstyle财产。090099090