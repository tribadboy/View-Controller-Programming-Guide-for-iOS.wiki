#**iOS视图控制器程序设计向导**
## **_视图控制器定义_**
## _**可访问性支持**_

***
一个可访问的应用程序是一个可以被每一个人使用的，包括了那些残疾或身体缺陷的的人，然而作为一个有帮助的工具保持了它的功能性和可用性。为了变得可访问，一个iOS app必须提供关于它的用户界面元件的信息给VoiceOver，以致于视觉缺陷的用户能够与那些元件交互。UIKit对象默认是可访问的，但是依旧有一些事你要在视图控制器的观点做来处理可访问性，包括下述内容：
  
* 确保每个在你的界面上的用户元件是可访问的，保护控件和静态元件如标签。
  
* 确保可访问性元件提供准确的并有助的信息。
  
你可加强VoiceOver用户的体验通过程序性地设定VoiceOver关注的位置，通过响应特定的VoiceOver手势，以及通过观察可访问性通知。
  
  
##移动可访问性光标到特定的元件
  
当你的应用在屏幕上呈现了一个新的视图时，考虑设定VoiceOver光标的位置的设定。当一个屏幕的布局改变时，VoiceOver聚焦环，也叫VoiceOver光标，重置它的位置对于第一个在屏幕上显示的元件，从左到右并从上到下。把光标至于一个更合适的元件上可以加快你界面上用户的导航。例如，当把一个新的视图控制器压入导航控制器的栈中，VoiceOver光标下降到导航条的返回按钮上。你可能想要移动那个光标到导航条的头部或一个最近压入的页面的元件上。
  
为了改变光标的位置，使用[UIAccessibilityPostNotification](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIAccessibility_Protocol/index.html#//apple_ref/c/data/UIAccessibilityScreenChangedNotification)函数来布置一个[UIAccessibilityScreenChangeNotification](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIKitFunctionReference/index.html#//apple_ref/c/func/UIAccessibilityPostNotification)通知。这个通知告诉VoiceOver屏幕上的内容改变了。当公布这个通知的时候，指定你想要分配焦点的元件，正如清单6-1所示。
  
######清单6-1 公布一个可访问性通知来改变第一元件使其大声朗读
  
    @implementation MyViewController
    - (void)viewDidAppear:(BOOL)animated {
        [super viewDidAppear:animated];
     
        // The second parameter is the new focus element.
        UIAccessibilityPostNotification(UIAccessibilityScreenChangedNotification,
                                        self.myFirstElement);
    }
    @end
  
布局被改变了，包括那些旋转造成的情况，重置了VoiceOver光标的位置。当你的视图控制器的布局改变时，公布[UIAccessibilityLayoutChangeNotification]()通知。像UIAccessibilityScreenChangeNotification通知，你能指定你想要其成为新的VoiceOver第一个元件的对象。
  
##相应特定的VoiceOver手势
  
VoiceOver定义了五种特定的手势为了触发应用特定的行为。
  
* Escape。一个双指的“Z”型手势，解除一个模式对话或在导航层次中返回一层。
  
* Magic Tap。一个双指的双击，执行最想要的行为。
  
* Three-Finger Scroll。一个三指的猛击，在纵向或横向滚动内容。
  
* Increment。一个单指的向上猛击，增加一个元素的值。
  
* Decrement。一个单指的向下猛击，减少一个元素的值。
  
使用这些手势来执行特定于视图和视图控制器的任务。UIKit寻找一个方法，它实现了相应手势的方法。它采用[响应](https://developer.apple.com/library/ios/documentation/General/Conceptual/Devpedia-CocoaApp/Responder.html#//apple_ref/doc/uid/TP40009071-CH1)链搜索这个方法方法，带着拥有VoiceOver焦点的元件开始。如果没有对象实现了适当的方法，UIKit给那个手势执行默认的系统动作。例如，Magic Tap手势从音乐应用程序中播放和暂停音乐回放，如果没有Magic Tap实现从目前的视图到应用程序的委托中被找到。
  
虽然你可以采取任何在你的处理器上你想要的行动，VoiceOver用户期待你的应用程序的行为遵循一定的准则。像任何的手势，你对手势的实现应遵循一个模式，以致于与一个可访问的应用程序的交互仍然是直观的。
  
>重点
  
>所有特定的VoiceOver手势方法返回一个Boolean值，这个值定义了是否被传播到响应者链。为了停止传播，返回YES；否则返回NO。
  
####Escape
  
使用[accessibilityPerformEscape](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIAccessibilityAction_Protocol/index.html#//apple_ref/occ/instm/NSObject/accessibilityPerformEscape)方法来处理Escape手势。一种观点认为，覆盖内容如模态对话框或警报,使用方法来解除覆盖。Escape手势的功能就像是电脑键盘上的ESC键的功能；它取消了临时对话框或表来显示主要内容。您还可以使用Escape手势来导航回一级在自定义导航层次结构中。如果你已经使用UINavigationController对象你就比不实现这个手势，这个手势已经被处理。
  
####Magic Tap
  
使用[accessibilityPerformMagicTap]()方法来处理https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIAccessibilityAction_Protocol/index.html#//apple_ref/occ/instm/NSObject/accessibilityPerformMagicTapMagic Tap手势。Magic Tap手势快速执行经常使用的或最想要的动作。例如，在电话应用程序中，一个Magic Tap拿起或挂掉一个电话，并在时钟应用程序中，一个Magic Tap启动和停止计时器。你可以用这个手势来触发行为，那些不一定与VoiceOver光标高亮显示的元素相关的行为。为了处理来自于你的应用程序的任何地方的Magic Tap手势，在你的应用程序委托中实现accessibilityPerformMagicTap方法。
  
####Three-Finger Scroll
  
使用[accessibilityScroll：](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIAccessibilityAction_Protocol/index.html#//apple_ref/occ/instm/NSObject/accessibilityScroll:)方法来滚动自定义视图的内容，当VoiceOver用户执行了一个three-finger scroll手势时。显示一本书的页面的自定义视图可以使用这个手势来翻页。传递给该方法的参数指示了滚动的方向。
  
####Increment和Decrement
  
使用[accessibilityIncrement](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIAccessibilityAction_Protocol/index.html#//apple_ref/occ/instm/NSObject/accessibilityIncrement)和[accessibilityDecrement](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIAccessibilityAction_Protocol/index.html#//apple_ref/occ/instm/NSObject/accessibilityDecrement)方法来增加或减少元素的值。带有UIAccessibilityTraitAdjustable属性的元素必须实现这个方法。
  
  
##观察无障碍通知
  
UIKit发送可访问通知来通告您的应用程序相关事件。你的应用程序的对象可以观察到任何相关的通知，并使用它们来执行适当的任务。例如，iBooks应用使用[UIAccessibilityAnnouncementDidFinishNotification](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIAccessibility_Protocol/index.html#//apple_ref/c/data/UIAccessibilityAnnouncementDidFinishNotification)通知翻开新的一页继续阅读，当VoiceOver说完了一页的最后一行时。这种行为提供了一个无缝、不间断的阅读体验。
  
使用默认通知中心来注册为可访问性通知的观察者。清单6-2显示一个视图的例子，记录是否公告阅读成功或被用户中断。
  
######清单6-2 注册为一个无障碍通知的观察者
  
    @implementation MyViewController
    - (void)viewDidLoad
    {
        [super viewDidLoad];
     
        [[NSNotificationCenter defaultCenter]
            addObserver:self
               selector:@selector(didFinishAnnouncement:)
                   name:UIAccessibilityAnnouncementDidFinishNotification
                 object:nil];
    }
     
    - (void)didFinishAnnouncement:(NSNotification *)dict
    {
        NSString *valueSpoken = [[dict userInfo] objectForKey:UIAccessibilityAnnouncementKeyStringValue];
        NSString *wasSuccessful = [[dict userInfo] objectForKey:UIAccessibilityAnnouncementKeyWasSuccessful];
        // ...
    }
    @end
  
另一个有用的可以来订阅的通知是[UIAccessibilityVoiceOverStatusChanged](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIAccessibility_Protocol/index.html#//apple_ref/c/data/UIAccessibilityVoiceOverStatusChanged)通知。你可以使用该通知检测何时VoiceOver打开或关闭。如果这个通知发生而你的应用程序被暂停，当你的应用程序返回到前台时你会收到通知。
  
对于一个你可以观察的无障碍通知（accessibility notifications）的清单，请参看[UIAccessibility Protocol Reference](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIAccessibility_Protocol/index.html#//apple_ref/doc/uid/TP40008786)。
  
<br>
[<div align="right">上一篇：实现一个容器视图控制器</div>](https://github.com/tribadboy/View-Controller-Programming-Guide-for-iOS/wiki/Implementing-a-Container-View-Controller)
[<div align="right">下一篇：保存和恢复状态　　　　</div>](https://github.com/tribadboy/View-Controller-Programming-Guide-for-iOS/wiki/Preserving-and-Restoring-State)