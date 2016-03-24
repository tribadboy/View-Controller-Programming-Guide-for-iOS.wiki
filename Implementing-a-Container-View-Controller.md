#**iOS视图控制器程序设计向导**
## **_视图控制器定义_**
## _**实现一个容器视图控制器**_

***
容器视图控制器是将多个视图控制器的内容组合成一个单独的用户界面的一种方法。容器视图控制器最常被用来促进导航和创建基于现有内容新用户界面类型。容器视图控制器在UIKit中的例子包括UINavigationController、UITabBarController和所UISplitViewController，所有的这些都在你的用户界面的不同部分之间促进了导航。
　　
　　
##设计自定义容器视图控制器
  
几乎每个方式，容器视图控制器都像其他内容视图控制器，它管理着根视图和一些内容。不同的是，一个容器视图控制器从其他视图控制器中获取其内容的一部分。它获得的内容受限于其他视图控制器的视图，它嵌入在自己的视图层次结构内部。容器视图控制器设置了任何嵌入视图的大小和位置，但原始视图控制器仍然管理这些视图中的内容。
  
在设计您自己的容器视图控制器时，请始终了解容器和容器视图控制器之间的关系。该视图控制器的关系可以帮助通知其内容应该怎样出现在屏幕上以及你的容器怎样在内部管理它们。在设计过程中，问自己以下问题：
  
* 容器的角色是什么以及它的孩子扮演什么角色？
  
* 多少孩子被同时显示？
  
* 在兄弟视图控制器间的关系（如果有的话）是什么？
  
* 子视图控制器怎样从容器中被添加或移除？
  
* 孩子的尺寸和位置能改变么？在什么情况下那些改变会发生？
  
* 容器提供任何它自己的装饰性的或导航相关的视图么？
  
* 在容器和它的孩子之间需要何种通信？容器需要报告特定的事件给它的孩子除了被[UIViewController](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/cl/UIViewController)类定义的标准事件么？
  
* 容器的外貌能被以不同方式配置么？如果可以，如何做？
  
一个容器视图控制器的实现相对简单，在你已经定义了各种对象的角色之后。UIKit唯一的要求是你建立一个正式的亲子关系在容器视图控制器和任何子视图控制器之间。父子关系确保孩子得到任何相关的系统信息。除了这些，大部分的实际工作发生在被包含的视图的布局和管理期间，这对于每个容器都是不同的。您可以将视图放置在容器的内容区域的任何位置，并且依大小排列那些视图，无论你怎样想。您还可以添加自定义视图到视图层次结构中来提供装饰或在导航中提供帮助。
  

###例子：导航控制器
  
[UIavigationcontroller](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UINavigationController_Class/index.html#//apple_ref/occ/cl/UINavigationController)对象支持导航通过分层数据集。一个导航界面每次呈现一个子视图控制器。界面顶部的导航栏显示数据层次中的当前位置，并显示了一个返回按钮来返回一级。在数据层次中导航被留给视图控制器并且会涉及表格或按钮的使用。
  
视图控制器之间的导航是由导航控制器和它的孩子共同管理的。当用户与一个子视图控制器的按钮或表格行进行交互时，子视图控制器请求导航控制器将一个新的视图控制器推到视图中。子视图控制器处理新视图控制器的内容的配置，但导航控制器管理过渡动画。导航控制器还管理导航栏，其中显示一个返回按钮为了解除顶层视图控制器。
  
图5-1显示了一个导航控制器和它的视图的结构。大多数内容域被最上层的子视图控制器填充并且仅有一小部分被导航栏占用。
  
######图5-1 导航界面的结构
  
![图5-1 导航界面的结构](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/Art/VCPG_structure-of-navigation-interface_5-1_2x.png)
  
在紧凑和常规两种环境中，一个导航控制器一次仅显示一个子视图控制器。导航控制器调整它的子视图的大小来填充可用空间。
  
###例子：分割视图控制器
  
[UISplitViewController](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UISplitViewController_class/index.html#//apple_ref/occ/cl/UISplitViewController)对象显示两个视图控制器的内容在以细节为主的安排下。在这样的安排下，一个控制器的内容（master）决定了什么内容被其他的视图控制器显示。这两个视图控制器的可见性被配置，但也被当前的环境所控制。在水平常规的环境中，分割视图控制器并排显示了这两个视图控制器或者它能隐藏master并且若有需要再显示它。在一个紧凑的环境中，分割视图控制器一次仅显示一个视图控制器。
  
图5-2显示了在水平常规的环境中一个分割视图界面和它的视图的结构。分割视图控制器它自己默认仅有一个容器视图。在这个例子中，两个子视图被并排显示。子视图的尺寸是可配置的，主（master）视图的可见性也是如此。
  
######图5-2 一个分割视图界面
  
![图5-2 一个分割视图界面](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/Art/VCPG-split-view-inerface_5-2_2x.png)
  
  
##在Interface Builder中配置一个容器
  
为了在设计时创建一个父子容器关系，添加一个容器视图对象到你的故事板场景中，正如图5-3所示。一个容器视图对象是一个占位符对象，表示了一个子视图控制器的内容。使用那个视图来排列和放置与其他容器内的视图相关的子视图控制器的根视图。
  
######图5-3 在Interface Builder中添加一个容器视图
  
![图5-3 在Interface Builder中添加一个容器视图](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/Art/container_view_embed_2x.png)
  
当你加载一个带有一个或多个容器视图的视图控制器时，Interface Builder也与那些视图相关的子视图控制器。子视图控制器必须与父视图控制器同时被实例化，以便于合适的父子关系能够被创建。
  
如果没有使用Interface Builder来建立你的父子容器关系，你必须通过添加每一个子视图控制器到容器视图控制器中来程序性地创建那些关系，正如[Addint a Child View Controller to Your Content](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/ImplementingaContainerViewController.html#//apple_ref/doc/uid/TP40007457-CH11-SW13)所描述的那样。
  
  
##实现一个自定义容器视图控制器
  
为了实现一个容器视图控制器，你必须建立在你的视图控制器和其子视图控制器之间的关系。建立这些父子关系是必须的在你尝试管理任何子视图控制器的视图之前。这么做来让UIKit知道你的视图控制器正在管理子视图控制器的尺寸和位置。你能够在Interface Builder中创建这些关系或者程序性地创建它们。当程序性地创建父子关系时，你明确地添加或移除子视图控制器作为你的视图控制器结构的一部分。
  
####添加一个视图控制器到你的内容之中
  
为了把子视图控制器程序地并入你的内容之中，创建一个父子关系在相关的视图控制器之间通过做一下事情：
  
1. 调用你的视图控制器的{addChildViewController](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instm/UIViewController/addChildViewController:)方法。这个方法告诉UIKit你的容器视图控制器正在管理子视图控制器的视图。
  
2. 把子视图控制器的根视图添加到你的容器的视图层次之中。总要记得设定子视图控制器框架的尺寸和位置作为这个过程的一部分。
  
3. 添加任何用来管理子视图控制器的根视图的尺寸和位置的约束。
  
4. 调用子视图控制器的[didMoveToParentViewController:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instm/UIViewController/didMoveToParentViewController:)方法。
  
清单5-1展示了一个容器是如何将一个子视图控制器嵌入到它的容器之中的。在嵌入了父子关系之后，容器设定它的子视图控制器的框架，并且把子视图控制器的视图添加到它自己的视图层次之中。设定子视图控制器的视图框架尺寸是非常重要的，并且保证了视图在你的容器之中正确地显示。在添加视图之后，容器调用子视图控制器的didMoveToParentViewController:方法来给子视图控制器一个机会响应视图所有关系中的变化。
  
######清单5-1 添加子视图控制器于一个容器之中
    
    - (void) displayContentController: (UIViewController*) content {
    [self addChildViewController:content];
    content.view.frame = [self frameForContentController];
    [self.view addSubview:self.currentClientView];
    [content didMoveToParentViewController:self];
    }
  

在前面的例子中，注意你只能调用子视图控制器的didMoveToParentViewController:方法。这是因为addChildViewController:方法为你调用了子视图控制器的willMoveToParentViewController:方法。你必须亲自调用didMoveToParentViewController:方法的原因，是方法不能被调用直到你把子视图控制器的视图嵌入到你的容器的视图层次之后。
  
当使用Auto Layout时，在把子视图控制器添加到容器的视图层次之后，设定约束于容器和子视图控制器之间。你的约束应该仅影响子视图控制器的根视图的尺寸和位置。不要改变根视图或任何其他在子视图控制器的视图层次中的视图的内容。
  
####移除一个子视图控制器
  
为了从你的内容中移除一个子视图控制器,在视图控制器间移除父子关系通过做以下事情：
  
1. 用nil值调用子视图控制器的[willMoveToParentViewController:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instm/UIViewController/willMoveToParentViewController:)方法。
  
2. 移除你配置在子视图控制器的根视图上的约束。
  
3. 从你的容器的视图层次中移除子视图控制器的根视图。
  
4. 调用子视图控制器的[removeFromParentViewController](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instm/UIViewController/removeFromParentViewController)方法来定下父子关系的结束。
  
移除一个子视图控制器永久地切断了父子关系。只有当你不再需要引用它时，才移除一个子视图控制器。例如，一个导航控制器不会移除它的子视图控制器，当一个新的子视图控制器被压入到导航栈中时。只有当它们从栈中被弹出时，它才移除它们。
  
清单5-2展示了你如何从它的容器中移除一个子视图控制器。用nil值调用willMoveToParrentViewController:方法给子视图控制器一个机会来为改变做出准备。removeFromParrentViewController方法也调用了子视图控制器的[didMoveToParrentViewController:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instm/UIViewController/didMoveToParentViewController:)方法，传递给那个方法一个nil值。设定父视图控制器为nil确定了子视图控制器从你的容器中的移除。
  
######清单5-2 从容器中移除子视图控制器
  
    - (void) hideContentController: (UIViewController*) content {
       [content willMoveToParentViewController:nil];
       [content.view removeFromSuperview];
       [content removeFromParentViewController];
    }
  
####在子视图控制器间的过渡
  
当您要驱动一个替换，用另一个替换掉一个子视图控制器，要把一个视图控制器的增加和移除并入过渡动画过程中。在动画之前，确保两个子视图控制器都是内容的一部分，但是让当前的子视图控制器知道它即将离开。在您的动画期间，移动新的子视图控制器的视图到目的位置，并删除旧的子视图控制器的视图。在动画完成后，结束子视图控制器的清除。
  
清单5-3展示了一个例子，如何使用过渡动画和另一个交换一个子视图控制器。在这个例子中，新的视图控制器被驱动到当前矩形，这个矩形被现有的子视图控制器占据（被移动到屏幕外）。在动画完成后，完成块从容器中移除了子视图控制器。在这个例子中，[transitionFromViewController:toViewController:duration:options:animations:completion:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instm/UIViewController/transitionFromViewController:toViewController:duration:options:animations:completion:)方法自动地更新了容器的视图层次，因此你无需自己添加和移除视图。
  
######清单5-3 在两个子视图控制器间的过渡
  
    - (void)cycleFromViewController: (UIViewController*) oldVC
                   toViewController: (UIViewController*) newVC {
       // Prepare the two view controllers for the change.
       [oldVC willMoveToParentViewController:nil];
       [self addChildViewController:newVC];
     
       // Get the start frame of the new view controller and the end frame
       // for the old view controller. Both rectangles are offscreen.
       newVC.view.frame = [self newViewStartFrame];
       CGRect endFrame = [self oldViewEndFrame];
     
       // Queue up the transition animation.
       [self transitionFromViewController: oldVC toViewController: newVC
            duration: 0.25 options:0
            animations:^{
                // Animate the views to their final positions.
                newVC.view.frame = oldVC.view.frame;
                oldVC.view.frame = endFrame;
            }
            completion:^(BOOL finished) {
               // Remove the old view controller and send the final
               // notification to the new view controller.
               [oldVC removeFromParentViewController];
               [newVC didMoveToParentViewController:self];
            }];
    }
  
  
####为子视图控制器管理外观更新
  
在向容器中添加一个子视图控制器之后，容器自动地发送与外观相关的信息给子视图控制器。这通常是你想要的行为，因为它确保所有事件都被正确地发送。然而，有时，默认的行为可能会发送那些事件，以一种对于你的容器没意义的顺序。例如，如果多个孩子同时改变了它们的视图状态，你可能想合并变化，以便于外观回调都发生在相同的时间以一个更有逻辑的顺序。
  
为了接管外观回调的责任，在你的容器视图控制器中重写[shouldAutomaticallyForwardAppearanceMethods](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instm/UIViewController/shouldAutomaticallyForwardAppearanceMethods)方法并且返回NO，正如清单5-4所示。返回NO值让UIKit知道你的容器视图控制器通知了它的子视图控制器在它的外观上的改变。
  
######清单5-4 禁用自动外观转发  
  
    - (BOOL) shouldAutomaticallyForwardAppearanceMethods {
        return NO;
    }
  
当外观过渡发生时，适当地调用子视图控制器的[beginAppearanceTransition:animated:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instm/UIViewController/beginAppearanceTransition:animated:)方法或[endAppearanceTransition](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instm/UIViewController/endAppearanceTransition)方法。例如，如果你的容器有一个单独的被一个孩子属性引用的子视图控制器，你的容器将转发这些信息给孩子正如清单5-5所示。
  
######当容器出现或消失时转发外观信息
  
    -(void) viewWillAppear:(BOOL)animated {
        [self.child beginAppearanceTransition: YES animated: animated];
    }
     
    -(void) viewDidAppear:(BOOL)animated {
        [self.child endAppearanceTransition];
    }
     
    -(void) viewWillDisappear:(BOOL)animated {
        [self.child beginAppearanceTransition: NO animated: animated];
    }
     
    -(void) viewDidDisappear:(BOOL)animated {
        [self.child endAppearanceTransition];
    }
  
  
##对建立一个容器视图控制器的建议
  
设计，开发和测试一个新的容器视图控制器需要时间。虽然个别的行为是简单的，但是控制器作为一个整体可以是相当复杂的。在实现您自己的容器类时考虑以下提示：
  
* 仅访问子视图控制器的根视图。一个容器应该仅访问每个子视图控制器的根视图，那就是说，视图被子视图控制器的[视图](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instp/UIViewController/view)属性返回。它应该永远不访问子视图控制器的其他任何视图。
  
* 子视图控制器应该对它们的容器有最小的了解。一个子视图控制器应该关注于它自己的内容。如果一个容器允许它的行为可被子视图控制器影响，它应该使用[委托](https://developer.apple.com/library/ios/documentation/General/Conceptual/DevPedia-CocoaCore/Delegation.html#//apple_ref/doc/uid/TP40008195-CH14)设计模式来管理那些交互。
  
* 首先使用常规视图设计你的容器。使用常规视图（代替从子视图控制器来的视图）给你一个机会来测试布局约束，并且驱动一个简单环境中的过渡。当常规视图如期工作时，为了你的子视图控制器中的视图交换它们。
  
##委托控制给一个子视图控制器
  
一个容器视图控制器能够委托一些它自己外观的方面给一个或多个它的子视图控制器。你能够委托控制用下述方式：
  
* 让一个子视图控制器决定状态栏样式。为了委托状态栏外观给一个子视图控制器，重写一个或全部两个你的容器视图控制器中的childViewControllerForStatusBarStyle方法和childViewControllerForStatusBarHidden方法。
  
* 让子视图控制器指定它自己的推荐偏好尺寸。一个有灵活布局的容器使用子视图控制器自己的[preferredContentSize](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIContentContainer_Ref/index.html#//apple_ref/occ/intfp/UIContentContainer/preferredContentSize)属性来帮助决定子视图控制器的尺寸。

<br>
[<div align="right">上一篇：定义你的子类</div>](https://github.com/tribadboy/View-Controller-Programming-Guide-for-iOS/wiki/Defining-Your-Subclass)
[<div align="right">下一篇：可访问性支持</div>](https://github.com/tribadboy/View-Controller-Programming-Guide-for-iOS/wiki/Supporting-Accessibility)
  