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
  
#### 上下文过渡对象
  
过渡动画开始之前，UIKit创建一个过渡上下文对象并用有关如何执行动画的信息填充它。上下文过渡对象是代码中的一个重要组成部分。它实现了UIViewControllerContextTransitioning协议并存储涉及过渡的视图和视图控制器的引用。它还存储有关如何执行该过渡的信息，包括动画是否可交互。你的动画对象需要这些信息来制定并执行实际的动画。
  
>重点
  
>在设置自定义动画时，总是使用上下文过渡对象中的对象和数据而不是你自己管理的缓存信息。过渡可以发生在各种条件下，其中一些可能改变动画的参数。上下文过渡对象是保证了正确的信息你用来执行动画，而你的缓存信息可能通过你的动画的方法被调用时候变成旧的。
  
图10-2显示上下文过渡对象如何与其他对象相互。你的动画对象在其[animateTransition：](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewControllerAnimatedTransitioning_Protocol/index.html#//apple_ref/occ/intfm/UIViewControllerAnimatedTransitioning/animateTransition:)方法中接收对象。你创建的动画应该在容器视图中放置。例如，当呈现一个视图控制器时，将其作为容器视图的子视图加入。容器视图可能是窗口或有规则的视图，但它始终被配置来运行您的动画。
  
######图10-2 上下文过渡对象
  
![图10-2 上下文过渡对象](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/Art/VCPG_transitioning-context-object_10-2_2x.png)
  
有关上下文过渡对象的更多信息，请参看[UIViewControllerContextTransitioning Protocol Reference](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewControllerContextTransitioning_protocol/index.html#//apple_ref/doc/uid/TP40013057)。
  
####过渡协调器
  
无论是内置的过渡还是自定义的过渡，UIKit创建一个过渡协调器对象来方便任何你可能需要只执行的额外的动画。除了从一个视图控制器的演示和解除中，过渡可能会出现当一个界面旋转时或当视图控制器的框架变化时。所有这些过渡都代表视图层次结构的改变。过渡协调器是一种跟踪这些变化并同时显示你的内容的方式。当访问过渡协调器的时候，在受影响的视图控制器的[transitionCoordinator](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instm/UIViewController/transitionCoordinator)属性中获取对象。过渡协调器只存在于过渡期。
  
图10-3显示了过渡协调器对于演示涉及的视图控制器的关系。使用过渡协调器来获取有关过渡的信息，并同时注册您想执行的动画块作为过渡动画。过渡协调器对象遵守[UIViewControllerTransitionCoordinatorContext](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewControllerTransitionCoordinatorContext_Protocol/index.html#//apple_ref/occ/intf/UIViewControllerTransitionCoordinatorContext)协议，它提供了时间信息、关于动画的当前状态的信息，以及过渡中涉及的视图和视图控制器。当您的动画块被执行时，它们同样接收具有相同信息的上下文对象。
    
######图10-3 过渡调节器对象
  
![图10-3 过渡调节器对象](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/Art/VCPG_transition-coordinator-objects_10-3_2x.png)
  
有关过渡调节器对象的更过信息，请参看[UIViewControllerTransitionCoordinator Protocol Reference](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewControllerTransitionCoordinator_Protocol/index.html#//apple_ref/doc/uid/TP40013295)。有关你能用来配置你的动画的关联信息的更多内容，请参看[UIViewControllerTransitionCoordinatorContext Protocol Reference](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewControllerTransitionCoordinatorContext_Protocol/index.html#//apple_ref/doc/uid/TP40013294)。
  
####使用定制动画来呈现一个视图控制器
  
为了使用定制动画来呈现一个视图控制器，在你的已存在的视图控制器的行为方法中做下述事情：
  
1. 创建你想要呈现的视图控制器。
   
2. 创建你的自定义过渡委托对象，并且指定给它视图控制器的[transitioningDelegate](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instp/UIViewController/transitioningDelegate)属性。你的过渡委托的方法应该创建并返回你的自定义的动画对象当被询问之时。
  
3. 调用[presentViewController:animated:completion:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instm/UIViewController/presentViewController:animated:completion:)方法来呈现视图控制器。
  
当你调用presentViewController:animated:completion:方法时，UIKit开始了演示的过程。演示在下一个运行循环中开始并且持续直到你的自定义的动画调用了[completeTransition:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewControllerContextTransitioning_protocol/index.html#//apple_ref/occ/intfm/UIViewControllerContextTransitioning/completeTransition:)方法。交互式过渡允许你在过渡正在执行时处理触摸事件，但非交互式过渡运行在动画对象指定的阶段。
  

  
##实现过渡委托
  
过渡委托的目的是创建并返回你的定制对象。清单10-1展示了你的过度方法的实现可以如何简单。这个例子创建并返回了一个定制动画对象。大多数实际的工作由动画对象本身处理。
  
######清单10-1 创建一个动画对象
  
    - (id<UIViewControllerAnimatedTransitioning>)
        animationControllerForPresentedController:(UIViewController *)presented
                             presentingController:(UIViewController *)presenting
                                 sourceController:(UIViewController *)source {
        MyAnimator* animator = [[MyAnimator alloc] init];
        return animator;
    }
  
你的过渡委托的其他方法可以和前面的清单列出的那个一样简单。你也可以并入自定义的逻辑来返回不同的基于您应用程序当前状态的动画对象。关于过渡委托方法的更多信息，参见[UIViewControllerTransitioningDelegate Protocol Reference](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewControllerTransitioningDelegate_protocol/index.html#//apple_ref/doc/uid/TP40013060)。
  
  
##实现你的动画对象
  
一个动画对象是任何采用UIViewControllerAnimatedTransitioning协议的对象。一个动画对象创建了可以在一段固定时间执行的动画。一个动画对象的关键是它的[animateTransition：](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewControllerAnimatedTransitioning_Protocol/index.html#//apple_ref/occ/intfm/UIViewControllerAnimatedTransitioning/animateTransition:)方法，您可以用它来创建实际的动画。动画过程大致分为以下几个部分：
  
1. 获得动画参数。
  
2. 使用内核动画或[UIView](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIView_Class/index.html#//apple_ref/occ/cl/UIView)动画方法来创建动画。
  
3. 清理并完成过渡。
  
####获得动画参数
  
当执行你的动画的时候，传递的上下文过渡对象给你的animateTransition：方法包含了使用的数据。永远不要使用自己的缓存信息或从你的视图控制器中获取的信息，当你可以从上下文过渡对象中获得更多的最新信息时。呈现并解除视图控制器有时涉及了视图控制器外的对象。例如，自定义演示控制器可以添加背景视图作为演示的一部分。上下文过渡对象需要额外的视图和对象进行考虑，并为你提供动画的正确视图。
  
* 调用[viewControllerForkey：](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewControllerContextTransitioning_protocol/index.html#//apple_ref/occ/intfm/UIViewControllerContextTransitioning/viewControllerForKey:)方法两次来获得在过渡中参与的“from”和“to”视图控制器。永远不要假设你知道哪个视图控制器参加了过渡。UIKit会改变视图控制器当适应了一个新的特征环境或响应来自应用程序的请求时。
  
* 调用[containerView](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewControllerContextTransitioning_protocol/index.html#//apple_ref/occ/intfm/UIViewControllerContextTransitioning/containerView)方法来获得动画的父视图。把所有关键子视图添加到此视图之中。例如，在演示过程中，添加已呈现的视图控制器的视图到这个视图中。
   
* 调用[viewForkey：](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewControllerContextTransitioning_protocol/index.html#//apple_ref/occ/intfm/UIViewControllerContextTransitioning/viewForKey:)方法来获得被添加或被移除的视图。视图控制器的视图在一个过渡过程中可能不会是唯一被添加或删除的。一个演示控制器可以将视图插入到必须被添加或删除的层次结构中。viewForkey：方法返回根视图，它包含一切您添加或删除所需要的内容。
  
* 调用[finalFrameForController:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewControllerContextTransitioning_protocol/index.html#//apple_ref/occ/intfm/UIViewControllerContextTransitioning/finalFrameForViewController:)方法来获得最终的矩形框架，为了正在被添加或删除的视图。
  
上下文过渡对象使用“from”和“to”的名称来识别在过渡中设计的视图控制器、视图和矩形框架。“from“视图控制器总是一个在过渡的开始阶段视图出现在屏幕上的视图控制器，“to“视图控制器是一个在过渡结束时视图将变为可见的视图控制器。正如你在图10-4所见的，“from”和“to”视图控制器在演示和解除之间交换了位置。
  
######图10-4 from和to对象
  
![图10-4 from和to对象](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/Art/VCPG_from-and-to-objects_10-4_2x.png)
  
交换值使其很容易写一个单独的动画，既可以处理演示又可以处理解除。当你设计你的动画时，所有你不得不做的囊括一个属性来了解是否它正在驱动一个演示或解除。在这两点间唯一需要的不同便是下述：
  
* 对于一个演示，添加一个“to”视图到容器视图层次中。
* 对于一个解除，移除一个“from”视图从容器视图层次中。
  
#### 创建过渡动画
  
在一个典型的演示中，属于已呈现的视图控制器的视图被置于一个地方。其他视图可能被驱使作为你的演示的一部分，但你的动画的主要目标始终是视图被添加到视图层次中。
  
当驱动一个主视图时，你配置你的动画这个基本动作都是一样的。你获取你需要的对象和数据从上下文过渡对象中，并且使用这些信息来建立你的真实动画。
  
演示动画：
  
* 使用[viewControllerForKey:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewControllerContextTransitioning_protocol/index.html#//apple_ref/occ/intfm/UIViewControllerContextTransitioning/viewControllerForKey:)和[viewForKey:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewControllerContextTransitioning_protocol/index.html#//apple_ref/occ/intfm/UIViewControllerContextTransitioning/viewForKey:)方法来检索在过渡中涉及的视图控制器和视图。
  
* 设定“to”视图的起始位置。以及把任何其他属性设定为它们的起始值。
  
* 从上下文过渡视图的[finalFrameForViewController:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewControllerContextTransitioning_protocol/index.html#//apple_ref/occ/intfm/UIViewControllerContextTransitioning/finalFrameForViewController:)方法中获得“to”视图的结束位置。
  
* 把“to”视图作为容器视图的子视图。
  
* 创建动画。在你的动画块中，驱动“to”视图到容器视图的最终位置。以及设定任何其他属性作为它们的最终值。在完成块中，调用[completeTransition:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewControllerContextTransitioning_protocol/index.html#//apple_ref/occ/intfm/UIViewControllerContextTransitioning/completeTransition:)方法，并且执行任何其他的清理。
  
* 解除动画：使用[viewControllerForKey:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewControllerContextTransitioning_protocol/index.html#//apple_ref/occ/intfm/UIViewControllerContextTransitioning/viewControllerForKey:)方法和[viewForKey:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewControllerContextTransitioning_protocol/index.html#//apple_ref/occ/intfm/UIViewControllerContextTransitioning/viewForKey:)方法来检索过渡中涉及的视图控制器和视图。计算“from”视图的结束位置。这个视图属于已经呈现的视图控制器（正在被解除）。添加”to“视图作为容器视图的子视图。在演示期间，当过渡完成时，属于正在呈现的视图控制器的视图被移除。结果为，你必须把那个视图添加回容器在一个解除操作的过程中。创建动画。在你的动画块中，驱动“from”视图到它在容器视图中的最终位置。以及设定任何其他属性作为它们的最终值。在完成块中，从你的视图层次中移除“from”视图并且调用[completeTransition:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewControllerContextTransitioning_protocol/index.html#//apple_ref/occ/intfm/UIViewControllerContextTransitioning/completeTransition:)方法。如有需要，执行任何其他的清理。
  
<br>
图10-5显示自定义演示和解除过渡，成对角线地驱动它的视图。在演示过程中，已呈现的视图开始在画面外并且从对角线向左上驱动，直到它是可见的。在解除期间，视图掉转它的方向，向右下驱动直到屏幕再次离开屏幕。
  
######图10-5 一个定制的演示和解除
![图10-5 一个定制的演示解除](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/Art/VCPG_custom-presentation-and-dismissal_10-5_2x.png)
  
清单10-2显示你将如何实现图10-5所示的过渡。在检索到动画需要的对象后，[animateTransition：](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewControllerAnimatedTransitioning_Protocol/index.html#//apple_ref/occ/intfm/UIViewControllerAnimatedTransitioning/animateTransition:)方法计算受影响的视图的框架矩形。在演示过程中，已呈现的视图通过toView变量表示。在解除过程中，被解除的视图是由fromView变量表示。presenting属性是动画对象的自定义属性，过渡委托当它创建动画时设定其为一个合适的值。
  
######清单10-2 实现一个对角线演示和解除的动画
  
    - (void)animateTransition:(id<UIViewControllerContextTransitioning>)transitionContext {
        // Get the set of relevant objects.
        UIView *containerView = [transitionContext containerView];
        UIViewController *fromVC = [transitionContext
                viewControllerForKey:UITransitionContextFromViewControllerKey];
        UIViewController *toVC   = [transitionContext
                viewControllerForKey:UITransitionContextToViewControllerKey];
     
        UIView *toView = [transitionContext viewForKey:UITransitionContextToViewKey];
        UIView *fromView = [transitionContext viewForKey:UITransitionContextFromViewKey];
     
        // Set up some variables for the animation.
        CGRect containerFrame = containerView.frame;
        CGRect toViewStartFrame = [transitionContext initialFrameForViewController:toVC];
        CGRect toViewFinalFrame = [transitionContext finalFrameForViewController:toVC];
        CGRect fromViewFinalFrame = [transitionContext finalFrameForViewController:fromVC];
     
        // Set up the animation parameters.
        if (self.presenting) {
            // Modify the frame of the presented view so that it starts
            // offscreen at the lower-right corner of the container.
            toViewStartFrame.origin.x = containerFrame.size.width;
            toViewStartFrame.origin.y = containerFrame.size.height;
        }
        else {
            // Modify the frame of the dismissed view so it ends in
            // the lower-right corner of the container view.
            fromViewFinalFrame = CGRectMake(containerFrame.size.width,
                                          containerFrame.size.height,
                                          toView.frame.size.width,
                                          toView.frame.size.height);
        }
     
        // Always add the "to" view to the container.
        // And it doesn't hurt to set its start frame.
        [containerView addSubview:toView];
        toView.frame = toViewStartFrame;
     
        // Animate using the animator's own duration value.
        [UIView animateWithDuration:[self transitionDuration:transitionContext]
                         animations:^{
                             if (self.presenting) {
                                 // Move the presented view into position.
                                 [toView setFrame:toViewFinalFrame];
                             }
                             else {
                                 // Move the dismissed view offscreen.
                                 [fromView setFrame:fromViewFinalFrame];
                             }
                          }
                         completion:^(BOOL finished){
                             BOOL success = ![transitionContext transitionWasCancelled];
     
                            // After a failed presentation or successful dismissal, remove the view.
                             if ((self.presenting && !success) || (!self.presenting && success)) {
                                 [toView removeFromSuperview];
                             }
                       
                             // Notify UIKit that the transition has finished
                            [transitionContext completeTransition:success];
                      }];
 
    }

  
##动画后清理
  
在过渡动画的结束后，你调用[completeTransition:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewControllerContextTransitioning_protocol/index.html#//apple_ref/occ/intfm/UIViewControllerContextTransitioning/completeTransition:)方法是很重要的。调用那个方法调告诉UIKit，过渡完成，用户可以开始使用已呈现的视图控制器。方法调用也引发一连串的其他完成例程，包括一个从[presentViewController:animated:completion:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instm/UIViewController/presentViewController:animated:completion:)方法中来到和动画对象自己的[animationEnded：](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewControllerAnimatedTransitioning_Protocol/index.html#//apple_ref/occ/intfm/UIViewControllerAnimatedTransitioning/animationEnded:)方法。调用completeTransition:方法的最好地方便是你的动画块的完成处理器中。
  
因为过渡可以取消，你应该使用上下文过渡对象的[transitionWasCancelled](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewControllerContextTransitioning_protocol/index.html#//apple_ref/occ/intfm/UIViewControllerContextTransitioning/transitionWasCancelled)方法的返回值来确定需要什么清理。当演示被取消时，你的动画必须撤消操作在视图层次结构上的任何修改。一个成功的解除需要类似的操作。
  
##给你的过渡添加交互性
  
让你的动画可交互的最简单的方法是使用一个[UIPercentDrivenInteractiveTransition](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIPercentDrivenInteractiveTransition_class/index.html#//apple_ref/occ/cl/UIPercentDrivenInteractiveTransition)对象。一个UIPercentDrivenInteractiveTransition对象与您现有的动画对象共同工作来控制动画的时间。它使用的是你提供的已完成的百分比值。所有你所要做的是建立事件处理代码来计算那个完成百分比值并且随着每个新事件到来更新它。
  
你可以使用一个UIPercentDrivenInteractiveTransition类或无需子类化。如果你子类化，使用你的子类的初始化方法（或startInteractiveTransition：方法）来进行一次性的你的事件处理代码的设置。在那之后，使用自定义的事件处理代码来计算新的完成百分比值并调用updateInteractiveTransition：方法。当代码确定过渡应完成时，调用finishIteractiveTransition方法。
  
清单10-3显示了一个UIPrecentDrivenInteractiveTransition子类的startInteractiveTransition方法的自定义实现。这种方法建立了一个平移手势识别来跟踪触摸事件并安装手势识别器在动画的容器视图中。这也给为以后的使用给上下文过渡提供了参考。
  
######清单10-3 配置一个百分比驱动的可交互动画
  
    - (void)startInteractiveTransition:(id<UIViewControllerContextTransitioning>)transitionContext {
       // Always call super first.
       [super startInteractiveTransition:transitionContext];
     
        // Save the transition context for future reference.
       self.contextData = transitionContext;
     
       // Create a pan gesture recognizer to monitor events.
       self.panGesture = [[UIPanGestureRecognizer alloc]
                            initWithTarget:self action:@selector(handleSwipeUpdate:)];
       self.panGesture.maximumNumberOfTouches = 1;
     
       // Add the gesture recognizer to the container view.
       UIView* container = [transitionContext containerView];
       [container addGestureRecognizer:self.panGesture];
    }
  
一个手势识别器给每个到来的事件调用了它的操作方法。你的动作方法的实现可以使用手势识别器的状态信息来决定的是否手势成功、失败或仍在进行。同时，你可以使用最新的触摸事件信息来为这个手势计算一个新的百分比值。
  
清单10-4显示了清单10-3配置的平移手势识别器调用的方法。当新的事件到达时，该方法利用垂直行进距离来计算动画的完成率。当手势结束时，该方法完成了过渡。
  
######清单10-4 使用事件来更新动画的进度
  
    -(void)handleSwipeUpdate:(UIGestureRecognizer *)gestureRecognizer {
        UIView* container = [self.contextData containerView];
     
        if (gestureRecognizer.state == UIGestureRecognizerStateBegan) {
            // Reset the translation value at the beginning of the gesture.
            [self.panGesture setTranslation:CGPointMake(0, 0) inView:container];
        }
        else if (gestureRecognizer.state == UIGestureRecognizerStateChanged) {
            // Get the current translation value.
            CGPoint translation = [self.panGesture translationInView:container];
     
            // Compute how far the gesture has travelled vertically,
            //  relative to the height of the container view.
            CGFloat percentage = fabs(translation.y / CGRectGetHeight(container.bounds));
     
            // Use the translation value to update the interactive animator.
            [self updateInteractiveTransition:percentage];
        }
        else if (gestureRecognizer.state >= UIGestureRecognizerStateEnded) {
            // Finish the transition and remove the gesture recognizer.
            [self finishInteractiveTransition];
            [[self.contextData containerView] removeGestureRecognizer:self.panGesture];
        }
    }
  
>重点
  
>计算的值表示整个长度动画的完成百分比。对于交互式动画，你可能要避免动画的非线性效应，如初始速度、阻尼值和非线性完成曲线。这样的效果往往会将事件的接触位置与任何潜在视图的运动分离。
  
  
##创建运行在过渡旁的动画
  
在一个过渡中所涉及的视图控制器可以在任何演示或过渡动画的顶部执行额外的动画。例如，一个呈现的视图控制器可以驱动自己的视图层次在过渡过程中，并添加运动效果或其他视觉反馈当过渡发生时。任何对象都可以创建动画，只要是能够访问已呈现或正在呈现的视图控制器的[transitionCoordinator](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instm/UIViewController/transitionCoordinator)属性。过渡协调器只存在于一个正在进行的过渡中。
  
为了创建动画，调用过渡协调器的[animateAlongsideTransition:comletion:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewControllerTransitionCoordinator_Protocol/index.html#//apple_ref/occ/intfm/UIViewControllerTransitionCoordinator/animateAlongsideTransition:completion:)或[animateAlongsideTransitionInView:animation:completion:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewControllerTransitionCoordinator_Protocol/index.html#//apple_ref/occ/intfm/UIViewControllerTransitionCoordinator/animateAlongsideTransitionInView:animation:completion:)方法。你提供的块被存储直到过渡开始，那时它们伴随过渡动画的剩余部分被执行。
  
  
##给你的动画使用演示控制器
  
对于自定义演示，您可以提供您自己的演示控制器，以给所呈现的视图控制器一个自定义外观。演示控制器管理任何其视图控制器和其内容分离的自定义浏览器。例如，放置在视图控制器视图后面的调光视图将由一个演示控制器管理。事实上，它不管理一个特定的视图控制器的视图意味着你可以使用相同的演示控制器与任何在您的应用程序上的视图控制器。
  
你提供了一个自定义演示控制器从已呈现的视图控制器的过渡委托之中。（视图控制器的[modalTransitionStyle](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instp/UIViewController/modalTransitionStyle)属性必须[UIModalPresentationCustom](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/c/econst/UIModalPresentationCustom)。）演示控制器与任何动画对象并行操作。随之动画对象驱动视图控制器的视图就位，演示控制器驱动任何额外的视图就位。在一个过渡的结束时，演示控制器有一个机会来执行任何最终对视图层次结构的调整。
  
有关如何创建一个自定义演示控制器的信息，请参看[Creating Custom Presentations](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/DefiningCustomPresentations.html#//apple_ref/doc/uid/TP40007457-CH25-SW1)。

<br>
[<div align="right">上一篇：使用延续符    </div>](https://github.com/tribadboy/View-Controller-Programming-Guide-for-iOS/wiki/Using-Segues)
[<div align="right">下一篇：创建自定义展示</div>](https://github.com/tribadboy/View-Controller-Programming-Guide-for-iOS/wiki/Creating-Custom-Presentations)
  

  

  

  