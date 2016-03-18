#**iOS视图控制器程序设计向导**
## **_自适应和尺寸变化_**
## _**建立一个自适应界面**_

***自适应接口应响应的特点和尺寸的变化。在视图控制器级别，你使用特性来对要显示的内容和内容的布局进行粗级别的确定。例如，当尺寸类更改时，您可以选择更改视图属性、显示或隐藏视图，或显示一个完全不同的视图集。在做出这些大的决定之后，你可以使用尺寸改变来调整你的内容。
  
  
##适应特征改变
  
特性给你一种方式来根据不同的环境有所区别地配置你的应用程序，你可以用它们来做粗略调整到你的界面。大多数你做的有关特性的改变可以直接在你的故事板文件中操作，但是一些需要额外的代码。
  
###配置你的故事板来处理不同的尺寸类
  
界面生成器可以很容易地使你的界面适应不同的尺寸类。故事板编辑器包括了一些支持，为了在不同的尺寸配置中显示你的界面，为了在特定的配置中移除视图，为了指定不同的布局约束。您还可以创建用于传送不同大小级别图片的图像资产。使用这些工具，意味着你不需要以编程方式在运行时做同样的改变。相反，当目前的尺寸级别改变时，UIKit会自动更新你的界面。
　　
图13-1说明你在界面生成器（Interface Builder）中配置界面所使用的工具。尺寸级别视图控制改变你界面的外观。使用那个控制来看看你的界面如何找到一个给定的级别。个人观点，使用安装器控制配置不论是否存在一个为了给定的尺寸级别配置的视图。使用加号（+）按钮，在复选框的左边添加新配置。
  
######图13-1 针对不同的尺寸级别定制你的界面
  
![图13-1 针对不同的尺寸级别定制你的界面](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/Art/size_class_ib_setting_2x.png)
  
> NOTE
>   
> 卸载遗留在视图层次中的视图，可能会操作正常，但它们不出现在屏幕上。
  
图像资料是存储你的应用程序的图像资源的首选途径。每个图像资料包含同一幅图像的多个版本，每个版本都设计为一个特定的配置。除了给标准和Retina显示指定不同的图像，你可以给不同的水平和垂直尺寸级别指定不同的图像。当配置一个图像资料时，一个[UIImageView](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIImageView_Class/index.html#//apple_ref/occ/cl/UIImageView)对象自动选择与当前的大小和分辨率相关的图像。
  
图13-2显示图片资料的属性。改变宽度和高度属性给许多目录中的图片添加了位置。对于每个尺寸级别的组合，使用图片填补来这些位置。
  
######图13-2 对于不同尺寸级别配置图像资料
  
![图13-2 对于不同尺寸级别配置图像资料](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/Art/size_class_image_asset_2x.png)
  
##改变子视图控制器的特征
  
子视图控制器默认继承父视图控制器的属性。像尺寸级别属性，子视图控制器与父视图控制器具有相同的属性可能没什么意义。例如，在一个常规的环境视图控制器可能需要指定一个紧凑的尺寸类给一个或多个字视图控制器来反映减少的空间量。当实现一个容器视图控制器时，你修改字视图控制器的属性通过调用容器视图控制器的[setOverrideTraitCollection:forChildViewController:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instm/UIViewController/setOverrideTraitCollection:forChildViewController:)方法。
  
清单13-1说明如何创建一组新的特征并把它们与其子视图控制器相联系。你执行这个父视图控制器的代码，并只需要做一次。重写的属性保留在子视图控制器中直到你再次改变它们或直到你从你的视图控制器层次结构中移除了字视图控制器。
  
######清单13-1 改变字视图控制器的属性
  
    UITraitCollection* horizTrait =                [UITraitCollection      
                 traitCollectionWithHorizontalSizeClass:UIUserInterfaceSizeClassRegular];
    UITraitCollection* vertTrait = [UITraitCollection
                 traitCollectionWithVerticalSizeClass:UIUserInterfaceSizeClassCompact];
    UITraitCollection* childTraits = [UITraitCollection
                 traitCollectionWithTraitsFromCollections:@[horizTrait, vertTrait]];
 
    [self setOverrideTraitCollection:childTraits forChildViewController:self.childViewControllers[0]];   
  
当父视图控制器的属性改变时，子视图控制器继承了任何不回被其父视图控制器明确重写的属性。例如，当父视图的水平尺寸级别从常规变到紧凑时，在前面的例子中的子视图控制器保留其常规水平尺寸级别。然而，如果[displayScale](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UITraitCollection_ClassReference/index.html#//apple_ref/occ/instp/UITraitCollection/displayScale)属性变化，字视图控制器继承新值。
  
##呈现的视图控制器适应一个新风格
  
呈现的视图控制器在水平上常规和紧凑环境之间自动适应。当从一个水平上常规环境到紧凑环境转换时，UIKit默认改变了内置演示风格到[UiModalPresentationFullScreen](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/c/econst/UIModalPresentationFullScreen)。对于自定义呈现风格，你的演示控制器可以确定适应行为，并相应调整呈现。