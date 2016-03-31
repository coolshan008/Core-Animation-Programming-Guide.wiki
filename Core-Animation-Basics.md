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

###Anchor Points Affect Geometric Manipulations
> Geometry related manipulations of a layer occur relative to that layer’s anchor point, which you can access using the layer’s anchorPoint property. The impact of the anchor point is most noticeable when manipulating the position or transform properties of the layer. The position property is always specified relative to the layer’s anchor point, and any transformations you apply to the layer occur relative to the anchor point as well.

对一个图层的几何相关操作是相对于这个图层的锚点的，你可以通过图层的[锚点](https://developer.apple.com/library/tvos/documentation/GraphicsImaging/Reference/CALayer_class/index.html#//apple_ref/occ/instp/CALayer/anchorPoint)属性来访问。锚点的影响一般在操作图层`位置`以及[变换](https://developer.apple.com/library/tvos/documentation/GraphicsImaging/Reference/CALayer_class/index.html#//apple_ref/occ/instp/CALayer/transform)属性的时比较明显。位置属性总是相对于锚点而设定的，同时你对图层所做的所有变换操作也都是相对于锚点进行的。

> Figure 1-5 demonstrates how changing the anchor point from its default value to a different value affects the position property of a layer. Even though the layer has not moved within its parents’ bounds, moving the anchor point from the center of the layer to the layer’s bounds origin changes the value in the position property.

图1-5阐述了将锚点由默认值改变为另一个值得时候对图层`位置`属性的影响。虽然这个图层并没有移动到它的父图层的边界内，将锚点从这个图层的中间位置移动到图层的边界确实改变了`位置`属性。


![1-5](https://developer.apple.com/library/tvos/documentation/Cocoa/Conceptual/CoreAnimation_guide/Art/layer_coords_anchorpoint_position_2x.png)
*Figure 1-5  锚点如何对图层的位置属性造成影响*

> Figure 1-6 shows how changing the anchor point affects transforms applied to the layer. When you apply a rotation transform to the layer, the rotations occur around the anchor point. Because the anchor point is set to the middle of the layer by default, this normally creates the kind of rotation behavior that you would expect. However, if you change the anchor point, the results of the rotation are different.

图1-6则展示了修改锚点如何对图层变换产生影响。当你对图层进行旋转变换的时候，这个旋转操作是围绕这个锚点的。因为锚点默认被设置为图层的中心，这一般来说可以产生你希望生成的旋转效果。但是，如果你改变了 锚点的位置，那么旋转的效果就会发生变化。


![1-6](https://developer.apple.com/library/tvos/documentation/Cocoa/Conceptual/CoreAnimation_guide/Art/layer_coords_anchorpoint_transform_2x.png)
*Figure 1-6  锚点如何对图层旋转造成影响*

###图层可以在三维下进行操作
> Every layer has two transform matrices that you can use to manipulate the layer and its contents. The transform property of CALayer specifies the transforms that you want to apply both to the layer and its embedded sublayers. Normally you use this property when you want to modify the layer itself. For example, you might use that property to scale or rotate the layer or change its position temporarily. The sublayerTransform property defines additional transformations that apply only to the sublayers and is used most commonly to add a perspective visual effect to the contents of a scene.

每个图层都有两个变换矩阵来操作图层以及它的内容。`CA图层`的[变换](https://developer.apple.com/library/tvos/documentation/GraphicsImaging/Reference/CALayer_class/index.html#//apple_ref/occ/instp/CALayer/transform)属性决定了你想对图层以及它的子图层想要进行的变换。通常来说，你在需要改变图层本身的时候会需要用到这个属性。举个例子，你可能会在想要暂时地缩放、旋转图层或是改变图层位置的时候修改这个属性，[子图层变换](https://developer.apple.com/library/tvos/documentation/GraphicsImaging/Reference/CALayer_class/index.html#//apple_ref/occ/instp/CALayer/sublayerTransform)属性则定义了对子图层额外的变换，这些变换只会对子图层生效，多数情况下我们用这个属性来添加一个场景的视角效果。

> Transforms work by multiplying coordinate values through a matrix of numbers to get new coordinates that represent the transformed versions of the original points. Because Core Animation values can be specified in three dimensions, each coordinate point has four values that must be multiplied through a four-by-four matrix, as shown in Figure 1-7. In Core Animation, the transform in the figure is represented by the CATransform3D type. Fortunately, you do not have to modify the fields of this structure directly to perform standard transformations. Core Animation provides a comprehensive set of functions for creating scale, translation, and rotation matrices and for doing matrix comparisons. In addition to manipulating transforms using functions, Core Animation extends key-value coding support to allow you to modify a transform using key paths. For a list of key paths you can modify, see CATransform3D Key Paths.

变换是通过将坐标值和矩阵相乘获得新的坐标值来作为原坐标值变换后的坐标值。因为核心动画的值定义在三维坐标中，每一个坐标点都有四个值，因此必须和一个4X4的矩阵相乘，如同图1-7所示。在核心动画中，图像中的变换是通过[CATransform3D](https://developer.apple.com/library/tvos/documentation/GraphicsImaging/Reference/CALayer_class/index.html#//apple_ref/occ/instp/CALayer/sublayerTransform)类型来表示的。庆幸的是，你不需要在进行标准变换的时候对这个结构的域进行直接修改。核心动画提供了一套完备的函数来产生缩放，平移和旋转矩阵，并能够进行矩阵对比。除了能够使用函数来进行变换，核心动画还扩展了键值编码支持让你能够通过键路径来修改一个变换。想要知道你能够修改的键路径列表，请参照[CATransform3D Key Paths](https://developer.apple.com/library/tvos/documentation/Cocoa/Conceptual/CoreAnimation_guide/Key-ValueCodingExtensions/Key-ValueCodingExtensions.html#//apple_ref/doc/uid/TP40004514-CH12-SW1)。

![1-7](https://developer.apple.com/library/tvos/documentation/Cocoa/Conceptual/CoreAnimation_guide/Art/transform_basic_math_2x.png)
*Figure 1-7  使用矩阵运算进行坐标变换*

> Figure 1-8 shows the matrix configurations for some of the more common transformations you can make. Multiplying any coordinate by the identity transform returns the exact same coordinate. For other transformations, how the coordinate is modified depends entirely on which matrix components you change. For example, to translate along the x-axis only, you would supply a nonzero value for the tx component of the translation matrix and leave the ty and tz values to 0. For rotations, you would provide the appropriate sine and cosine values of the target rotation angle.

图1-8展示了一些你通常使用的变换的矩阵设置。将任何坐标和恒等变换相乘会得到相同的坐标。对于其他变换，坐标如何变换取决于你修改了矩阵的哪一个部分。例如：如果只要修改x轴坐标，你需要为矩阵的`tx`成分赋非0的值，并让`ty`和`tz`的值为0。对于旋转来说，你需要提供合适的目标旋转角度的正弦余弦值。

![1-8](https://developer.apple.com/library/tvos/documentation/Cocoa/Conceptual/CoreAnimation_guide/Art/transform_manipulations_2x.png)
*Figure 1-8  常用变换的矩阵*


> For information about the functions you use to create and manipulate transforms, see Core Animation Function Reference.

想要获取更多关于变换的函数的信息，请参考[核心动画函数参考](https://developer.apple.com/library/tvos/documentation/Cocoa/Reference/CoreAnimation_functions/index.html#//apple_ref/doc/uid/TP40004512)

##图层树反映动画状态的不同方面

> An app using Core Animation has three sets of layer objects. Each set of layer objects has a different role in making the content of your app appear onscreen:

使用核心动画的应用会有三套图层对象。每一套图层对象都在生成你的应用显示时扮演不同的角色：

- Objects in the model layer tree (or simply “layer tree”) are the ones your app interacts with the most. The objects in this tree are the model objects that store the target values for any animations. Whenever you change the property of a layer, you use one of these objects.
  
- Objects in the presentation tree contain the in-flight values for any running animations. Whereas the layer tree objects contain the target values for an animation, the objects in the presentation tree reflect the current values as they appear onscreen. You should never modify the objects in this tree. Instead, you use these objects to read current animation values, perhaps to create a new animation starting at those values.
- Objects in the render tree perform the actual animations and are private to Core Animation.

- 在模型图层树（或简称“图层树”）的对象是你的应用最常交互的。在这个树上的对象存储着所有动画的目标值。在你修改任何一个图层属性的时候，你都会用到这其中一个对象。
- 在表示图层树上的对象中保存了目前正在生成的动画的变化值。虽然图层树中保存了所有动画的目标值，表示图层树上的对象则反映了动画出现在屏幕上时的即时值。你永远也不应该修改这个树上的对象，相反，你会需要使用这个树来读取当前的动画数值，可能从任何数值开始创建新的动画。
- 在渲染图层树上的对象则用来生成实际的动画，这些对象都是核心动画私有的。

> Each set of layer objects is organized into a hierarchical structure like the views in your app. In fact, for an app that enables layers for all of its views, the initial structure of each tree matches the structure of the view hierarchy exactly. However, an app can add additional layer objects—that is, layers not associated with a view—into the layer hierarchy as needed. You might do this in situations to optimize your app’s performance for content that does not require all the overhead of a view. Figure 1-9 shows the breakdown of layers found in a simple iOS app. The window in the example contains a content view, which itself contains a button view and two standalone layer objects. Each view has a corresponding layer object that forms part of the layer hierarchy.

每一套图层对象都是像你的应用中的视图一样使用分层结构来组织的。实际上，对于一个对所有视图都激活了图层的应用来说，它每棵树的初始结构都是和视图的分层结构完全对应的。但是，一个应用能够根据需要增加额外的图层对象，换句话来说，某些独立于视图的图层对象到图层的分层结构中。你会在提升你的应用显示那些不需要整个视图的开销的内容的性能时用到这个。图1-9展示了在一个简单的ios应用中图层的分解。这个例子中的窗口包含了一个内容视图，它里面有一个按钮视图和两个独立的图层对象。每个视图都有一个对应的图层分层结构中的图层对象。

![1-9](https://developer.apple.com/library/tvos/documentation/Cocoa/Conceptual/CoreAnimation_guide/Art/sublayer_hierarchy_2x.png)
*Figure 1-9  与窗口相关联的图层*

> For every object in the layer tree, there is a matching object in the presentation and render trees, as shown in Figure 1-10. As was previously mentioned, apps primarily work with objects in the layer tree but may at times access objects in the presentation tree. Specifically, accessing the presentationLayer property of an object in the layer tree returns the corresponding object in the presentation tree. You might want to access that object to read the current value of a property that is in the middle of an animation.

对于在图层树中的每一个对象，在表示图层树和渲染图层树中都有一个对应的对象，如图1-10所示。正如前面提到的那样，应用主要和图层树中的对象交互，但有时也会访问在表示图层树中的对象。特别的，访问图层树中对象的[表示图层](https://developer.apple.com/library/tvos/documentation/GraphicsImaging/Reference/CALayer_class/index.html#//apple_ref/occ/instm/CALayer/presentationLayer)属性会返回一个在表示图层树上的对应对象。你可能想要访问那个对象来获取动画过程中的即时属性值。

![1-10](https://developer.apple.com/library/tvos/documentation/Cocoa/Conceptual/CoreAnimation_guide/Art/sublayer_hierarchies_2x.png)
*Figure 1-10  一个窗口的图层树*

> Important: You should access objects in the presentation tree only while an animation is in flight. While an animation is in progress, the presentation tree contains the layer values as they appear onscreen at that instant. This behavior differs from the layer tree, which always reflects the last value set by your code and is equivalent to the final state of the animation.

```
重要：你应该在一个动画进行的过程中访问表示图层树上的对象。当一个动画正在生成的时候，表示图层树包含了图层显示到屏幕上瞬间的数值。这一点和保存动画最终状态的图层树是不一样的。
```


##The Relationship Between Layers and Views

> Layers are not a replacement for your app’s views—that is, you cannot create a visual interface based solely on layer objects. Layers provide infrastructure for your views. Specifically, layers make it easier and more efficient to draw and animate the contents of views and maintain high frame rates while doing so. However, there are many things that layers do not do. Layers do not handle events, draw content, participate in the responder chain, or do many other things. For this reason, every app must still have one or more views to handle those kinds of interactions.

图层并不是视图的替代，因此你不能只借助图层对象来创建可视借口。图层为你的视图提供了基础设施。特别地，图层让绘制和动画化视图内容更加简单高效，能够保持较高的帧率。但是，还有很多事情图层并没有做。图层没有处理事件，绘制内容，参与响应链，还有其他很多事情。因此，每一个应用还是必须通过一个或多个视图来解决这类交互。

> In iOS, every view is backed by a corresponding layer object but in OS X you must decide which views should have layers. In OS X v10.8 and later, it probably makes sense to add layers to all of your views. However, you are not required to do so and can still disable layers in cases where the overhead is unwarranted and unneeded. Layers do increase your app’s memory overhead somewhat but their benefits often outweigh the disadvantage, so it is always best to test the performance of your app before disabling layer support.

在ios中，每一个视图背后都有一个图层对象；但是在os x中，你必须决定哪些视图有对应的图层。从OS X 10.8开始，你可以直接给你的所有视图添加图层。但是，你不是必须要这么做，你仍然可以在开销不必要的情况下令一些图层失效。图层确实会增加你的应用的内存开销，但瑕不掩瑜，因此你总好在取消图层支持之前对你的应用的性能进行测试。

> When you enable layer support for a view, you create what is referred to as a layer-backed view. In a layer-backed view, the system is responsible for creating the underlying layer object and for keeping that layer in sync with the view. All iOS views are layer-backed and most views in OS X are as well. However, in OS X, you can also create a layer-hosting view, which is a view where you supply the layer object yourself. For a layer-hosting view, AppKit takes a hands off approach with managing the layer and does not modify it in response to view changes.

当你为一个视图激活了图层支持，你创建了一个叫做*图层支撑*的视图，系统会为你创建底层的图层对象并且让图层和你的视图保持同步。所有ios视图都是图层支撑的，对于多数OS X的应用来说也是这样。但是，在OS X中，你也可以创建一个*图层自主*的视图，这种视图的图层对象需要你自行申请。对于一个图层自主的视图，AppKit简单地管理这些图层但是并不会在视图改变的时候对其进行修改。

```
Note: For layer-backed views, it is recommended that you manipulate the view, rather than its layer, whenever possible. In iOS, views are just a thin wrapper around layer objects, so any manipulations you make to the layer usually work just fine. But there are cases in both iOS and OS X where manipulating the layer instead of the view might not yield the desired results. Wherever possible, this document points out those pitfalls and tries to provide ways to help you work around them.
注意：对于一个图层支撑的视图，我们推荐你在任何可能的情况下操作视图而不是它的图层。在ios中，视图只是一个图层对象们的简单包装对象，因此任何你对图层的操作都通常能够很好地工作。但是在IOS和OS X系统中都会存在一些操作图层（而不是视图）不能得到理想效果的情况。本文会尽可能地指出那些缺陷并提供相应的解决办法帮你解决那些问题。
```
> In addition to the layers associated with your views, you can also create layer objects that do not have a corresponding view. You can embed these standalone layer objects inside of any other layer object in your app, including those that are associated with a view. You typically use standalone layer objects as part of a specific optimization path. For example, if you wanted to use the same image in multiple places, you could load the image once and associate it with multiple standalone layer objects and add those objects to the layer tree. Each layer then refers to the source image rather than trying to create its own copy of that image in memory.

除了那些与视图相关的图层，你还可以创建独立于视图的图层。你可以在你应用中的任何其他图层对象中嵌入这些独立的图层，这也包括那些和视图相关联的图层。你通常会使用独立图层对象作为一个特殊的优化路径的部分。例如：如果你想要在不同的地方使用同一个图片，你应该只装载这个图片一次，将它与多个独立的图层对象关联然后把这些图层对象加到图层树中。然后每一个图层会指向同一个图片而不是尝试在内存中生成它自己的图片拷贝。

> For information about how to enable layer support for your app’s views, see Enabling Core Animation Support in Your App. For information on how to create a layer object hierarchy, and for tips on when you might do so, see Building a Layer Hierarchy.

要获得更多关于应用视图的图层支持信息，请参考[Enabling Core Animation Support in Your App](https://developer.apple.com/library/tvos/documentation/Cocoa/Conceptual/CoreAnimation_guide/SettingUpLayerObjects/SettingUpLayerObjects.html#//apple_ref/doc/uid/TP40004514-CH13-SW5).要想获取关于如何创建分层的图层对象的信息以及相关提示，请参考[Building a Layer Hierarchy](https://developer.apple.com/library/tvos/documentation/Cocoa/Conceptual/CoreAnimation_guide/BuildingaLayerHierarchy/BuildingaLayerHierarchy.html#//apple_ref/doc/uid/TP40004514-CH6-SW2)。

[Next](https://github.com/coolshan008/Core-Animation-Programming-Guide/wiki/Core-Animation-Basics)

[Previous](https://github.com/coolshan008/Core-Animation-Programming-Guide/wiki/Core-Animation-Basics)


