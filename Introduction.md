#~~About Core Animation~~关于动画核心

> ~~Core Animation is a graphics rendering and animation infrastructure available on both iOS and OS X that you use to animate the views and other visual elements of your app. With Core Animation, most of the work required to draw each frame of an animation is done for you. All you have to do is configure a few animation parameters (such as the start and end points) and tell Core Animation to start. Core Animation does the rest, handing most of the actual drawing work off to the onboard graphics hardware to accelerate the rendering. This automatic graphics acceleration results in high frame rates and smooth animations without burdening the CPU and slowing down your app.~~

动画核心是你在IOS和OS X系统用来在app中生成视图动画和其他可视化元素的图形渲染和动画的基础设施。通过动画核心，绘制动画每个帧的绝大多数工作已经帮你完成。你需要做的就是修改动画的一些参数（比如说开始和结束的点）然后让动画核心开始工作。动画核心会帮你完成剩余的工作，将实际绘图
的工作传输到运行中的图像设备来加速渲染。这种自动的图形加速可以在提高帧率和动画平滑效果的同时避免对cpu产生更多的负担，使你的应用产生卡顿。


> ~~If you are writing iOS apps, you are using Core Animation whether you know it or not. And if you are writing OS X apps, you can take advantage of Core Animation with extremely little effort. Core Animation sits beneath AppKit and UIKit and is integrated tightly into the view workflows of Cocoa and Cocoa Touch. Of course, Core Animation also has interfaces that extend the capabilities exposed by your app’s views and give you more fine-grained control over your app’s animations.~~

如果你正在写ios应用，无论是否了解，你是真真切切地正在使用动画核心。如果你在写OS X的应用，你将可以轻松地从动画核心中获益。动画核心位于AppKit和UIKit之下，并且和Cocoa,Cocoa Touch的工作流紧密地集成在一起。当然，动画核心也提供相应的借口以便于你扩展你的应用的视图，让你能够更加自由的控制你的应用动画。

![](https://developer.apple.com/library/ios/documentation/Cocoa/Conceptual/CoreAnimation_guide/Art/ca_architecture_2x.png)
##简单看看

> You may never need to use Core Animation directly, but when you do you should understand the role that Core Animation plays as part of your app’s infrastructure.

你可能永远也不需要直接使用动画核心，但当你使用的时候，你会理解动画核心在你的应用中扮演的角色。

###~~Core Animation Manages Your App’s Content~~动画核心管理应用的内容
> ~~Core Animation is not a drawing system itself. It is an infrastructure for compositing and manipulating your app’s content in hardware. At the heart of this infrastructure are layer objects, which you use to manage and manipulate your content. A layer captures your content into a bitmap that can be manipulated easily by the graphics hardware. In most apps, layers are used as a way to manage the content of views but you can also create standalone layers depending on your needs.~~

动画核心本身不是一个绘图系统。它是一个在硬件层合成和操纵你应用内容的一个设施。这个设施的核心是你用来管理和操纵应用内容的图层对象。图层会将你应用的内容转化为能够在图形硬件中简单操作的位图。在多数应用中，图层用来管理视图的内容，但你也可以依据你的需要创建独立图层。


>**相关文章**: [动画核心基础](https://developer.apple.com/library/ios/documentation/Cocoa/Conceptual/CoreAnimation_guide/CoreAnimationBasics/CoreAnimationBasics.html#//apple_ref/doc/uid/TP40004514-CH2-SW3),[配置图层对象](https://developer.apple.com/library/ios/documentation/Cocoa/Conceptual/CoreAnimation_guide/SettingUpLayerObjects/SettingUpLayerObjects.html#//apple_ref/doc/uid/TP40004514-CH13-SW12)

###~~Layer Modifications Trigger Animations~~图层修改触发动画
> ~~Most of the animations you create using Core Animation involve the modification of the layer’s properties. Like views, layer objects have a bounds rectangle, a position onscreen, an opacity, a transform, and many other visually-oriented properties that can be modified. For most of these properties, changing the property’s value results in the creation of an implicit animation whereby the layer animates from the old value to the new value. You can also explicitly animate these properties in cases where you want more control over the resulting animation behavior.~~

你用动画核心创建的绝大多数动画都涉及到了图层属性的修改。

>**Relevant Chapters**:  [Animating Layer Content](https://developer.apple.com/library/ios/documentation/Cocoa/Conceptual/CoreAnimation_guide/CreatingBasicAnimations/CreatingBasicAnimations.html#//apple_ref/doc/uid/TP40004514-CH3-SW1), [Advanced Animation Tricks](https://developer.apple.com/library/ios/documentation/Cocoa/Conceptual/CoreAnimation_guide/AdvancedAnimationTricks/AdvancedAnimationTricks.html#//apple_ref/doc/uid/TP40004514-CH8-SW1),[ Layer Style Property Animations](https://developer.apple.com/library/ios/documentation/Cocoa/Conceptual/CoreAnimation_guide/LayerStyleProperties/LayerStyleProperties.html#//apple_ref/doc/uid/TP40004514-CH10-SW1), [Animatable Properties](https://developer.apple.com/library/ios/documentation/Cocoa/Conceptual/CoreAnimation_guide/AnimatableProperties/AnimatableProperties.html#//apple_ref/doc/uid/TP40004514-CH11-SW1)

###Layers Can Be Organized into Hierarchies
Layers can be arranged hierarchically to create parent-child relationships. The arrangement of layers affects the visual content that they manage in a way that is similar to views. The hierarchy of a set of layers that are attached to views mirrors the corresponding view hierarchy. You can also add standalone layers into a layer hierarchy to extend the visual content of your app beyond just your views.

>**Relevant Chapters**:[ Building a Layer Hierarchy](https://developer.apple.com/library/ios/documentation/Cocoa/Conceptual/CoreAnimation_guide/BuildingaLayerHierarchy/BuildingaLayerHierarchy.html#//apple_ref/doc/uid/TP40004514-CH6-SW2)

###Actions Let You Change a Layer’s Default Behavior
Implicit layer animations are achieved using action objects, which are generic objects that implement a predefined interface. Core Animation uses action objects to implement the default set of animations normally associated with layers. You can create your own action objects to implement custom animations or use them to implement other types of behaviors too. You then assign your action object to one of the layer’s properties. When that property changes, Core Animation retrieves your action object and tells it to perform its action.

>**Relevant Chapters**: [Changing a Layer’s Default Behavior](https://developer.apple.com/library/ios/documentation/Cocoa/Conceptual/CoreAnimation_guide/ReactingtoLayerChanges/ReactingtoLayerChanges.html#//apple_ref/doc/uid/TP40004514-CH7-SW1)

##How to Use This Document

This document is intended for developers who need more control over their app’s animations or who want to use layers to improve the drawing performance of their apps. This document also provides information about the integration between layers and views for both iOS and OS X. The integration between layers and views is different on iOS and OS X and understanding those differences is important to being able to create efficient animations.

##Prerequisites

You should already understand the view architecture of your target platform and be familiar with how to create view-based animations. If not, you should read one of the following documents:

For iOS apps, you should understand the view architecture described in [*View Programming Guide for iOS*](https://developer.apple.com/library/ios/documentation/WindowsViews/Conceptual/ViewPG_iPhoneOS/Introduction/Introduction.html#//apple_ref/doc/uid/TP40009503).

For OS X apps, you should understand the view architecture described in View Programming Guide.

##See Also

For examples of how to implement specific types of animations using Core Animation, see *Core Animation Cookbook*.