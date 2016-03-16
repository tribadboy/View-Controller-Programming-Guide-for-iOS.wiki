#**iOS视图控制器程序设计向导**
## **_概述_**
## _**设计提示**_

***
  
视图控制器是运行在iOS上的应用程序所必备的工具，并且UIKit的视图控制器基础设施可以很容易地创建复杂的接口，而不需要编写大量的代码。当实现您自己的视图控制器时，请使用以下提示和指导可以确保您不会干扰到系统预期的自然行为。
  
##尽可能使用系统提供的视图控制器
  
许多iOS框架定义了你可以使用在你的应用程序上的视图控制器。使用这些系统提供的视图控制器为您节省时间，并确保用户一贯的体验。
  
大多数系统视图控制器被设计用于特定的任务。一些视图控制器提供对于用户数据的访问，如contacts。其他的可能提供访问硬件的接口或者为了管理媒体提供专门用于调音的接口。例如，UIKit中的UImagePickerController类展示了一个接口来捕获的照片和视频并且访问用户的相机胶卷。
  
在创建自定义视图控制器之前，先看看现有的框架（库），是否有一个视图控制器已经存在于你想要执行的任务中。
  
* UIKit框架提供了用于显示通知、处理图片和视频并且管理iCloud上的文件的视图控制器。UIKit还定义了许多标准的容器视图控制器，你可以用来组织你的内容。
  
* GameKit框架提供了匹配玩玩家，管理排行榜、成就和其他游戏功能的视图控制器。
  
* Address Book UI框架提供了用于显示和挑出联系信息的视图控制器。
  
* MediaPlayer框架提供播放和管理视频、从用户库中选择媒体资源的视图控制器。
  
* EventKit UI框架提供用于显示和编辑用户日历数据的视图控制器。
  
* GLKit框架提供了用于管理OpenGL渲染外观的视图控制器。
  
* Multipeer Connectivity框架提供了用于检测其他用户并邀请他们进行连接的视图控制器。
  
* Message UI框架提供了用于编写邮件和SMS消息的视图控制器。
  
* PassKit框架提供了用于显示通行证并把它们放入Passbook的视图控制器。
  
* Social框架提供了为推特、脸谱网和其他社交媒体网站发消息的视图控制器。
  
* AVFoundation框架提供了用于显示媒体资料的视图控制器。

<br>

> 重点
  
> 不要修改系统提供的视图控制器的视图层次结构。每个视图控制器拥有它的视图层次结构，并负责维护该层次结构的完整性。更改可能会将错误引入到代码中，或者阻止正处于正确操作中的原本的视图控制器。在系统视图控制器的情况下，始终依赖于视图控制器公开的方法和属性，来做出修改。
  
有关使用特定视图控制器的信息，请参见相应框架的参考文档。
  
  
##使每个视图控制器成为一个“岛”
  
视图控制器应该始终是自包含的对象。视图控制器不应该了解有关另一个视图控制器的内部工作或视图层次。在两个个视图控制器需要来回沟通或传递数据的情况下，他们应该始终使用明确定义的公共接口。
  
委托（[delegation](https://developer.apple.com/library/ios/documentation/General/Conceptual/DevPedia-CocoaCore/Delegation.html#//apple_ref/doc/uid/TP40008195-CH14))设计模式经常被用来管理视图控制器之间的通信。通过委托，一个对象定义了一个用于与一个相关的委托对象(遵守协议的对象）通信的协议（[protocol](https://developer.apple.com/library/ios/documentation/General/Conceptual/DevPedia-CocoaCore/Protocol.html#//apple_ref/doc/uid/TP40008195-CH45)）。委托对象的确切类型是不重要的。重要的是，它实现协议的方法。
  
  
##仅用根视图作为其他视图的容器
  
使用您的视图控制器的根视图单独作为其他内容的一个容器。使用根视图作为容器，让您的所有视图都有一个共同的父视图，这使得许多布局操作更加简单。许多自动布局约束需要一个共同的父视图，以便正确地布局视图。
  
  
##了解你数据的位置
  
在模型视图控制器（[MVC](https://developer.apple.com/library/ios/documentation/General/Conceptual/DevPedia-CocoaCore/MVC.html#//apple_ref/doc/uid/TP40008195-CH32))设计模式中，视图控制器的作用是方便模型对象和视图对象之间的数据移动。视图控制器可以将一些数据存储在临时变量中，并进行一些验证，但它的主要责任是确保其视图包含准确的信息。您的数据对象负责管理实际数据，确保数据的整体完整性。
  
对数据和接口分离的实例存在于[UIDcument](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIDocument_Class/index.html#//apple_ref/occ/cl/UIDocument)类和[UIViewController](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/cl/UIViewController)类之间的关系之中。具体而言，两者之间没有存在违约关系。一个UIDocument对象协调了数据的加载和保存，而一个UIViewController对象协调了视图在屏幕上的显示。如果要创建一个两个对象间的关系，请记住，视图控制器为了效率仅存储了文档中的信息。实际数据仍属于文档对象。
  
  
##适应改变
  
应用程序可以运行在各种iOS设备中，视图控制器被设计以适应那些设备上不同大小的屏幕。使用内嵌的自适应性支持来响应你的视图控制器上的尺寸和尺寸类的改变，而不是使用单独的视图控制器在不同的屏幕上管理内容。UIKit发送的通知给了你机会在你的用户界面上做大规模和小规模的改变，而无需改变你视图控制器代码中的其余部分。
  
有关处理自适应性改变的更多信息，请参看自适应性模型（[The Adaptive Model](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/TheAdaptiveModel.html#//apple_ref/doc/uid/TP40007457-CH19-SW1)).
  
<br>
[<div align="right">上一篇：视图控制器层次</div>](https://github.com/tribadboy/View-Controller-Programming-Guide-for-iOS/wiki/The-View-Controller-Hierarchy)
[<div align="right">下一篇：定义你的子类　</div>](https://github.com/tribadboy/View-Controller-Programming-Guide-for-iOS/wiki/Defining-Your-Subclass)