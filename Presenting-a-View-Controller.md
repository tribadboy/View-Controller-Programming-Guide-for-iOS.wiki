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
  
  

  
