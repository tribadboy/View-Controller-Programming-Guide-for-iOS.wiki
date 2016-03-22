#**iOS视图控制器程序设计向导**
## **_展示和过渡_**
## _**使用联线**_

***

使用联线定义应用程序界面的流程。一个联线定义了一个在你的应用程序故事板文件的两个视图控制器之间的过渡。联线的起点是一个按钮、表行或启动联线的手势识别器。一个联线的终点是你想要显示的视图控制器。联线总是呈现出一个新的视图控制器，但是你也可以用一个释放联线解除一个视图控制器。
  
######图9-1 两个视图控制器之间的联线
  
![图9-1 两个视图控制器之间的联线](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/Art/segue_defined_2x.png)
  
你不需要以编程方式触发联线。在运行时，UIKit加载一个视图控制器相关的联线并且把它们连接到相应的元素。当用户与元素交互时，UIKit加载适当的视图控制器，会通知你的应用程序，联线即将发生，并执行过渡。你可以使用UIKit发送的通知来将数据传递到新的视图控制器或防止联线同时发生。
  
##在两个视图控制器间创建一个联线
  
为了建立在同一个故事板文件中的视图控制器之间的联线，在第一个视图控制器中控制单击一个合适的元件并拖动到目标视图控制器。联线的起点必须是视图或被定义了动作的对象，如控制、导航按钮，或手势识别。你也可以从基于单元视图点如表和集合视图来创建联线。图9-2显示了联线的创建，当一个表格的行被敲击时显示一个新视图控制器。
  
######图9-2 创建联线关系
  
![图9-2 创建联线关系](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/Art/segue_creating_2x.png)
  
>重点
  
>一些元素支持多联线。例如，一个表格的行让你配置不同的联线，对于在行的配件按钮上敲击和在行的其余部分上敲击。
  
当你释放鼠标按钮时，界面生成器会提示您选择要创建的在两个视图控制器间的关系的类型，如图9-3所示。选择对应于你想要的过渡的联线。
  
######图9-3 选择要创建的联线的类型
  
![图9-3 选择要创建的联线的类型](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/Art/segue_creating_relationships_2x.png)
  
当选择你的联线的关系类型时，尽可能选择了一个自适应的联线。自适应联线基于当前环境自动调整它们的行为。例如，基于呈现的视图控制器的Show联线变化的行为。非自适应的联线被提供给必须运行在iOS 7的应用程序，它不支持自适应切换。图9-1列出了自适应继续和他们如何在你的应用程序上表现。
  
######列表9-1 自适应联线类型
  
跳转类型                     |  表现
----------------------------|--------------------------------------
Show(Push)                  |联线使用目标视图控制器的[showViewController：sender](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instm/UIViewController/showViewController:sender:)方法显示新内容。对于大多数视图控制器，这个联线越过源视图控制器呈现新的内容。一些视图控制器专门覆盖该方法，并使用它来实现不同的行为。例如，导航控制器将新的视图控制器压入其导航栈上。UIKit使用[targetViewControllerForAction：sender](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instm/UIViewController/targetViewControllerForAction:sender:)方法来定位源视图控制器。
Show Detail(Replace)       |这个联线使用目标视图控制器的[showDetailViewController:sender](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instm/UIViewController/showDetailViewController:sender:)方法来显示新内容。这个联线只与嵌入了UISplitViewController对象的视图控制器相关。带着这个联线，拆分视图控制器用新的内容取代第二个子视图控制器（细节控制器）。大多数其他的视图控制器程序性地呈现新的内容。UIKit使用[targetViewControllerForAction：sender：](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instm/UIViewController/targetViewControllerForAction:sender:)方法来定位源视图控制器。
Present Modally                 |这个联线使用指定的呈现和转换方式来程序性地显示视图控制器。定义了合适的呈现上下文的视图控制器处理实际的演示。
Present as Popover        |在水平常规的环境中，在一个弹出菜单中出现视图控制器。在一个水平紧凑的环境中，视图控制器使用全屏模式来呈现。
  
在创建一个联线之后，使用属性监察器选择跳转对象并且指定给它一个标识符。在联线期间，你可以使用标识符来确定哪一个联线被触发，这是特别有用的，如果你的视图控制器支持多联线的话。该标识符被包含在跳转被执行时呈递给您的视图控制器的[UIStoryboardSegue](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIStoryboardSegue_Class/index.html#//apple_ref/occ/cl/UIStoryboardSegue)对象中。
  
  
##在运行时修改联线的行为
  
图9-4显示了当一个联线被触发时会发生什么。大部分的工作发生在呈现视图控制器中，管理新的视图控制器的过渡。新的视图控制器的配置本质上是相同的过程，当您创建你自己的视图控制器并呈现它。因为联线在故事板中被配置，两个参与到联线中的视图控制器必须在同一个故事板中。
  
######图9-4 使用联线显示一个视图控制器
  
![图9-4 使用联线显示一个视图控制器](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/Art/VCPG_displaying-view-controller-using-segue_9-4_2x.png)
  
在联线期间，UIKit调用当前视图控制器的方法来给你机会影响联线的结果：
  
* [shouldPerformSegueWithIdentifier:sender:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instm/UIViewController/shouldPerformSegueWithIdentifier:sender:)方法给你一个机会来以防止联线的发生。从该方法中返回NO导致联线悄悄失败但不会阻止其他行为发生。例如，在一个表格的行中敲击使表格来调用任何的相关委托方法。
  
* 源视图控制器的[prepareForSegue:sender:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instm/UIViewController/prepareForSegue:sender:)方法来让你从源视图控制器传递数据到目的视图控制器。传递方法的[UIStoryboardSegue](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIStoryboardSegue_Class/index.html#//apple_ref/occ/cl/UIStoryboardSegue)对象包含一个伴随着其他联线相关信息的目的视图控制器的引用。
  
  
##创建一个Unwind联线
  
Unwind联线让你解除了已经呈现的视图控制器。你在Interface Builder中创建了unwind联线通过链接按钮或其他合适的对象到当前视图控制器对象的Exit按钮。当用户点击按钮或带着适当的对象的界面时，UIKit搜索视图控制器层次来找一个处理unwind联线的对象。然后把当前视图控制器和任何中间视图控制器解除来揭示unwind联线的目的。
  
  
####为了创建一个unwind联线
  
1. 在unwind联线结束选择应该呈现在屏幕上的视图控制器。
  
2. 定义你选择的视图控制器的unwind操作方法。这个方法的Swift语法如下：
  
    @IBAction func myUnwindAction(unwindSegue: UIStoryboardSegue)
  
这个方法的Objective-C语法如下：
  
    - (IBAction)myUnwindAction:(UIStoryboardSegue*)unwindSegue
  
3. 操纵启动了unwind行为的视图控制器。
  
4. 控制单击这个应该启动unwind联线的按钮（或其他对象）。这个元件应该在你想要解除的视图控制器中。
  
5. 在视图控制器场景的上端拖动Exit对象。
  
6. 从关系面板中选择你的unwind操作方法。
  
你必须在一个你的视图控制器中定义一个unwind方法，在尝试在界面生成器中创建相应unwind联线之前。该方法的存在是必要的，并且告诉Interface Builder有一个有效的目标给unwind联线。
  
使用您的unwind操作方法的实现来执行任何特定于您的应用程序中的任务。你不需要解除任何参与到跳转中的视图控制器；UIKit会为你做。相反，使用联线对象获取正在解除的视图控制器，以致于你可以从中检索数据。你也可以使用unwind动作来更新当前视图控制器在unwind联线结束之前。
  
  
##程序性地启动一个联线
  
联线通常因为你创建在故事板文件中的连接而被触发。但是，有时您可能无法在你的故事板中创建联线，也许因为目的视图控制器未知。例如，一个游戏应用程序可能过渡到不同的屏幕，根据游戏的结果。在这种情况下，你可以使用当前视图控制器的[performSegueWithIdentifier:sender;](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instm/UIViewController/performSegueWithIdentifier:sender:)方法在你的代码中以编程方式触发联线。
  
清单9-1表明了一个联线，当从纵向到横向旋转时其呈现了一个特定的视图控制器。因为在这种情况下，通知对象没有提供任何有用的信息来执行联线命令，视图控制器指定自己为联线的发送者。
  
######清单9-1 程序性地触发一个联线
  
    - (void)orientationChanged:(NSNotification *)notification {
        UIDeviceOrientation deviceOrientation = [UIDevice currentDevice].orientation;
        if (UIDeviceOrientationIsLandscape(deviceOrientation) &&
                 !isShowingLandscapeView) {
            [self performSegueWithIdentifier:@"DisplayAlternateView" sender:self];
            isShowingLandscapeView = YES;
       }
    // Remainder of example omitted.
    }
  
  
##创建一个自定义联线
  
界面生成器提供了跳转给从一个视图控制器到另一个的过渡的所有标准方式，从正在呈现的视图控制器到显示一个弹出中的视图控制器。然而，如果那些中的一个联线并没有做你想的事情，你可以创建一个自定义的联线。 
  
####特征的生命周期
  
为了了解自定义联线如何工作，你需要了解联线对象的生命周期。联线对象是[UIStoryboardSegue](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIStoryboardSegue_Class/index.html#//apple_ref/occ/cl/UIStoryboardSegue)类或其子类的实例。你的应用程序永远不会直接创建联线对象；UIKit创建他们当一个联线被触发时。这里是发生的事：
  
1. 将被呈现的视图控制器被创建和启动。
  
2. 联线对象被创建，并且它的[initWithIndetifier:source:destination:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIStoryboardSegue_Class/index.html#//apple_ref/occ/instm/UIStoryboardSegue/initWithIdentifier:source:destination:)方法被调用。表示符是你在界面生成器中提供给联线的独一无二的字符串，并且两个其他的参数表示了过渡中的两个控制器对象。
  
3. 正在呈现的视图控制器的[prepareForSegue:sender:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instm/UIViewController/prepareForSegue:sender:)方法被调用。参看[Modifying a Segue's Behavior at Runtime](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/UsingSegues.html#//apple_ref/doc/uid/TP40007457-CH15-SW11)。
  
4. 联线对象的[执行](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIStoryboardSegue_Class/index.html#//apple_ref/occ/instm/UIStoryboardSegue/perform)方法被调用。这个方法执行了一个过渡，在屏幕上带来了一个新的控制器。
  
5. 联线对象的引用被释放。
  
####实现一个自定义联线
  
为了实现一个自定义联线，子类化UIStoryboardSegue并且实现下述方法：
  
* 重写initWithIndentifier:source:destination:方法并且使用它来启动你的自定义联线对象。总是首先调用super。
  
* 实现perform方法并且使用它来配置你的过渡动画。
  
  
>重点
  
>如果你的实现增加了属性来配置联线，你不能在Interface Builder中配置这些属性。相反，用在跳转中触发的源视图控制器的[prepareForSegue:sender:]()方法来配置自定义的联线的额外的属性。
  
  
清单9-2显示了一个非常简单的自定义联线。这个例子简单地呈现了没有任何种类动画的目标视图控制器，但是如有需要你可以用你自己的动画扩展这个方法。
  
######清单9-2 一个自定义联线
  
    - (void)perform {
        // Add your own animation code here.
     
        [[self sourceViewController] presentViewController:[self destinationViewController] animated:NO completion:nil];
    }
  
<br>
[<div align="right">上一篇：展示一个视图控制器</div>](https://github.com/tribadboy/View-Controller-Programming-Guide-for-iOS/wiki/Presenting-a-View-Controller)
[<div align="right">下一篇：定制过渡动画　　　</div>](https://github.com/tribadboy/View-Controller-Programming-Guide-for-iOS/wiki/Customizing-the-Transition-Aninations)
  

  