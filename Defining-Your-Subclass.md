#**iOS视图控制器程序设计向导**
## **_视同控制器定义_**
## _**定义你的子类**_

***
  
你使用定制的[UIViewController](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/doc/uid/TP40006926-CH3)的子类来呈现你应用程序的内容。大多数自定义视图控制器都是内容视图控制器，那也是说，它们拥有自己的所有视图，并对这些视图中的数据负责。相比之下，容器视图控制器并不拥有它所有的视图；它的一些视图是由其他视图控制器管理的。定义内容和容器视图控制器的大多步骤都是相同的，并且在下面的章节中讨论。
  
对于内容视图控制器，最常见的父类如下：
  
* 使用[UITableViewController](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UITableViewController_Class/index.html#//apple_ref/occ/cl/UITableViewController)特别当你的视图控制器的主视图是一个表格时。
  
* 使用[UICollectionViewController](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UICollectionViewController_clas/index.html#//apple_ref/occ/cl/UICollectionViewController)特别当你的视图控制器的主视图是一个集合视图时。
  
* 使用[UIViewController](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/cl/UIViewController)对于所有其他的视图控制器。
  
对于容器视图控制器，父类取决于是否你正在修改现有的容器类或创建自己的容器类。对于现有的容器，选择要修改的视图控制器类。对于新的容器视图控制器，你通常用[UIViewController](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/cl/UIViewController)的子类。有关创建一个容器视图控制器的其他信息，请参阅[实施一个容器视图控制器](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/ImplementingaContainerViewController.html#//apple_ref/doc/uid/TP40007457-CH11-SW1)。 
  
  
##定义你的用户界面
  
使用Xcode中的故事版文件时形象化地为了你的视图控制器定义UI。虽然你也可以程序化地创建你的UI，故事板是一个优秀的方式来形象化你的视图控制器的内容并且为了不同的环境自定义视图层次（如有需要）。建立你的可视化用户界面，让你很快地做出改变并让你无需建立和运行你的app就可以看到结果。
  
图4-1显示了一个故事板例子。每个矩形区域表示视图控制器及其相关视图。在视图控制器间的箭头是视图控制器的关系和演变。关系连接了容器视图控制器和其子视图控制器。演变让你穿梭于你的界面上的视图控制器之间。
  
######图4-1 一个承装了一系列视图控制器和视图的故事版
![一个承装了一系列视图控制器和视图的故事版](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/Art/storyboard_bird_sightings_2x.png)
  
每一个新的项目有一个主要的故事板，通常已经包含了一个或多个视图控制器。你可以添加新的视图控制器到你的故事板中，通过把他们从库中拖到你的画布上。新视图控制器最初没有相关联的类，所以您必须使用Identity监察器来指定一个。
  
使用故事板编辑器来做以下事情：
  
* 添加、安排和配置视图控制器的视图。
  
* 联系出路（outlets）和动作，[参看处理用户交互](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/DefiningYourSubclass.html#//apple_ref/doc/uid/TP40007457-CH7-SW11)。
  
* 创建你的视图控制器间的关系和演变，参看[Using Segues](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/UsingSegues.html#//apple_ref/doc/uid/TP40007457-CH15-SW1) 。
  
* 根据不同的尺寸类定制你的布局和视图，参看[创建一个自适应性接口](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/BuildinganAdaptiveInterface.html#//apple_ref/doc/uid/TP40007457-CH32-SW1)。
  
* 添加手势识别来处理用户与视图的交互，参看[iOS事件处理指导](https://developer.apple.com/library/ios/documentation/EventHandling/Conceptual/EventHandlingiPhoneOS/Introduction/Introduction.html#//apple_ref/doc/uid/TP40009541)。
  
如果你是首次使用故事板来建造你的界面，你可以找到一个按部就班的指导来创建一个基于故事板的界面在Start Developing iOS Apps Today。
  
  
##处理用户交互
  
一个应用程序的响应对象处理传入的事件，并采取适当的行动。虽然视图控制器是响应对象，它们很少直接处理触摸事件。相反，视图控制器通常以以下方式处理事件。
  
＊视图控制器定义处理更高级别事件的操作方法。[操作方法](https://developer.apple.com/library/ios/documentation/General/Conceptual/Devpedia-CocoaApp/TargetAction.html#//apple_ref/doc/uid/TP40009071-CH3)来回应：
  
* 具体行动。控件和一些视图调用一个操作方法来报告特定的交互。
  
* 手势识别器。手势识别器调用动作方法来报告当前一个手势的现状。使用您的视图控制器来处理状态更改或响应已完成的手势。
  
＊视图控制器查看通过系统或其他对象发送的通知。通知报告一个改变并为一种视图控制器更新其状态的方式。
  
＊视图控制器作为另一个对象的数据源或委托。视图控制器通常用于管理数据表和集合视图。你也可以使用它们作为一个对象的委托，例如一个[CLLocationManager](https://developer.apple.com/library/ios/documentation/CoreLocation/Reference/CLLocationManager_Class/index.html#//apple_ref/doc/uid/TP40007125-CH3)对象，给委托发送更新的位置值。
  
对事件的响应通常包括更新视图的内容，这就要求对那些视图有所引用。您的视图控制器是一个给很多您稍后需要修改的视图定义出口（[outlets](https://developer.apple.com/library/ios/documentation/General/Conceptual/Devpedia-CocoaApp/Outlet.html#//apple_ref/doc/uid/TP40009071-CH4)）的好地方。使用清单4-1所示的语法将你的出口声明为一种属性。清单中的自定义类中定义了两个outlets（由[IBOutlet](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIKitConstantsReference/index.html#//apple_ref/c/macro/IBOutlet)关键字指定）和一个单一的操作方法（由[IBAction](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIKitConstantsReference/index.html#//apple_ref/c/macro/IBAction)返回类型指定）。outlets存储了故事板中的一个按钮和一个文本字段的引用，而动作方法回应按钮的点击。
  
######清单4-1 定义一个视图控制器类的outlets和动作

    OBJECTIVE-C
    
    @interface MyViewController : UIViewController
    @property (weak, nonatomic) IBOutlet UIButton *myButton;
    @property (weak, nonatomic) IBOutlet UITextField *myTextField;
 
    - (IBAction)myButtonAction:(id)sender;
 
    @end
<br>
  
    SWIFT
    
    class MyViewController: UIViewController {
        @IBOutlet weak var myButton : UIButton!
        @IBOutlet weak var myTextField : UITextField!
        
        @IBAction fund myButtonAction(sender: id)
    }
<br>
在你的故事板中，记得把你的视图控制器的outlets和行动[连接](https://developer.apple.com/library/ios/recipes/xcode_help-IB_connections/chapters/Connections.html#//apple_ref/doc/uid/TP40014227-CH20)起来，来纠正相应的视图。在你的故事板文件中连接outlets和行动确保当视图被加载时它们已被配置过。有关如何在界面生成器中创建outlet和动作的连接相关的信息，请参阅接口生成器连接帮助([Interface Builder Connections Help](https://developer.apple.com/library/ios/recipes/xcode_help-IB_connections/_index.html#//apple_ref/doc/uid/TP40014227))。有关如何处理应用程序事件的信息，参看[iOS事件处理指南](https://developer.apple.com/library/ios/documentation/EventHandling/Conceptual/EventHandlingiPhoneOS/Introduction/Introduction.html#//apple_ref/doc/uid/TP40009541)。  
  
##在运行时显示您的视图
  
故事板使加载和显示你的视图控制器的视图这个过程变得非常简单。如有需要，UIKit自动从你的故事板文件中加载你的视图。作为加载过程的一部分，UIKit执行以下任务序列：
  
1.使用故事板文件中的信息来实例化视图。
  
2.连接所有的outlets和动作。
  
3.指定视图控制器的[视图](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instp/UIViewController/view)属性的根视图。
  
4调用视图控制器的[awakeFromNib](https://developer.apple.com/library/ios/documentation/UIKit/Reference/NSObject_UIKitAdditions/index.html#//apple_ref/occ/instm/NSObject/awakeFromNib)方法。当这个方法被调用时，视图控制器的特征集合是空的，并且视图可能不在它们的最终位置。
  
5调用视图控制器[viewDidLoad](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instm/UIViewController/viewDidLoad)方法。使用此方法来添加或删除视图，修改布局约束，并为您的视图加载数据。
  
在屏幕上显示一个视图控制器的视图之前，UIKit会给你一些额外的机会来准备那些视图在他们被呈现到屏幕上之前和之后。具体来说，UIKit执行以下任务序列： 
  
1.调用视图控制器的viewWillAppear：方法来让它知道它将要在屏幕上展示的视图。
  
2.更新视图的布局。
  
3.在屏幕上显示视图。
  
4.当视图在屏幕上时调用[viewDidAppear：](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instm/UIViewController/viewDidAppear:)方法。
  
