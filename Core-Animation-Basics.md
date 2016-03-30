#核心动画基础

> Core Animation provides a general purpose system for animating views and other visual elements of your app. Core Animation is not a replacement for your app’s views. Instead, it is a technology that integrates with views to provide better performance and support for animating their content. It achieves this behavior by caching the contents of views into bitmaps that can be manipulated directly by the graphics hardware. In some cases, this caching behavior might require you to rethink how you present and manage your app’s content, but most of the time you use Core Animation without ever knowing it is there. In addition to caching view content, Core Animation also defines a way to specify arbitrary visual content, integrate that content with your views, and animate it along with everything else.

核心动画为你应用中的动画视图以及其他可视元素提供了通用系统。核心动画并不是应用视图的替代，而是与视图一起为动画提供更好表现的技术。它通过缓存视图的内容将其转化为位图使其能够直接被图像设备操作。在某些情况下，这种缓存行为可能会让你重新考虑如何表现管理你的应用的内容，但多数情况下你都是在毫不知情的情况下使用核心动画。除了缓存视图内容，核心动画也定义了一种指定任意视频内容的方式，将其与你的视图整合，然后和其他的的一切动画化。


> You use Core Animation to animate changes to your app’s views and visual objects. Most changes relate to modifying the properties of your visual objects. For example, you might use Core Animation to animate changes to a view’s position, size, or opacity. When you make such a change, Core Animation animates between the current value of the property and the new value you specify. You would typically not use Core Animation to replace the content of a view 60 times a second, such as in a cartoon. Instead, you use Core Animation to move a view’s content around the screen, fade that content in or out, apply arbitrary graphics transformations to the view, or change the view’s other visual attributes.

你使用核心动画来改变应用的视图及可视物体的画面。大多数都与改变你的可视物体的属性相关。比如说，你可能会使用核心动画来改变一个视图的位置，尺寸或者透明度。当你做出这个改动的时候，核心动画会在当前值和新设定的值当中滑动。你一般不会使用核心动画取代60HZ刷新的视图内容，比如说在动画里。然而，你会使用核心动画将一个视图的内容在屏幕中移动，让内容渐入或渐出，对这个视图进行任意的图形变换，或者是改变这个视图的其他可视参数。

##图层为绘图及动画提供了基础

> Layer objects are 2D surfaces organized in a 3D space and are at the heart of everything you do with Core Animation. Like views, layers manage information about the geometry, content, and visual attributes of their surfaces. Unlike views, layers do not define their own appearance. A layer merely manages the state information surrounding a bitmap. The bitmap itself can be the result of a view drawing itself or a fixed image that you specify. For this reason, the main layers you use in your app are considered to be model objects because they primarily manage data. This notion is important to remember because it affects the behavior of animations.

图层是在3D空间中管理的2D平面，并且是核心动画的心脏。就像视图一样，图层管理了几何、内容以及平面可视参数的信息。和视图不一样的是，图层并不定义它们各自的外观。图层仅仅管理了位图的状态信息。这个位图可以是视图绘制的结果，也可以是你指定的一个图片。因此，你在应用中使用的主要图层被视为模型，因为它们主要管理数据。这个概念理应被牢记，因为它影响了动画的行为。

###基于图层的绘图模型
> Most layers do not do any actual drawing in your app. Instead, a layer captures the content your app provides and caches it in a bitmap, which is sometimes referred to as the backing store. When you subsequently change a property of the layer, all you are doing is changing the state information associated with the layer object. When a change triggers an animation, Core Animation passes the layer’s bitmap and state information to the graphics hardware, which does the work of rendering the bitmap using the new information, as shown in Figure 1-1. Manipulating the bitmap in hardware yields much faster animations than could be done in software.

你的应用中多数图层并不直接做绘图工作。相反，图层抓取你的应用提供的内容并且将他们缓存在位图中，这有时候被称为“回存”。当你随后改变图层的一个属性，你做的一切事情都是在改变跟这个图层对象相关的状态信息。当一个改变触发了动画，核心动画会将图层的位图和状态信息传到图像设备，然后使用这些新信息渲染，如图1-1所示。在硬件中操作位图会比在软件中产生更加快的动画。


![How Core Animation draws content](https://developer.apple.com/library/ios/documentation/Cocoa/Conceptual/CoreAnimation_guide/Art/basics_layer_rendering_2x.png)
*Figure 1-1  核心动画绘图的方式*

> Because it manipulates a static bitmap, layer-based drawing differs significantly from more traditional view-based drawing techniques. With view-based drawing, changes to the view itself often result in a call to the view’s drawRect: method to redraw content using the new parameters. But drawing in this way is expensive because it is done using the CPU on the main thread. Core Animation avoids this expense by whenever possible by manipulating the cached bitmap in hardware to achieve the same or similar effects.

因为它操作的是静态的位图， 基于图层的绘图和传统的基于视图的绘图技术有显著的不同。在基于视图的绘图中，对视图的改变常常会调用这个视图的绘图方法：使用新的参数来调用重绘内容。但是用这种方式代价高，因为它在主线程中占用了cpu的资源。核心动画则避免了这个开销，方法是尽可能地操作在硬件中的缓存位图来达到相同或相似的效果。

> Although Core Animation uses cached content as much as possible, your app must still provide the initial content and update it from time to time. There are several ways for your app to provide a layer object with content, which are described in detail in Providing a Layer’s Contents.

虽然核心动画尽可能地使用了缓存的内容，你的应用仍必须提供初始内容并且不断地更新它。有好几种方法让你的应用为图层对象提供内容，这些会在提供图层内容[Providing a Layer's Contents](https://developer.apple.com/library/ios/documentation/Cocoa/Conceptual/CoreAnimation_guide/SettingUpLayerObjects/SettingUpLayerObjects.html#//apple_ref/doc/uid/TP40004514-CH13-SW4)中详细介绍。


###基于图层的动画
> The data and state information of a layer object is decoupled from the visual presentation of that layer’s content onscreen. This decoupling gives Core Animation a way to interpose itself and animate the change from the old state values to new state values. For example, changing a layer’s position property causes Core Animation to move the layer from its current position to the newly specified position. Similar changes to other properties cause appropriate animations. Figure 1-2 illustrates a few of the types of animations you can perform on layers. For a list of layer properties that trigger animations, see Animatable Properties.

图层对象的数据以及状态信息和屏幕上图层内容的可视化表现是分离开来的。这种分离让核心动画能够干预自身并且动画化从旧状态值到新状态值的改变。举个例子，改变一个图层的位置属性会让核心动画将图层从它当前的位置移动到新设定的位置。对其他属性的类似修改也会产生相对应的动画。图1-2阐述了一些你能对图层作的动画种类。要获得触发动画的图层属性列表，参照[Animatable Properties](https://developer.apple.com/library/ios/documentation/Cocoa/Conceptual/CoreAnimation_guide/AnimatableProperties/AnimatableProperties.html#//apple_ref/doc/uid/TP40004514-CH11-SW1)


![Examples of animations you can perform on layers](https://developer.apple.com/library/ios/documentation/Cocoa/Conceptual/CoreAnimation_guide/Art/basics_animation_types_2x.png)
*Figure 1-2 你能对图层所做的动画例子*

> During the course of an animation, Core Animation does all of the frame-by-frame drawing for you in hardware. All you have to do is specify the start and end points of the animation and let Core Animation do the rest. You can also specify custom timing information and animation parameters as needed; however, Core Animation provides suitable default values if you do not.
For more information about how to initiate animations and configure animation parameters, see Animating Layer Content.

在动画过程中，核心动画为你完成了硬件中的层层框架下的绘图工作。你需要做的就是设定动画开始和结束的点，然后让核心动画帮你完成剩下的工作。你也可以根据需要自定义事件信息以及动画的参数；另一方面，如果你不想要自己设置的话，核心动画也为你提供了合适的默认设置。
想要更多关于初始化动画以及设置动画参数的信息，请参考[让图层内容动起来](https://developer.apple.com/library/tvos/documentation/Cocoa/Conceptual/CoreAnimation_guide/CreatingBasicAnimations/CreatingBasicAnimations.html#//apple_ref/doc/uid/TP40004514-CH3-SW1)

##图层对象定义他们自己的几何体

> One of the jobs of a layer is to manage the visual geometry for its content. The visual geometry encompasses information about the bounds of that content, its position on the screen, and whether the layer has been rotated, scaled, or transformed in any way. Like a view, a layer has frame and bounds rectangles that you can use to position the layer and its content. Layers also have other properties that views do not have, such as an anchor point, which defines the point around which manipulations occur. The way you specify some aspects of layer geometry also differs from how you specify that information for a view.

图层的其中一个工作就是管理它的内容的可视化几何体，这些可视的几何体管理了内容的边界，在屏幕中的位置，以及图层是否进行过旋转、缩放、平移等操作。就和视图一样，图层有一个矩形的框架和边界限定了你放图层和它的内容的位置。图层也有其他一些视图没有的属性，比如说锚点——一个定义操作产生位置的点。你配置图层几何体的一些属性的方法也和你设置视图信息的方法有些不同。

###图层使用两种类型的坐标系统
> Layers make use of both point-based coordinate systems and unit coordinate systems to specify the placement of content. Which coordinate system is used depends on the type of information being conveyed. Point-based coordinates are used when specifying values that map directly to screen coordinates or must be specified relative to another layer, such as for the layer’s position property. Unit coordinates are used when the value should not be tied to screen coordinates because it is relative to some other value. For example, the layer’s anchorPoint property specifies a point relative to the bounds of the layer itself, which can change.

图层可以使用基于点的坐标系统以及基于单位的坐标系统来标记内容的位置。使用的坐标系统的类型取决于当前正在传输的信息。基于点的坐标通常用在那些将数值与屏幕上的像素点直接对应或者是必须指定与另一个图层的相对位置的情况，比如说图层的位置属性。单位坐标会用在那些数值因为与其他数值相关而不应该与屏幕像素点绑定的情况。举个例子，图层的锚点属性设定了一个与图层边界相关的点，这个点通常是可以改变的。

> Among the most common uses for point-based coordinates is to specify the size and position of the layer, which you do using the layer’s bounds and position properties. The bounds defines the coordinate system of the layer itself and encompasses the layer’s size on the screen. The position property defines the location of the layer relative to its parent’s coordinate system. Although layers have a frame property, that property is actually derived from the values in the bounds and position properties and is used less frequently.

基于点的坐标会通常用来指定图层的尺寸和位置，这些情况下你使用了图层的边界和位置属性。这个边界定义了图层自己的坐标系统并且包含了图层在屏幕中尺寸。位置属性定义了这个图层相对于它的父图层坐标系统的位置。虽然图层有一个框架属性，那个属性实际上是从边界和位置属性的数值推导出来的，因此不太常用。

> The orientation of a layer’s bounds and frame rectangles always matches the default orientation of the underlying platform. Figure 1-3 shows the default orientations of the bounds rectangle on both iOS and OS X. In iOS, the origin of the bounds rectangle is in the top-left corner of the layer by default, and in OS X it is in the bottom-left corner. If you share Core Animation code between iOS and OS X versions of your app, you must take such differences into consideration.

图层边界和框架矩形的方向总是和底层平台默认的方向匹配。图1-3展示了ios和ox x平台下边界矩形的默认方向。在ios中，初始的边界矩形默认位于图层的左上角，在os x中则是左下角。如果你需要在ios和os x系统中共享核心动画的代码，你必须考虑这方面的差异。

![The default layer geometries for ios and os x](https://developer.apple.com/library/tvos/documentation/Cocoa/Conceptual/CoreAnimation_guide/Art/layer_coords_bounds_2x.png)
*Figure 1-3  iOS 和 OS X 的默认几何*

> One thing to note in Figure 1-3 is that the position property is located in the middle of the layer. That property is one of several whose definition changes based on the value in the layer’s anchorPoint property. The anchor point represents the point from which certain coordinates originate and is described in more detail in Anchor Points Affect Geometric Manipulations.

在图1-3中应该注意的是位置属性实际上位于图层的中央。这个属性是根据图层[锚点](https://developer.apple.com/library/tvos/documentation/GraphicsImaging/Reference/CALayer_class/index.html#//apple_ref/occ/instp/CALayer/anchorPoint)属性值改变定义的几个属性之一。锚点表示了一个特定坐标系产生的起始点，更多详情请参考[锚点影响几何手法](https://developer.apple.com/library/tvos/documentation/Cocoa/Conceptual/CoreAnimation_guide/CoreAnimationBasics/CoreAnimationBasics.html#//apple_ref/doc/uid/TP40004514-CH2-SW17)

> The anchor point is one of several properties that you specify using the unit coordinate system. Core Animation uses unit coordinates to represent properties whose values might change when the layer’s size changes. You can think of the unit coordinates as specifying a percentage of the total possible value. Every coordinate in the unit coordinate space has a range of 0.0 to 1.0. For example, along the x-axis, the left edge is at the coordinate 0.0 and the right edge is at the coordinate 1.0. Along the y-axis, the orientation of unit coordinate values changes depending on the platform, as shown in Figure 1-4.

锚点是几个使用单位坐标系统来指定的属性之一。核心动画使用单位坐标系来表示那些会随着图层尺寸改变的属性。你可以认为单元格坐标系指定了数值的百分比。在单位坐标系中的每一个坐标的数值在0.0到1.0之间。比如，在x轴上，左边界是0.0，右边界是1.0.在y轴上，方向则会依据平台改变。如图1-4所示。

![默认方向](https://developer.apple.com/library/tvos/documentation/Cocoa/Conceptual/CoreAnimation_guide/Art/layer_coords_unit_2x.png)
*Figure 1-4  iOS 和 OS X 中的默认单位坐标系*


> Note: Until OS X 10.8, the geometryFlipped property was a way to change the default orientation of a layer’s y-axis when needed. Use of this property was sometimes necessary to correct the orientation of a layer when flip transforms were in involved. For example, if a parent view used a flip transform, the contents of its child views (and their corresponding layers) would often be inverted. In such cases, setting the geometryFlipped property of the child layers to YES was an easy way to correct the problem. In OS X 10.8 and later, AppKit manages this property for you and you should not modify it. For iOS apps, it is recommended that you do not use the geometryFlipped property at all.

**注意：**直到OS X 10.8,[几何翻转](https://developer.apple.com/library/tvos/documentation/GraphicsImaging/Reference/CALayer_class/index.html#//apple_ref/occ/instp/CALayer/geometryFlipped)属性都是一个改变y轴默认方向的方法。使用这个属性在翻转变换产生的时候有时必须匹配图层的方向。举个例子：当一个父视图使用了翻转变换，它的子视图（还有对应的图层）也会经常反过来。在某些情况下，设定子图层的`几何翻转`属性为[YES](https://developer.apple.com/library/tvos/documentation/Cocoa/Reference/ObjCRuntimeRef/index.html#//apple_ref/doc/c_ref/YES)通常是个简单的方法。从OS X 10.8开始，AppKit 会帮你管理这个属性，你不再需要自己修改它。对于ios设备，我们推荐你完全不要使用`几何翻转`属性。


> All coordinate values, whether they are points or unit coordinates are specified as floating-point numbers. The use of floating-point numbers allows you to specify precise locations that might fall between normal coordinate values. The use of floating-point values is convenient, especially during printing or when drawing to a Retina display where one point might be represented by multiple pixels. Floating-point values allow you to ignore the underlying device resolution and just specify values at the precision you need.

所有的坐标值，无论是点坐标还是单位坐标都是用浮点数表示的。浮点数会使你指定一个落在像素点之间的位置。浮点数的使用非常方便，特别是打印或者是在用多个像素表示一个点的Retina屏幕上绘图的时候。浮点数让你能够忽视底层设备的解析，你只需要根据你需要的精度设置数值。

Anchor Points Affect Geometric Manipulations
Geometry related manipulations of a layer occur relative to that layer’s anchor point, which you can access using the layer’s anchorPoint property. The impact of the anchor point is most noticeable when manipulating the position or transform properties of the layer. The position property is always specified relative to the layer’s anchor point, and any transformations you apply to the layer occur relative to the anchor point as well.

Figure 1-5 demonstrates how changing the anchor point from its default value to a different value affects the position property of a layer. Even though the layer has not moved within its parents’ bounds, moving the anchor point from the center of the layer to the layer’s bounds origin changes the value in the position property.

Figure 1-5  How the anchor point affects the layer’s position property

Figure 1-6 shows how changing the anchor point affects transforms applied to the layer. When you apply a rotation transform to the layer, the rotations occur around the anchor point. Because the anchor point is set to the middle of the layer by default, this normally creates the kind of rotation behavior that you would expect. However, if you change the anchor point, the results of the rotation are different.

Figure 1-6  How the anchor point affects layer transformations

Layers Can Be Manipulated in Three Dimensions
Every layer has two transform matrices that you can use to manipulate the layer and its contents. The transform property of CALayer specifies the transforms that you want to apply both to the layer and its embedded sublayers. Normally you use this property when you want to modify the layer itself. For example, you might use that property to scale or rotate the layer or change its position temporarily. The sublayerTransform property defines additional transformations that apply only to the sublayers and is used most commonly to add a perspective visual effect to the contents of a scene.

Transforms work by multiplying coordinate values through a matrix of numbers to get new coordinates that represent the transformed versions of the original points. Because Core Animation values can be specified in three dimensions, each coordinate point has four values that must be multiplied through a four-by-four matrix, as shown in Figure 1-7. In Core Animation, the transform in the figure is represented by the CATransform3D type. Fortunately, you do not have to modify the fields of this structure directly to perform standard transformations. Core Animation provides a comprehensive set of functions for creating scale, translation, and rotation matrices and for doing matrix comparisons. In addition to manipulating transforms using functions, Core Animation extends key-value coding support to allow you to modify a transform using key paths. For a list of key paths you can modify, see CATransform3D Key Paths.

Figure 1-7  Converting a coordinate using matrix math

Figure 1-8 shows the matrix configurations for some of the more common transformations you can make. Multiplying any coordinate by the identity transform returns the exact same coordinate. For other transformations, how the coordinate is modified depends entirely on which matrix components you change. For example, to translate along the x-axis only, you would supply a nonzero value for the tx component of the translation matrix and leave the ty and tz values to 0. For rotations, you would provide the appropriate sine and cosine values of the target rotation angle.

Figure 1-8  Matrix configurations for common transformations

For information about the functions you use to create and manipulate transforms, see Core Animation Function Reference.

Layer Trees Reflect Different Aspects of the Animation State

An app using Core Animation has three sets of layer objects. Each set of layer objects has a different role in making the content of your app appear onscreen:

Objects in the model layer tree (or simply “layer tree”) are the ones your app interacts with the most. The objects in this tree are the model objects that store the target values for any animations. Whenever you change the property of a layer, you use one of these objects.
Objects in the presentation tree contain the in-flight values for any running animations. Whereas the layer tree objects contain the target values for an animation, the objects in the presentation tree reflect the current values as they appear onscreen. You should never modify the objects in this tree. Instead, you use these objects to read current animation values, perhaps to create a new animation starting at those values.
Objects in the render tree perform the actual animations and are private to Core Animation.
Each set of layer objects is organized into a hierarchical structure like the views in your app. In fact, for an app that enables layers for all of its views, the initial structure of each tree matches the structure of the view hierarchy exactly. However, an app can add additional layer objects—that is, layers not associated with a view—into the layer hierarchy as needed. You might do this in situations to optimize your app’s performance for content that does not require all the overhead of a view. Figure 1-9 shows the breakdown of layers found in a simple iOS app. The window in the example contains a content view, which itself contains a button view and two standalone layer objects. Each view has a corresponding layer object that forms part of the layer hierarchy.

Figure 1-9  Layers associated with a window

For every object in the layer tree, there is a matching object in the presentation and render trees, as shown in Figure 1-10. As was previously mentioned, apps primarily work with objects in the layer tree but may at times access objects in the presentation tree. Specifically, accessing the presentationLayer property of an object in the layer tree returns the corresponding object in the presentation tree. You might want to access that object to read the current value of a property that is in the middle of an animation.

Figure 1-10  The layer trees for a window

Important: You should access objects in the presentation tree only while an animation is in flight. While an animation is in progress, the presentation tree contains the layer values as they appear onscreen at that instant. This behavior differs from the layer tree, which always reflects the last value set by your code and is equivalent to the final state of the animation.
The Relationship Between Layers and Views

Layers are not a replacement for your app’s views—that is, you cannot create a visual interface based solely on layer objects. Layers provide infrastructure for your views. Specifically, layers make it easier and more efficient to draw and animate the contents of views and maintain high frame rates while doing so. However, there are many things that layers do not do. Layers do not handle events, draw content, participate in the responder chain, or do many other things. For this reason, every app must still have one or more views to handle those kinds of interactions.

In iOS, every view is backed by a corresponding layer object but in OS X you must decide which views should have layers. In OS X v10.8 and later, it probably makes sense to add layers to all of your views. However, you are not required to do so and can still disable layers in cases where the overhead is unwarranted and unneeded. Layers do increase your app’s memory overhead somewhat but their benefits often outweigh the disadvantage, so it is always best to test the performance of your app before disabling layer support.

When you enable layer support for a view, you create what is referred to as a layer-backed view. In a layer-backed view, the system is responsible for creating the underlying layer object and for keeping that layer in sync with the view. All iOS views are layer-backed and most views in OS X are as well. However, in OS X, you can also create a layer-hosting view, which is a view where you supply the layer object yourself. For a layer-hosting view, AppKit takes a hands off approach with managing the layer and does not modify it in response to view changes.

Note: For layer-backed views, it is recommended that you manipulate the view, rather than its layer, whenever possible. In iOS, views are just a thin wrapper around layer objects, so any manipulations you make to the layer usually work just fine. But there are cases in both iOS and OS X where manipulating the layer instead of the view might not yield the desired results. Wherever possible, this document points out those pitfalls and tries to provide ways to help you work around them.
In addition to the layers associated with your views, you can also create layer objects that do not have a corresponding view. You can embed these standalone layer objects inside of any other layer object in your app, including those that are associated with a view. You typically use standalone layer objects as part of a specific optimization path. For example, if you wanted to use the same image in multiple places, you could load the image once and associate it with multiple standalone layer objects and add those objects to the layer tree. Each layer then refers to the source image rather than trying to create its own copy of that image in memory.

For information about how to enable layer support for your app’s views, see Enabling Core Animation Support in Your App. For information on how to create a layer object hierarchy, and for tips on when you might do so, see Building a Layer Hierarchy.

NextPrevious


