#**iOS视图控制器程序设计向导**
## **_展示和过渡_**
## _**创建自定义展示**_

***
  
UIKit分离了视图控制器的视图，从那个内容被呈现和显示在屏幕时。呈递的视图控制器是由一个潜在演示控制器对象管理，管理用于显示的视图控制器的视图的视觉风格。演示控制器可以做以下事情：
  
* 设定呈现的视图控制器的大小。
  
* 添加自定义视图来改变呈现内容的视觉外貌。
  
* 给它的任何定制的视图提供过渡动画。
  
* 在应用程序的环境中发生改变时适应呈现的视觉外貌。
  
UIKit给标准的呈现方式提供演示控制器。当你设置一个视图控制器的演示风格来UIModalPresentationCustom并且提供一个合适的过渡委托，UIKit使用您自定义的演示控制器代替。
  
  
##定制演示过程
  
当你呈现一个视图控制器其呈现方式是[UIModalPresentationCustom](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/c/econst/UIModalPresentationCustom)时，UIKit会寻找自定义演示控制器管理演示过程。随着演示的进行，UIKit调用演示控制器的方法，给其机会设置任何自定义视图并使其就位。
  
演示控制器工作在任何动画对象旁边来实现整体过渡。动画对象驱动视图控制器的内容放在屏幕上，并且演示控制器也处理一切。通常情况下，你的演示控制器驱动它自己的视图，但你也可以覆盖该演示控制器的[presentedView](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIPresentationController_class/index.html#//apple_ref/occ/instm/UIPresentationController/presentedView)方法让动画对象驱动那些视图的所有或某些。
  
在呈现期间，UIKit：
  
1. 调用过渡委托的[presentationControllerForPresentedViewController:presentingViewController:sourceViewController:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewControllerTransitioningDelegate_protocol/index.html#//apple_ref/occ/intfm/UIViewControllerTransitioningDelegate/presentationControllerForPresentedViewController:presentingViewController:sourceViewController:)方法来检索你定制的视图控制器。 
  
2. 为了动画和交互动画对象询问过渡委托（若有的话）。
  
3. 调用你的演示控制器的[presentationTransitionWillBegin](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIPresentationController_class/index.html#//apple_ref/occ/instm/UIPresentationController/presentationTransitionWillBegin)方法。你对这个方法的实现应该添加任何自定义视图给视图层次结构并且给那些视图配置动画。
  
4. 从你的演示控制器中得到[presentedView](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIPresentationController_class/index.html#//apple_ref/occ/instm/UIPresentationController/presentedView)。通过该方法返回的是视图被animator对象就位。通常情况下，此方法返回呈递的视图控制器的根视图。如有需要，你的演示控制器可以用自定义背景视图替换那个视图。如果你指定一个不同的视图，你必须将呈现的视图控制器的根视图嵌入到你的视图层次结构中。
  
5. 执行过渡动画。过渡动画包括了由动画对象和任何你配置的动画创建的一个主题为了运行在主动画的旁边。有关过渡动画的信息，参看[The Transition Animation Sequence](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/CustomizingtheTransitionAnimations.html#//apple_ref/doc/uid/TP40007457-CH16-SW2)。在动画期间，UIKit调用你的演示控制器的[containerViewWillLayoutSubviews](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIPresentationController_class/index.html#//apple_ref/occ/instm/UIPresentationController/containerViewWillLayoutSubviews)和[containerViewDidLayoutSubviews](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIPresentationController_class/index.html#//apple_ref/occ/instm/UIPresentationController/containerViewDidLayoutSubviews)方法以致于你能够调整你的自定义的视图的布局，如有需要。
  
6. 当过渡动画节后时调用[presentationTransitionDidEnd](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIPresentationController_class/index.html#//apple_ref/occ/instm/UIPresentationController/presentationTransitionDidEnd:)方法。
  
在消除期间，UIKit：
  
1. 从当前可见的视图控制器中获得你的自定义的演示控制器。
  
2. 为了动画和交互动画对象询问过渡委托（若有的话）。
  
3. 调用你的演示控制器的[dismissalTransitionWillBegin](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIPresentationController_class/index.html#//apple_ref/occ/instm/UIPresentationController/dismissalTransitionWillBegin)方法。你对于这个方法的实现应该添加自定义视图于视图层次之中，并且配置那些视图的动画。
  
4. 从你的演示控制器中获得已有的[presentedView](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIPresentationController_class/index.html#//apple_ref/occ/instm/UIPresentationController/presentedView)。
  
5. 执行过渡动画。过渡动画包括了由动画对象和任何你配置的动画创建的一个主题为了运行在主动画的旁边。有关过渡动画的信息，参看[The Transition Animation Sequence](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/CustomizingtheTransitionAnimations.html#//apple_ref/doc/uid/TP40007457-CH16-SW2)。在动画期间，UIKit调用你的演示控制器的[containerViewWillLayoutSubviews](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIPresentationController_class/index.html#//apple_ref/occ/instm/UIPresentationController/containerViewWillLayoutSubviews)和[containerViewDidLayoutSubviews](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIPresentationController_class/index.html#//apple_ref/occ/instm/UIPresentationController/containerViewDidLayoutSubviews)方法以致于你能够调整你的自定义的视图的布局，如有需要。
  
6. 当过渡结束时调用[dismissalTransitionDidEnd：](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIPresentationController_class/index.html#//apple_ref/occ/instm/UIPresentationController/dismissalTransitionDidEnd:)方法。
  
在演示过程中，你的演示控制器的[frameOfPresentedViewInContainerView](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIPresentationController_class/index.html#//apple_ref/occ/instm/UIPresentationController/frameOfPresentedViewInContainerView)和presentedView方法可能被调用基础，因此你的实现应该尽可能快的返回。不仅如此，你的presentedView方法的实现应该不去尝试建立视图层次。视图层次应该在方法被调用时已经被配置。
  
  
##创建一个自定义演示控制器