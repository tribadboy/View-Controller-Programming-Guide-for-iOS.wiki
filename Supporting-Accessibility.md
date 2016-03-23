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
  
* Escape。
