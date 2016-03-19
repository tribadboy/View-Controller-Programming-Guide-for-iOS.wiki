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
  
给一个视图控制器的[transitionDelegate](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instp/UIViewController/transitioningDelegate)属性指定一个过渡委托告诉来UIKit，你想要执行一个自定义过渡或展示。你的委托可以有选择性地选择它所提供的对象。如果你不提供动画对象，UIKit使用视图控制器的[modalTransitionStyle]()属性中的标准过渡动画。
  
图10-1 展示了过渡委托和对于已呈现的视图控制器的动画对象见的关系。演示控制器只有当视图控制的[modalPresentationStyle](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instp/UIViewController/modalPresentationStyle)属性被设置为[UIModalPresentationCustom](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/c/econst/UIModalPresentationCustom)时才被使用。
  
######图10-1 自定义的演示和动画对象
  
![图10-1 自定义的演示和动画对象](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/Art/VCPG_custom-presentation-and-animator-objects_10-1_2x.png)
  
有关如何实现你的过渡委托的信息，请参看[Implementing the Transitioning Delegate](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/CustomizingtheTransitionAnimations.html#//apple_ref/doc/uid/TP40007457-CH16-SW15)。有关过渡委托对象的方法的更多信息，请参看[UIViewControllerTransitioningDelegate Protocol Reference](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewControllerTransitioningDelegate_protocol/index.html#//apple_ref/doc/uid/TP40013060)。
  
####定制动画序列
  
当一个已呈现的视图控制器的[transitioningDelegate](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instp/UIViewController/transitioningDelegate)属性包涵一个有效对象时，UIKit使用你提供的定制动画对象来呈现那个视图控制器。因为它准备一个演示，UIKit调用你的过渡委托的[animationControllerForPresentedController:presentingController:sourceController:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewControllerTransitioningDelegate_protocol/index.html#//apple_ref/occ/intfm/UIViewControllerTransitioningDelegate/animationControllerForPresentedController:presentingController:sourceController:)方法来检索定制的过渡对象。如果一个对象是可用的，UIKit执行以下步骤：
  
1. UIKit调用过渡委托的[interactionControllerForPresentation:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewControllerTransitioningDelegate_protocol/index.html#//apple_ref/occ/intfm/UIViewControllerTransitioningDelegate/interactionControllerForPresentation:)方法来看看是否一个交互式对象是可用的。如果那个方法返回nil，UIKit执行没有用户交互的动画。
  
2. UIkit调用动画对象的[transitionDuration](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewControllerAnimatedTransitioning_Protocol/index.html#//apple_ref/occ/intfm/UIViewControllerAnimatedTransitioning/transitionDuration:)方法来使动画持续。
  
3. UIKit调用适当的方法来开始动画：对于非交互式对象，UIKit调用动画对象的[animateTransition:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewControllerAnimatedTransitioning_Protocol/index.html#//apple_ref/occ/intfm/UIViewControllerAnimatedTransitioning/animateTransition:)方法。对于交互式对象，UIKit调用交互式对象的[startInteractiveTranstion](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewControllerInteractiveTransitioning_protocol/index.html#//apple_ref/occ/intfm/UIViewControllerInteractiveTransitioning/startInteractiveTransition:)方法。
  
4. UIKit等待一个动画对象来调用上下文过渡对象的[completeTransition](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewControllerContextTransitioning_protocol/index.html#//apple_ref/occ/intfm/UIViewControllerContextTransitioning/completeTransition:)。您自定义的动画调用这个方法在它的动画结束时，特别是在动画的结束块中。调用这个方法来结束过渡并且让UIKit知道它能调用[presentViewController:animated:completion:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instm/UIViewController/presentViewController:animated:completion:)方法的结束处理器并且调用动画对象自己的[animationEnded:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewControllerAnimatedTransitioning_Protocol/index.html#//apple_ref/occ/intfm/UIViewControllerAnimatedTransitioning/animationEnded:)方法。
  
当解除一个视图控制器时，UIKit调用你的过渡委托的[animationControllerForDismissedController:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewControllerTransitioningDelegate_protocol/index.html#//apple_ref/occ/intfm/UIViewControllerTransitioningDelegate/animationControllerForDismissedController:方法并且执行下述步骤：
  
1. UIKit调用过渡委托的[interactionControllerForDimissal:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewControllerTransitioningDelegate_protocol/index.html#//apple_ref/occ/intfm/UIViewControllerTransitioningDelegate/interactionControllerForDismissal:)方法来看看是否一个交互式对象是可用的。如果该方法返回nil，UIKit执行非用户交互的动画。
  
2. UIKit调用一个动画对象的[transitionDuration:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewControllerAnimatedTransitioning_Protocol/index.html#//apple_ref/occ/intfm/UIViewControllerAnimatedTransitioning/transitionDuration:)方法来使得动画持续。
  
3. UIKit调用合适的方法来开始一个动画：对于非交互式的动画，UIKit调用动画对象的[animateTransition:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewControllerAnimatedTransitioning_Protocol/index.html#//apple_ref/occ/intfm/UIViewControllerAnimatedTransitioning/animateTransition:)方法。对于交互式对象，UIKit调用交互式对象的[startInteractiveTransition:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewControllerInteractiveTransitioning_protocol/index.html#//apple_ref/occ/intfm/UIViewControllerInteractiveTransitioning/startInteractiveTransition:)方法。
  
4. UIKit等待一个动画对象来调用上下文过渡对象的[completeTransition:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewControllerContextTransitioning_protocol/index.html#//apple_ref/occ/intfm/UIViewControllerContextTransitioning/completeTransition:)方法。你的定制的动画调用这个方法在动画结束之后，特别是在动画的结束块中。调用这个方法结束过渡并且让UIKit知道它能调用[presentViewController:animated:completion:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instm/UIViewController/presentViewController:animated:completion:)方法的结束处理器并且调用动画对象自己的[animationEnded:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewControllerAnimatedTransitioning_Protocol/index.html#//apple_ref/occ/intfm/UIViewControllerAnimatedTransitioning/animationEnded:)方法。
  
>重点
  
>在你的动画结束时调用[completeTransition:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewControllerContextTransitioning_protocol/index.html#//apple_ref/occ/intfm/UIViewControllerContextTransitioning/completeTransition:)方法是需要的。UIKit不会结束过渡过程，从而返回你的应用程序的控制，知道你调用了那个方法。