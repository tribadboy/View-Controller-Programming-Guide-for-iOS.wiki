#**iOS视图控制器程序设计向导**
## **_展示和过渡_**
## _**创建自定义展示**_

***
  
UIKit分离了视图控制器的视图，从那个内容被呈现和显示在屏幕时。呈递的视图控制器是由一个潜在演示控制器对象管理，管理用于显示的视图控制器的视图的视觉风格。演示控制器可以做以下事情：
  
* 设定呈现的视图控制器的大小。
  
* 添加自定义视图来改变呈现内容的视觉外貌。
  
* 给它的任何定制的视图提供过渡动画。
  
* 在应用程序的环境中发生改变时适应呈现的视觉外貌。
  
UIKit给标准的呈现方式提供演示控制器。当你设置一个视图控制器的演示风格来UIModalPresentationCustom并且提供一个合适的过渡委托，UIKit使用您自定义的演示控制器代替。
  
  
##定制演示过程
  
当你呈现一个视图控制器其呈现方式是[UIModalPresentationCustom](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/c/econst/UIModalPresentationCustom)时，UIKit会寻找自定义演示控制器管理演示过程。随着演示的进行，UIKit调用演示控制器的方法，给其机会设置任何自定义视图并使其就位。
  
演示控制器工作在任何动画对象旁边来实现整体过渡。动画对象驱动视图控制器的内容放在屏幕上，并且演示控制器也处理一切。通常情况下，你的演示控制器驱动它自己的视图，但你也可以覆盖该演示控制器的[presentedView](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIPresentationController_class/index.html#//apple_ref/occ/instm/UIPresentationController/presentedView)方法让动画对象驱动那些视图的所有或某些。
  
在呈现期间，UIKit：
  
1. 调用过渡委托的[presentationControllerForPresentedViewController:presentingViewController:sourceViewController:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewControllerTransitioningDelegate_protocol/index.html#//apple_ref/occ/intfm/UIViewControllerTransitioningDelegate/presentationControllerForPresentedViewController:presentingViewController:sourceViewController:)方法来检索你定制的视图控制器。 
  
2. 为了动画和交互动画对象询问过渡委托（若有的话）。
  
3. 调用你的演示控制器的[presentationTransitionWillBegin](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIPresentationController_class/index.html#//apple_ref/occ/instm/UIPresentationController/presentationTransitionWillBegin)方法。你对这个方法的实现应该添加任何自定义视图给视图层次结构并且给那些视图配置动画。
  
4. 从你的演示控制器中得到[presentedView](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIPresentationController_class/index.html#//apple_ref/occ/instm/UIPresentationController/presentedView)。通过该方法返回的是视图被animator对象就位。通常情况下，此方法返回呈递的视图控制器的根视图。如有需要，你的演示控制器可以用自定义背景视图替换那个视图。如果你指定一个不同的视图，你必须将呈现的视图控制器的根视图嵌入到你的视图层次结构中。
  
5. 执行过渡动画。过渡动画包括了由动画对象和任何你配置的动画创建的一个主题为了运行在主动画的旁边。有关过渡动画的信息，参看[The Transition Animation Sequence](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/CustomizingtheTransitionAnimations.html#//apple_ref/doc/uid/TP40007457-CH16-SW2)。在动画期间，UIKit调用你的演示控制器的[containerViewWillLayoutSubviews](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIPresentationController_class/index.html#//apple_ref/occ/instm/UIPresentationController/containerViewWillLayoutSubviews)和[containerViewDidLayoutSubviews](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIPresentationController_class/index.html#//apple_ref/occ/instm/UIPresentationController/containerViewDidLayoutSubviews)方法以致于你能够调整你的自定义的视图的布局，如有需要。
  
6. 当过渡动画节后时调用[presentationTransitionDidEnd](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIPresentationController_class/index.html#//apple_ref/occ/instm/UIPresentationController/presentationTransitionDidEnd:)方法。
  
在消除期间，UIKit：
  
1. 从当前可见的视图控制器中获得你的自定义的演示控制器。
  
2. 为了动画和交互动画对象询问过渡委托（若有的话）。
  
3. 调用你的演示控制器的[dismissalTransitionWillBegin](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIPresentationController_class/index.html#//apple_ref/occ/instm/UIPresentationController/dismissalTransitionWillBegin)方法。你对于这个方法的实现应该添加自定义视图于视图层次之中，并且配置那些视图的动画。
  
4. 从你的演示控制器中获得已有的[presentedView](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIPresentationController_class/index.html#//apple_ref/occ/instm/UIPresentationController/presentedView)。
  
5. 执行过渡动画。过渡动画包括了由动画对象和任何你配置的动画创建的一个主题为了运行在主动画的旁边。有关过渡动画的信息，参看[The Transition Animation Sequence](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/CustomizingtheTransitionAnimations.html#//apple_ref/doc/uid/TP40007457-CH16-SW2)。在动画期间，UIKit调用你的演示控制器的[containerViewWillLayoutSubviews](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIPresentationController_class/index.html#//apple_ref/occ/instm/UIPresentationController/containerViewWillLayoutSubviews)和[containerViewDidLayoutSubviews](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIPresentationController_class/index.html#//apple_ref/occ/instm/UIPresentationController/containerViewDidLayoutSubviews)方法以致于你能够调整你的自定义的视图的布局，如有需要。
  
6. 当过渡结束时调用[dismissalTransitionDidEnd：](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIPresentationController_class/index.html#//apple_ref/occ/instm/UIPresentationController/dismissalTransitionDidEnd:)方法。
  
在演示过程中，你的演示控制器的[frameOfPresentedViewInContainerView](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIPresentationController_class/index.html#//apple_ref/occ/instm/UIPresentationController/frameOfPresentedViewInContainerView)和presentedView方法可能被调用基础，因此你的实现应该尽可能快的返回。不仅如此，你的presentedView方法的实现应该不去尝试建立视图层次。视图层次应该在方法被调用时已经被配置。
  
  
##创建一个自定义演示控制器
  
要实现一个自定义的样式，子类uipresentationcontroller和添加代码来创建视图和动画为了你的演示。当创建自定义演示控制器时，考虑以下问题：
  
* 你想要添加什么视图？
  
* 你想怎样驱动屏幕上额外的视图？
  
* 呈现的视图控制器的大小应该是多少？
  
* 演示该怎样在水平常规和水平紧凑间适应？
  
* 当演示结束时呈现的视图控制器的视图应该被移除么？
  
这些决定需要重写UIPresentationController类的不同方法。
  
####设定呈现的视图控制器的框架
  
您可以修改所呈现的视图控制器的矩形框架，以便它只填充可用空间的一部分。默认情况下，一个提交的视图控制器的大小来完全填充容器视图的框架。为了改变矩形框架，覆盖你的演示控制器的[frameOfPresentedViewInContainerView](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIPresentationController_class/index.html#//apple_ref/occ/instm/UIPresentationController/frameOfPresentedViewInContainerView)方法。清单11-1显示了一个例子：框架被改变仅覆盖了容器视图的右半边。在这种情况下，演示控制器使用背景调光视图来覆盖容器的另一半。
  
######清单11-1 改变提交的视图控制器的框架
  
    - (CGRect)frameOfPresentedViewInContainerView {
        CGRect presentedViewFrame = CGRectZero;
        CGRect containerBounds = [[self containerView] bounds];
 
        presentedViewFrame.size = CGSizeMake(floorf(containerBounds.size.width / 2.0),
                                         containerBounds.size.height);
        presentedViewFrame.origin.x = containerBounds.size.width -
                                    presentedViewFrame.size.width;
        return presentedViewFrame;
    }
  
####管理和驱动定制视图
  
自定义演示通常涉及向所呈现内容添加自定义视图。使用自定义视图来实现纯粹的视觉装饰或使用它们给演示增添实践行为。例如，一个背景视图可能包括手势识别来跟踪在呈现内容外边界的特定行为。
  
演示控制器负责创建和管理与其演示相关联的所有自定义视图。通常，在您的演示控制器的初始化过程中创建自定义视图。列表11-2显示一个自定义视图控制器（创建自己的调光视图）的初始化方法。这种方法创建的视图，并执行一些最低配置。
  
######列表11-2 初始化演示控制器
  
    - (instancetype)initWithPresentedViewController:(UIViewController *)presentedViewController
                    presentingViewController:(UIViewController *)presentingViewController {
        self = [super initWithPresentedViewController:presentedViewController
                         presentingViewController:presentingViewController];
        if(self) {
            // Create the dimming view and set its initial appearance.
            self.dimmingView = [[UIView alloc] init];
            [self.dimmingView setBackgroundColor:[UIColor colorWithWhite:0.0 alpha:0.4]];
            [self.dimmingView setAlpha:0.0];
        }
        return self;
    }
  
你使用presentationTransitionWillBegin方法在屏幕上驱动定制视图。在该方法中，设定您的自定义视图并将它们添加到容器视图中，正如清单11-3所示。使用已呈现的或正在呈现的视图控制器的过渡协调器来创建任何动画。在该方法中不要修改已呈现的视图控制器的视图。该动画对象负责驱动已呈现的视图控制器置于矩形框架之中，该矩形由你的frameOfPresentedViewInContainerView方法返回。
  
######清单11-3 驱动屏幕上的调光视图
  
    - (void)presentationTransitionWillBegin {
        // Get critical information about the presentation.
        UIView* containerView = [self containerView];
        UIViewController* presentedViewController = [self presentedViewController];
     
        // Set the dimming view to the size of the container's
        // bounds, and make it transparent initially.
        [[self dimmingView] setFrame:[containerView bounds]];
        [[self dimmingView] setAlpha:0.0];
     
        // Insert the dimming view below everything else.
        [containerView insertSubview:[self dimmingView] atIndex:0];
     
        // Set up the animations for fading in the dimming view.
        if([presentedViewController transitionCoordinator]) {
            [[presentedViewController transitionCoordinator]
                   animateAlongsideTransition:^(id<UIViewControllerTransitionCoordinatorContext>
                                                context) {
                // Fade in the dimming view.
                [[self dimmingView] setAlpha:1.0];
            } completion:nil];
        }
        else {
            [[self dimmingView] setAlpha:1.0];
        }
    }
  
  
在演示结束时，用presentationTransitionDidEnd：方法处理由于演示的取消造成的清理。一个交互式的动画对象可能在其临界条件不满足时取消过渡。当这种情况发生时，UIKit用NO值调用presentationTransitionDidEnd：方法。当一个取消发生时，删除任何你在演示开始阶段添加的自定义视图并且返回任何其他视图给它们之前的配置，如清单11-4所示。
  
######清单11-4 处理一个已取消的演示
  
    - (void)presentationTransitionDidEnd:(BOOL)completed {
        // If the presentation was canceled, remove the dimming view.
        if (!completed)
            [self.dimmingView removeFromSuperview];
    }
  
当视图控制器被解除时，使用dismissaltTansitionDidEnd：方法从视图层次结构中删除您的自定义视图。如果你想让你的视图消失，用dismissalTransitionDidEnd方法设置那些动画。清单11-5显示了这些方法的实现来移除之前例子中的调光视图。总是检查dismissalTransitionDidEnd方法的参数来看是否解除是成功的或是取消的。
  
######清单11-5 解除演示的视图
  
    - (void)dismissalTransitionWillBegin {
        // Fade the dimming view back out.
        if([[self presentedViewController] transitionCoordinator]) {
            [[[self presentedViewController] transitionCoordinator]
               animateAlongsideTransition:^(id<UIViewControllerTransitionCoordinatorContext>
                                            context) {
                [[self dimmingView] setAlpha:0.0];
            } completion:nil];
        }
        else {
            [[self dimmingView] setAlpha:0.0];
        }
    }
 
    - (void)dismissalTransitionDidEnd:(BOOL)completed {
        // If the dismissal was successful, remove the dimming view.
        if (completed)
            [self.dimmingView removeFromSuperview];
    }
  
  
##把你的演示控制器出售个UIKit
  
当呈现一个演示控制器时，使用你自定义的演示控制器做下述事情来显示它：
  
* 设定已呈现的视图控制器的[modalPresentationStyle](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instp/UIViewController/modalPresentationStyle)属性来给UIModalPresentationCustom。
  
* 给已呈现的视图控制器的[transitioningDelegate](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instp/UIViewController/transitioningDelegate)属性指定一个过渡委托。
  
* 实现过渡委托中的[presentationControllerForPresentedViewController:presentingViewController:sourceViewController:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewControllerTransitioningDelegate_protocol/index.html#//apple_ref/occ/intfm/UIViewControllerTransitioningDelegate/presentationControllerForPresentedViewController:presentingViewController:sourceViewController:)方法。
  
UIKit调用你的过渡委托的presentationControllerForPresentedViewController:presentingViewController:sourceViewController:方法你当它需要你的演示控制器的时候。你对这个方法的实现应该如清单11-6显示的那个一样简单。简单地创建您的演示控制器，配置它，并返回它。如果你从这个方法返回nil，UIKit使用全屏幕演示风格呈现这个视图控制器。
  
######清单11-6 创建一个自定义演示控制器
  
    - (UIPresentationController *)presentationControllerForPresentedViewController:
                                     (UIViewController *)presented
             presentingViewController:(UIViewController *)presenting
                sourceViewController:(UIViewController *)source {
     
        MyPresentationController* myPresentation = [[MyPresentationController]
           initWithPresentedViewController:presented presentingViewController:presenting];
     
        return myPresentation;
    }
  
  
##适应不同的尺寸类
  
当在屏幕上演示时，UIKit通知您的演示控制器当改变发生在基本特征或容器的视图大小上时。这种变化通常发生在一个设备旋转时，但也可能会出现在其他时间。您可以使用特性和尺寸通知来调整您演示的自定义视图，并适当地更新您的演示样式。
  
有关如何适应新的特征和尺寸的更多信息，请参看[Building an Adaptive Interface](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/BuildinganAdaptiveInterface.html#//apple_ref/doc/uid/TP40007457-CH32-SW1)。
  
  
[<div align="right">上一篇：定制过渡动画</div>](https://github.com/tribadboy/View-Controller-Programming-Guide-for-iOS/wiki/Customizing-the-Transition-Aninations)
[<div align="right">下一篇：自适应模型　</div>](https://github.com/tribadboy/View-Controller-Programming-Guide-for-iOS/wiki/The-Adaptive-Model)
  