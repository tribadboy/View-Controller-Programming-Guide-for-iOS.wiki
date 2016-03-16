#**iOS视图控制器程序设计向导**
## **_视同控制器定义_**
## _**定义你的子类**_

***
  
你使用定制的[UIViewController](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/doc/uid/TP40006926-CH3)的子类来呈现你应用程序的内容。大多数自定义视图控制器都是内容视图控制器，那也是说，它们拥有自己的所有视图，并对这些视图中的数据负责。相比之下，容器视图控制器并不拥有它所有的视图；它的一些视图是由其他视图控制器管理的。定义内容和容器视图控制器的大多步骤都是相同的，并且在下面的章节中讨论。
  
对于内容视图控制器，最常见的父类如下：