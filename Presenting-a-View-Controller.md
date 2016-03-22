#**iOS视图控制器程序设计向导**
## **_展示和过渡_**
## _**呈现一个视图控制器**_

***
有两种方式在屏幕上显示一个视图控制器：在一个容器视图控制器中内嵌它或者呈现它。容器视图控制器提供给应用程序一个基本的导航，但呈现一个视图控制器也是一个重要的导航工具。你使用直接呈现来在当前屏幕的顶部显示一个新的视图控制器。特别地，当你想要实现模式界面时你要呈现一个视图控制器，但你也能使用它们由于其他目的。
  
呈现一个视图控制器的支持在[UIViewController](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/cl/UIViewController)类中并且是对于视图控制器对象可用的。你能从任何其他的视图控制器中呈现任何视图控制器，尽管UIKit可能变更对于不同视图控制器的请求。呈现一个视图控制器创建了一个在源视图控制器（作为正在呈现的视图控制器）和一个将被显示的新的视图控制器（作为已被呈现的）之间的关系。这个关系形成了视图控制器层次的一部分并且在适当位置保存，直到已呈现的视图控制器被解除。
  
  
##演示和过得过程
  
呈现一个视图控制器是一个快捷又简答的方式来驱使一个新内容展示在屏幕上。建立在UIKit中的演示体系让你使用一个内嵌或自定义的动画来显示一个新的视图控制器。内嵌的演示和动画几乎不需要代码因为UIKit处理了所有的工作。你只要尽一点点力创建定制的演示和动画并且使用带着你的视图控制器使用它们。
  
你能以编程方式或使用链接（segues）来启动视图控制器的演示。若果你在设计的时候就知道你的应用程序的导航，链接是启动演示的最简单的方式。对于更多的动态界面、或没有专用的控制来启动链接的情况，使用[UIViewController](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/cl/UIViewController)来呈现你的视图控制器。
  
####呈现风格
  
一个视图控制器的呈现方式决定了其在屏幕上的样貌。UIKit定义了许多标准的呈现方式，每一个都带有特定的形象和意图。您还可以定义自己的自定义呈现样式。当你设计应用程序时，选择的呈现样式，最适合于你正在试图做的东西并且制定常量给你想要呈现的视图控制器的[modalPresentationStyle](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instp/UIViewController/modalPresentationStyle)。
  
####全屏呈现样式
  
全屏呈现样式覆盖整个屏幕，防止与底层内容的交互。在一个水平常规的环境中，只有一个全屏样式完全覆盖底了层内容。其余的部分包括调光视图或透明都允许底层视图控制器的部分显示。在一个水平紧凑的环境中，全屏呈现自动适应UIModalPresentationFullScreen风格，并覆盖了所有的底层内容。
  
图8-1描述了使用[UIModalPresentationFullScreen](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/c/econst/UIModalPresentationFullScreen),[UIModalPresentationPageSheet](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/c/econst/UIModalPresentationPageSheet)和[UIModalPresentationFormSheet](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/c/econst/UIModalPresentationFormSheet)样式在水平常规环境中的样子。在图中，左上方的绿视图控制器呈现了右上方的蓝视图控制器并且每个呈现样式都别如下展示出来。对于一些呈现样式，UIKit在两个视图控制器的内存中间插入一个调光视图。
  
######图8-1 全屏呈现样式
  
![图8-1 全屏呈现样式](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/Art/VCPG_PresentationStyles%20_fig_8-1_2x.png)
  
>要点
  
>当使用UIModalPresentationFullScreen样式呈现一个视图控制器时，UIKit通常在过渡结束后移除了底层视图控制权的视图。你可以阻止对那些视图的移除通过指点UIModalPresentationFullScreen样式替代。你可以使用哪个样式，当被呈现的视图控制器有一些透明区域来让底层内容显示。
  
  
当使用一个全屏的呈现样式时，启动演示的视图控制器必须覆盖整个屏幕。如果正在呈现的视图控制器没有覆盖整个屏幕，UIKit沿视图层次向上查知道它发现一个覆盖了的视图。如果它没有找到一个中间的视图控制器充满屏幕，UIKit使用窗口的根视图控制器。
  
####弹出样式
  
[UIModalPresentationPopover](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/c/econst/UIModalPresentationPopover)样式显示了在一个弹出视图中的视图控制器。弹出适用于显示额外的信息或一个条目清单，关于被关注和被选择的对象。在一个水平常规环境中，弹出视图仅覆盖屏幕的一部分，正如图8-2所示。在一个水平紧凑环境中，弹出默认适应[UIModalPresentationOverFullScreen](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/c/econst/UIModalPresentationOverFullScreen)呈现样式。一个在弹出视图外部的敲击自动解除弹出。
  
######图8-2 弹出呈现样式
  
![图8-2 弹出呈现样式](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/Art/VCPG_popover-style_2x.png)
  
因为弹出在水平紧凑的环境中适应整个屏幕，你通常需要修改你的弹出代码来处理这个自适应。在全屏模式中，你需要一种方式来解除一个已呈现的弹出。你能通过添加一个按钮实现它，内嵌于一个可解除的容器视图控制器的弹出中，或更改它的自适应行为。
  
对于如何配置弹出呈现的提示，参看[Presenting a View Controller in a Popover](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/PresentingaViewController.html#//apple_ref/doc/uid/TP40007457-CH14-SW13)。
  
####当前上下文样式
  
[UIModalPresentationCurrentContext]()样式覆盖了你的窗口中的特定的视图控制器。当使用上下文样式时，你通过设定它的[definesPresentationContext]()属性为YES来指明你想要来覆盖哪一个视图控制器。图8-3阐释了一个当前的上下文呈现，仅覆盖了一个分割视图控制器的子视图控制器。
  
####图8-3 当前上下文呈现样式
  
![图8-3 当前上下文呈现样式](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/Art/VCPG_CurrentContextStyles_2x.png)
  
>要点
  
>当使用UIModalPresentationFulScreen样式呈现一个视图控制器时，UIKit通常移除底层视图控制器的视图在过渡动画结束之后。你能阻止那些视图的移除通过制定UIModalpresentationOverCurrentContext样式替代。你可以当已呈现的视图控制器有透明区域时使用哪个样式，来让底层内容显示。
  
定义了呈现上下文的视图控制器也能够定义过渡动画来使用在呈现的期间。通常情况下，UIKit使用已呈现的视图控制器的[modalTransitionStyle](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instp/UIViewController/modalTransitionStyle)属性的值来驱动屏幕上的视图控制器。如果呈现上下文视图控制器令它的[providesPresentationContextTransitionStyle](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instp/UIViewController/providesPresentationContextTransitionStyle)设置为YES，UIKit使用视图控制器的modalTransitionStyle属性值替代。
  
当在水平紧凑的环境中过渡时，当前上下文样式适应[UIModalPresentationFullScreen](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/c/econst/UIModalPresentationFullScreen)样式。为了改变那个行为，使用自适应的呈现委托来指定一个不同呈现样式或视图控制器。
  
####定制呈现样式
  
[UIModalPresentationCustom](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/c/econst/UIModalPresentationCustom)样式让你使用一个自定义风格来呈现一个视图控制器。创建一个定制样式涉及子类化[UIPresentationController](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIPresentationController_class/index.html#//apple_ref/occ/cl/UIPresentationController)并且使用它的方法来驱动任何的视图于屏幕之上，也设定已呈现的视图控制器的尺寸和位置。呈现的控制器也处理任何由于已呈现的视图控制器的属性改变而造成的自适应行为。
  
有关如何定义一个自定义演示控制器的信息，参看[Creating Custom Presentations](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/DefiningCustomPresentations.html#//apple_ref/doc/uid/TP40007457-CH25-SW1)。 
  
过渡样式
  
过渡样式定义了用来展示一个已呈现的视图控制器的动画类型。对于内嵌的过渡样式，你指定标准过渡样式中的一个盖尔你想要呈现的视图控制器的[modalTransitionStyle]()属性。当你呈现视图控制器时，UIKit创建符合那种样式的动画。例如，图8-4阐释了标准滑动过渡[UIModalTransitionStyleCoverVertical]()如何驱动屏幕上的视图控制器的。视图控制器B从屏幕外启动，向上驱动并且覆盖到视图控制器A的上方。当视图控制器B被解除时，动画逆转以致于B向下滑动来揭示A。
  
######图8-4 一个视图控制器的过渡动画
  
![图8-4 一个视图控制器的过渡动画](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/Art/VCPG_SlideTransition_fig_8-1_2x.png)
  
你能使用一个动画对象和过渡委托来创建一个过渡。动画对象创建了过渡动画来把视图控制器放置在屏幕上。过渡委托提供给那个动画对象UIKit于何合适的时间。有关如何实现一个自定义过渡的信息，请参看[Customizing the Transition Aniamtions](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/CustomizingtheTransitionAnimations.html#//apple_ref/doc/uid/TP40007457-CH16-SW1)。
  
####呈现与展示一个视图控制器
  
[UIViewController](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/cl/UIViewController)类提供了两种方式来显示一个视图控制器：
  
* [showViewController:sender:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instm/UIViewController/showViewController:sender:)和[showDetailViewController:sender:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instm/UIViewController/showDetailViewController:sender:)方法提供了最具适应性和灵活性的方法来显示视图控制器。这些方法让呈现的视图控制器决定如何最好的处理呈现。例如，一个容器视图控制器可以囊括视图控制器作为其子视图控制器替代程序地呈现它。默认行为程序地呈现视图控制器。
  
* [presentViewController:animated:completion:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instm/UIViewController/presentViewController:animated:completion:)方法总是程序地显示视图控制器。调用了那个方法的视图控制器可能最终不会处理呈现但是呈现总是程序性的。这个方法适应水平紧凑环境中的呈现样式。
  
showViewController:和showDetailViewController:sender:方法是首选方式来启动呈现。一个视图控制器能够不用了解任何有关视图控制器层次中的余下部分或层次中视图控制器的位置就调用它们。这些方法也使其很容易在你的应用呈现的不同部分复用这个视图控制器，而不用写条件的代码路径。
  
  
##呈现一个视图控制器
  
有几种方式来启动视图控制器的呈现：
  
* 使用链接来自动呈现视图控制器。链接使用你在Interface Builder中指定的信息来例示和呈现视图控制器。有关如何配置链接的更过信息，参看[Using Segues](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/UsingSegues.html#//apple_ref/doc/uid/TP40007457-CH15-SW1)。
  
* 使用[showViewController:sender:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instm/UIViewController/showViewController:sender:)或[showDetailViewController:sender:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instm/UIViewController/showDetailViewController:sender:)方法来显示视图控制器。在自定义的视图控制器中，你能够改变这些方法的行文成更适用于你的视图控制器的东西。
  
* 调用[presentViewController:animated:completion:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instm/UIViewController/presentViewController:animated:completion:)方法来程序地呈现视图控制器。
  
有关如何使用这些技术解除你已呈现的视图控制器的信息，参看[Dismissing a Presented View Controller](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/PresentingaViewController.html#//apple_ref/doc/uid/TP40007457-CH14-SW10)。
  
####显示视图控制器
  
当使用showViewController:sender:和showDetailViewController:sender:方法时，在屏幕上获取一个新的视图控制器的过程是直接的
  
1. [创建](https://developer.apple.com/library/ios/documentation/General/Conceptual/DevPedia-CocoaCore/ObjectCreation.html#//apple_ref/doc/uid/TP40008195-CH39)你想要的呈现的视图控制器。当你创建视图控制器的时候，你有责任用任何执行它的任务时它需要的数据来启动它。
  
2. 设定新视图控制器的[modalPresentationStyle](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instp/UIViewController/modalPresentationStyle)属性为偏好的呈现样式。这个样式可能不会在最终的呈现中使用。
  
3. 设定视图控制器的[modalTranstionStyle](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instp/UIViewController/modalTransitionStyle)属性为期望的过渡动画样式。这个样式可能不会再最终的动画中使用。
  
4. 调用当前视图控制器的[showViewController:sender:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instm/UIViewController/showViewController:sender:)和[showDetailViewController:sender:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instm/UIViewController/showDetailViewController:sender:)方法。
  
UIKit调用showViewController:sender：和showDetailViewController：sender方法给合适的正在呈现的视图控制器。该视图控制器可以决定如何最好地执行该呈现，并可以改变呈现和过渡样式，如有需要。例如，导航控制器可以将视图控制器压入其导航栈上。
  
有关在显示视图控制器和程序地呈现它们的区别的信息，请参看[Presenting Versus Showing a View Controller](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/PresentingaViewController.html#//apple_ref/doc/uid/TP40007457-CH14-SW4)。
  
####程序地呈现视图控制器
  
当直接呈现视图控制器的时候，你告诉UIKit你想新的视图控制器怎样被显示并且它怎样被驱动到屏幕上。
  
1. [创建](https://developer.apple.com/library/ios/documentation/General/Conceptual/DevPedia-CocoaCore/ObjectCreation.html#//apple_ref/doc/uid/TP40008195-CH39)一个你想要呈现的视图控制器对象。当创建一个视图控制器的时候，你有责任用任何它在执行任务中需要的数据来启动它。
  
2. 设定你的视图控制器的[modalPresentationStyle](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instp/UIViewController/modalPresentationStyle)属性为期望的呈现样式。
  
3. 设定视图控制器的[modalTransitionStyle](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instp/UIViewController/modalTransitionStyle)属性为期望的动画样式。
  
4. 调用当前视图控制器的[presentViewController:animated:completion:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instm/UIViewController/presentViewController:animated:completion:)方法。
  
视图控制器调用presentviewcontroller:animated:completion:方法可能不是一个实际运行的程序演示。呈现样式类型决定了该视图控制器如何被呈现，包括呈现视图控制器所需的特性。例如，一个全屏呈现必须由一个全屏幕视图控制器启动。如果当前呈现的视图控制器是不适合的，UIKit穿过视图控制器层次直到找到一个。在模式地呈现完成之上，UIKit更新[presentingViewController](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instp/UIViewController/presentingViewController)和受影响的视图控制器的[presentedViewController](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instp/UIViewController/presentedViewController)属性。
  
清单8-1展示了如何程序性地呈现一个视图控制器。当用户添加一个新的方案，应用程序提示用户关于被提供给一个导航控制器的方案的基本信息。一个导航控制器被选择，这样就可以有一个标准的地方放一个“Cancel”和“done”按钮。使用导航控制器还可以在未来更容易地扩展新方案界面。你所要做的就是在导航堆上压入新视图控制器。  
