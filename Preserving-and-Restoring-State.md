#**iOS视图控制器程序设计向导**
## **_视图控制器定义_**
## _**保存和恢复状态**_

***
视图控制器在状态的保存和恢复的过程中扮演了一个重要的角色。状态的保存在它被暂停之前记录了你的应用程序的配置，以致于配置能够在随后的应用程序启动时恢复。返回给应用程序它自己之前的配置给用户节约了时间，并且提供了更好的用户体验。
  
保存和恢复过程通常是自动的，但是你需要告诉iOS你的应用程序的哪一部分应保存。保存你的视图控制器的步骤如下所示：
  
* （必需）指定恢复标识符给含有你想要保存的配置的视图控制器；参看[Tagging View Controller for Preservation](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/PreservingandRestoringState.html#//apple_ref/doc/uid/TP40007457-CH28-SW2)。
  
* （必需）告诉iOS如何创建或定位新的视图控制器在启动时期；参看[Restoring View Controllers at Launch Time](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/PreservingandRestoringState.html#//apple_ref/doc/uid/TP40007457-CH28-SW5)。
  
* （可选）对于每一个视图控制器，存储任何需要返回那个视图控制器给它的原始配置的特定的配置数据；参看[Encoding and Decoding Your View Controller's State](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/PreservingandRestoringState.html#//apple_ref/doc/uid/TP40007457-CH28-SW6)。
  
对于保存和恢复过程的综述，参看[App Programming Guide for iOS](https://developer.apple.com/library/ios/documentation/iPhone/Conceptual/iPhoneOSProgrammingGuide/Introduction/Introduction.html#//apple_ref/doc/uid/TP40007072)。
  
##为保存标记视图控制器
  
UIKit仅仅保存你告诉它要保存的视图控制器。每个视图控制器都有[restorationIdentifier](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instp/UIViewController/restorationIdentifier)属性，它的值默认为nil。设置那个属性为一个有效的字符串来告诉UIKit那个视图控制器和它的视图应该被保存。你能够在你的故事板文件中程序性地指定恢复标识符。
  
当指定恢复标识符的时候，记住所有在视图控制器层次中的父视图控制器也必须保存恢复标识符。在保存过程期间，UIKit从窗口的根视图控制器开始并且走过视图控制器层次。如果一个层次结构中的视图控制器没有一个恢复标识符，视图控制器和所有它的子视图控制器以及已呈现的视图控制器都被忽略。
  
####选择有效的恢复标识符
  
UIKit使用恢复标识符字符串来在稍后重建视图控制器，因此在代码中选择那些容易辨认的字符串。如果UIKit不能自动创建你的视图控制器中的某个，它会让你来创建它，给你提供视图控制器和其所有父视图控制器的标识符。这条标识符链表示了视图控制器的恢复路径，并且表现了你是怎样决定哪一个视图控制器正在被请求的。恢复路径起始于根视图控制器并且包括了每一向上可达的视图控制器以及被请求的视图控制器。
  
恢复标识符通常是视图控制器的类名。如果你在许多地方使用相同的类，你可能想要指定更多有意义的值。例如，你可能指定一个基于正在被视图控制器管理的数据的字符串。
  
恢复路径对于每个视图控制器必须是唯一的。如果一个容器视图控制器有两个子视图控制器，容器必须指定每一孩子一个唯一的恢复标识符。一些UIKit中的容器视图控制器自动消除子视图控制器的歧义，允许你使用同样的恢复标识符给每一个孩子。例如，[UINavigationController](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UINavigationController_Class/index.html#//apple_ref/occ/cl/UINavigationController)类给每个基于其在导航栈中的位置的孩子信息。有关一个给定的视图控制器行为的更多信息，参看相应类参考。
  
对于你如何使用恢复标识符和恢复路径来创建视图控制器的更多信息，参看[Restoring View Controllers at Launch Time](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/PreservingandRestoringState.html#//apple_ref/doc/uid/TP40007457-CH28-SW5)。
  
####排除视图控制器组
  
为了从恢复过程中排除一整组视图控制器，设定其父视图控制器的标识符为nil。图7-1 展示了在视图控制器层次中设定恢复标识符为nil的影响。保存数据的缺失阻止了视图控制器在稍后被恢复。
  
######图7-1 从自动恢复过程中排除视图控制器
  
![图7-1 从自动恢复过程中排除视图控制器](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/Art/state_vc_caveats_2x.png)
  
排除一个或多个视图控制器不会在随后的恢复中完全移除它们。在启动时期，任何作为你的应用程序默认设定的视图控制器仍旧被创建，正如图7-2所示。这些视图控制器在其默认配置中被重建，但它们仍旧被创建。
  
######图7-2 加载视图控制器的默认集合
  
![图7-2 加载视图控制器的默认集合](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/Art/state_vc_caveats_2_2x.png)
  
从一个自动保存过程中排除一个视图控制器不会阻止你手动地保存它。在恢复存档中保存视图控制器的引用保留了视图控制器和它的状态信息。例如，如果图7-1中的应用程序委托保存了导航控制器的三个孩子，它们的状态将被保存。在恢复期间，应用程序委托之后能重建那些视图控制器并且把它们压入导航控制器的栈中。
  
####保存一个视图控制器的视图
  
一些视图有一些额外的状态信息，那是与视图相关的但与父视图控制器无关。例如，一个滚动条视图有一个你想要保存的滚动位置。虽然视图控制器对提供的滚动视图的内容负责，但是滚动视图它自己对保存它的可视状态负责。
  
为了保存一个视图状态，做以下事情：
  
* 指定一个有效的字符串给视图的[restorationIndentifier](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIView_Class/index.html#//apple_ref/occ/instp/UIView/restorationIdentifier)属性。
  
* 从那些也有一个有效恢复标识符的视图控制器中使用视图。
  
* 对于表格视图和集合视图，指定一个采用了[UIDataSourceModelAssociation](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIDataSourceModelAssociation_protocol/index.html#//apple_ref/occ/intf/UIDataSourceModelAssociation)协议的数据源。
  
指定一个恢复标识符给一个视图告诉了UIKit，它将写入那个视图的状态到保存存档。当稍后视图控制器被恢复时，UIKit也恢复了任何有恢复标识符的视图的状态。
  
  
##在启动时恢复视图控制器
  
在启动时，UIKit尝试恢复你的应用程序到它之前的状态。在那时，UIKit让你的应用程序创建（或定位）包含了你保存的用户界面的视图控制器对象。当尝试定位视图控制器时，UIKit在下述命令中搜索：
  
1. 如果视图控制器有一个恢复类，UIKit让那个类来提供视图控制器。UIkit调用相关恢复类的[viewControllerWithRestorationIdentifierPath:coder:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewControllerRestoration_protocol/index.html#//apple_ref/occ/intfcm/UIViewControllerRestoration/viewControllerWithRestorationIdentifierPath:coder:)方法来检索视图控制器。如果那个方法返回nil，它被假定那个应用程序不想要重建视图控制器，并且UIKit停止寻找它。
  
2. 如果视图控制器没有恢复类，UIKit让应用程序委托来提供视图控制器。UIKit调用你的应用程序委托的[application:viewControllerWithRestorationIdentifierPath:coder:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIApplicationDelegate_Protocol/index.html#//apple_ref/occ/intfm/UIApplicationDelegate/application:viewControllerWithRestorationIdentifierPath:coder:)方法来寻找没有恢复类的视图控制器。如果那个方法返回nil，UIKit尝试隐式地寻找视图控制器。
  
3. 如果你的带有正确恢复路径的视图控制器已经存在，UIKit使用那个对象。如果你对应用程序在启动时（也许程序性地或者通过从一个视图板中加载它们），并且那些视图控制器有恢复标识符，UIKit基于它们的恢复路径隐式地找到它们。
  
4. 如果视图控制器最初从故事板中被加载，UIKit使用保存的信息来定位和创建它。UIKit保存了有关视图控制器的故事板的信息于恢复存档内部。在恢复时，UIKit使用那些信息来定位相同的故事板文件并且实例化相应的视图控制器，如果视图控制器没有通过其他方式被找到。
  
指定一个恢复类给一个视图控制器阻止了UIKit隐式地搜索那个视图控制器。使用一个恢复类给你更过的控制对于你是否真的想要恢复一个视图控制器。例如，你的viewControllerWithRestorationIdentifierPath:coder:方法能返回nil如果你的类定义那个视图控制器不应该被重建。当没有恢复类在场时，UIKit做它能做的所有事，为了找到或创建视图控制器并且恢复它。 
  
当使用一个恢复类的时候，你的viewControllerWithRestorationIdentifierPath:conder:方法应该创建一个新的类的实例，执行最小的初始化，并且返回结果对象。清单7-1展示了一个例子，你可以怎样使用这个方法来从一个故事板中加载一个视图控制器。应为视图控制器最初从故事板板被加载，这个方法使用[UIStateRestorationViewControllerStoryboardKey](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIStateRestoring_protocol/index.html#//apple_ref/c/data/UIStateRestorationViewControllerStoryboardKey)键来从存档中获得故事板。重点，这个方法不会尝试配置视图控制器的数据域。当视图控制器的状态被解码时那一步将稍后发生。
  
######清单7-1 在恢复期间创建一个新的视图控制器
  
    + (UIViewController*) viewControllerWithRestorationIdentifierPath:(NSArray *)identifierComponents
                          coder:(NSCoder *)coder {
       MyViewController* vc;
       UIStoryboard* sb = [coder decodeObjectForKey:UIStateRestorationViewControllerStoryboardKey];
       if (sb) {
          vc = (PushViewController*)[sb instantiateViewControllerWithIdentifier:@"MyViewController"];
          vc.restorationIdentifier = [identifierComponents lastObject];
          vc.restorationClass = [MyViewController class];
       }
        return vc;
    }
  
  
指定恢复标识符和恢复类是一个好习惯来采用，当手动重建视图控制器的时候。恢复这个恢复标识符最简单的方式便是抓取identifierComponents数组中最后的条目并且指定它给你的视图控制器。
  
对于在启动时从你的应用程序故事板文件中创建的对象，不要创建每个对象的新的实例。让UIKit隐式找到那些对象或者使用你的应用程序委托的application:viewControllerWithRestorationIddentifierPath:coder:方法来找到存在的对象。
  
  
##编码和解码你的视图控制器状态
  
对于
  
