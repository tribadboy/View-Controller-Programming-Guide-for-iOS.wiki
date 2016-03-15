#**iOS视图控制器程序设计向导**
## **_概述_**
## _**视图控制器的层次**_
***
您的应用程序的视图控制器之间的关系定义了每个视图控制器所需的行为。UIKit希望你以规定的方式使用视图控制器。保持正确的视图控制器间的关系，以确保当视图控制器需要被纠正错误之时，行为将自动执行。如果你违反了规定的策略和描述的关系，你的程序的某个部分将如期一样停止工作。
  
###根视图控制器
  
根视图控制器是视图控制器层次结构的锚。每一个窗口都恰好有一个根视图控制器，该控制器的内容填充该窗口。根视图控制器定义用户看到的初始内容。图2-1所示的根视图控制器和窗口之间的关系。因为窗口本身没有可见的内容，而视图控制器的视图提供所有的内容。
  
######图2-1 根视图控制器
![根视图控制器](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/Art/VCPG-root-view-controller_2-1_2x.png)
  
根视图控制器是可以从UIWindow对象的[rootViewController](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIWindow_Class/index.html#//apple_ref/occ/instp/UIWindow/rootViewController)属性访问的。当你使用storyboard来配置你的视图控制器的时候，UIKit在启动之时设置了该属性的值。为了你编程时创建的窗口，你必须设定自己的根视图控制器。
  
###容器视图控制器
  
容器视图控制器让您从易管理、可重用的部分中聚集复杂的接口。一个容器视图控制器混合了一个或多个子视图控制器的内容，伴随着可选的自定义视图来创建它的最终接口。例如，一个`UINavigationController`对象显示了一个子视图控制器的内容，并带有导航栏和可选的工具栏，这是由导航控制器管理的。UIKit包括几个容器视图控制器，有[UINavigationController](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UINavigationController_Class/index.html#//apple_ref/occ/cl/UINavigationController)、[UISplitViewController](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UISplitViewController_class/index.html#//apple_ref/occ/cl/UISplitViewController)和[UIPageViewController](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIPageViewControllerClassReferenceClassRef/index.html#//apple_ref/occ/cl/UIPageViewController)。
  
一个容器视图控制器的视图总是填充给定的空间。容器视图控制器通常作为根视图控制器安装在窗口之中（如图2-2所示），但他们也可以程序地出现或作为子或其他容器被安装。容器负责恰当地配置其子视图。在图中，容器中把两个子视图并排在一边。虽然它取决于容器接口，但子视图控制器对于容器和任何其他兄弟视图控制器的内容知之甚少。
  
######图2-2 容器作为根视图控制器
![容器作为根视图控制器](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/Art/VCPG-container-acting-as-root-view-controller_2-2_2x.png)
  
因为一个容器视图控制器管理其子视图控制器，UIKit定义你如何在自定义的容器中建立那些子视图控制器的规则。有关如何创建自定义容器视图控制器的详细信息，请参看[实现一个容器视图控制器](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/ImplementingaContainerViewController.html#//apple_ref/doc/uid/TP40007457-CH11-SW1)。
   
###呈现视图控制器
  
呈现一个视图控制器将新的内容替换当前视图控制器的内容，这通常隐藏之前视图控制器的内容。呈现通常被用来有模式地显示一个新内容。例如，您可能会呈现一个视图控制器来收集用户的输入。你也可以将它们作为一个通用的应用程序接口的构建模块。
  
当你呈现一个视图控制器的时候，UIKit在之前呈现的视图控制器和现在正在呈现的视图控制器间创造了一个关系，如图2-3所示。（也有一个反向关系从之前呈现的视图控制器返回到它现在呈现的视图控制器）。这些关系构成了视图控制器层次结构的一部分，并且是在运行时定位其他视图控制器的一种方式。
  
######图2-3 呈现视图控制器
![图2-3 呈现视图控制器](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/Art/VCPG-presented-view-controllers_2-3_2x.png)
  
当涉及到容器视图控制器时，UIKit可能修改呈现链来简化你所写的代码。不同的呈现方式对于他们如何出现在屏幕上有不同的规则。例如，一个是全屏显示总是覆盖整个屏幕。当你呈现一个视图控制器时，UIKit为了呈现而寻找一个可以提供合适环境的视图控制器。在许多情况下，UIKit选择最近的容器视图控制器，但它也可能选择窗口的根视图控制器。在某些情况下，你也可以告诉UIKit哪个视图控制器定义了呈现的环境并且应处理这次呈现。
  
图2-4显示了为什么容器通常为呈现而提供环境。在进行全屏幕演示时，新视图控制器需要覆盖整个屏幕。容器决定是否处理该呈现，而不是要求子视图控制器去了解其容器的范围。因为例如覆盖整个屏幕的导航控制器，它作为呈现视图控制器并启动这次演示。
  
######图2-4 容器和已呈现的视图控制器
![图2-4 容器和已呈现的视图控制器](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/Art/VCPG-container-and-presented-view-controller_2-4_2x.png)
  
有关呈现的更多信息，请参看呈现和过渡过程（[The Presentation and Transition Process](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/PresentingaViewController.html#//apple_ref/doc/uid/TP40007457-CH14-SW7)）。
  
<br>
[<div align="right">上一篇：视图控制器的角色</div>](https://github.com/tribadboy/View-Controller-Programming-Guide-for-iOS/wiki/The-Role-of-View-Controllers)
[<div align="right">下一篇：设计提示       </div>](https://github.com/tribadboy/View-Controller-Programming-Guide-for-iOS/wiki/The-View-Controller-Hierarchy)