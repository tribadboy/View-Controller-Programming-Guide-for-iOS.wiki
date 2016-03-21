#**iOS视图控制器程序设计向导**
## **_展示和过渡_**
## _**使用跳转**_

***

使用跳转定义应用程序界面的流程。一个跳转定义了一个在你的应用程序故事板文件的两个视图控制器之间的过渡。跳转的起点是一个按钮、表行或启动跳转的手势识别器。一个跳转的终点是你想要显示的视图控制器。跳转总是呈现出一个新的视图控制器，但是你也可以用一个释放跳转解除一个视图控制器。
  
######图9-1 两个视图控制器之间的跳转
  
![图9-1 两个视图控制器之间的跳转](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/Art/segue_defined_2x.png)
  
你不需要以编程方式触发跳转。在运行时，UIKit加载一个视图控制器相关的跳转并且把它们连接到相应的元素。当用户与元素交互时，UIKit加载适当的视图控制器，会通知你的应用程序，跳转即将发生，并执行过渡。你可以使用UIKit发送的通知来将数据传递到新的视图控制器或防止跳转同时发生。
  
##在两个视图控制器间创建一个跳转
  
为了建立在同一个故事板文件中的视图控制器之间的跳转，在第一个视图控制器中控制单击一个合适的元件并拖动到目标视图控制器。跳转的起点必须是视图或被定义了动作的对象，如控制、导航按钮，或手势识别。你也可以从基于单元视图点如表和集合视图来创建跳转。图9-2显示了跳转的创建，当一个表格的行被敲击时显示一个新视图控制器。
  
######图9-2 创建跳转关系
  
![图9-2 创建跳转关系](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/Art/segue_creating_2x.png)
  
>重点
  
>一些元素支持多跳转。例如，一个表格的行让你配置不同的跳转，对于在行的配件按钮上敲击和在行的其余部分上敲击。
  
当你释放鼠标按钮时，界面生成器会提示您选择要创建的在两个视图控制器间的关系的类型，如图9-3所示。选择对应于你想要的过渡的跳转。
  
######图9-3 选择要创建的跳转的类型
  
![图9-3 选择要创建的跳转的类型](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/Art/segue_creating_relationships_2x.png)
  
当选择你的跳转的关系类型时，尽可能选择了一个自适应的跳转。自适应跳转基于当前环境自动调整它们的行为。例如，基于呈现的视图控制器的Show跳转变化的行为。非自适应的跳转被提供给必须运行在iOS 7的应用程序，它不支持自适应切换。图9-1列出了自适应继续和他们如何在你的应用程序上表现。
  
######列表9-1 自适应跳转类型
  
跳转类型                     |  表现
----------------------------|--------------------------------------
Show(Push)                  |跳转使用目标视图控制器的[showViewController：sender](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instm/UIViewController/showViewController:sender:)方法显示新内容。对于大多数视图控制器，这个跳转越过源视图控制器呈现新的内容。一些视图控制器专门覆盖该方法，并使用它来实现不同的行为。例如，导航控制器将新的视图控制器压入其导航栈上。UIKit使用[targetViewControllerForAction：sender](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instm/UIViewController/targetViewControllerForAction:sender:)方法来定位源视图控制器。
Show Detail(Replace)       |这个跳转使用目标视图控制器的[showDetailViewController:sender](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instm/UIViewController/showDetailViewController:sender:)方法来显示新内容。这个跳转只与嵌入了UISplitViewController对象的视图控制器相关。带着这个跳转，拆分视图控制器用新的内容取代第二个子视图控制器（细节控制器）。大多数其他的视图控制器程序性地呈现新的内容。UIKit使用[targetViewControllerForAction：sender：](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instm/UIViewController/targetViewControllerForAction:sender:)方法来定位源视图控制器。
Present Modally                 |这个跳转使用指定的呈现和转换方式来程序性地显示视图控制器。定义了合适的呈现上下文的视图控制器处理实际的演示。
Present as Popover        |在水平常规的环境中，在一个弹出菜单中出现视图控制器。在一个水平紧凑的环境中，视图控制器使用全屏模式来呈现。
  
在创建一个跳转之后，使用属性监察器选择跳转对象并且指定给它一个标识符。在跳转期间，你可以使用标识符来确定哪一个跳转被触发，这是特别有用的，如果你的视图控制器支持多跳转的话。该标识符被包含在跳转被执行时呈递给您的视图控制器的[UIStoryboardSegue](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIStoryboardSegue_Class/index.html#//apple_ref/occ/cl/UIStoryboardSegue)对象中。
