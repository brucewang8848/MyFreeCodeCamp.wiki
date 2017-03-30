## Use Responsive Design with Bootstrap Fluid Containers
Bootstrap将会根据你的屏幕的大小来调整HTML元素的大小 —— 强调 响应式设计的概念。

通过响应式设计，你无需再为你的网站设计一个手机版的。它在任何尺寸的屏幕上看起来都会不错。

你仅需要通过添加下列代码到你的HTML开头来将Bootstrap添加到任意应用中：`<link rel="stylesheet" href="//cdn.bootcss.com/bootstrap/3.3.1/css/bootstrap.min.css"/>`

## Make Images Mobile Responsive
通过Bootstrap，我们要做的只是给图片添加`img-responsive` class属性。这样图片的宽度就能完美地适配你的页面的宽度了。`<img class="img-responsive" src="https://bit.ly/fcc-running-cats">`

## Center Text with Bootstrap
既然我们在使用Bootstrap，我们可以通过居中头部元素来使它看起来更棒。 我们所要做的只是把`text-center` class属性添加给h2元素。

可以用空格分开多个class来为同一个元素添加多个`class`属性， 就像这样：`<h2 class="red-text text-center">your text</h2>`

## Create a Bootstrap Button
Bootstrap有它自己的 button 按钮风格，看起来要比默认的按钮好看得多。

    <button class="btn" type="submit">Like</button>
	
## Create a Block Element Bootstrap Button
通常情况下，你的button元素仅与它所包含的文本一样宽。通过使其成为块级元素，你的按钮将会伸展并填满页面整个水平空间，任何在它之下的元素都会跟着浮动至该区块的下一行。

    <button class="btn btn-block">Like</button>

## Taste the Bootstrap Button Color Rainbow
深蓝色btn-primary是你的应用的主要颜色，被用在那些用户主要采取的操作上。注意：这个按钮仍然需要 btn 和 btn-block 属性！

    <button class="btn btn-block btn-primary">Like</button>

## Call out Optional Actions with Button Info
Bootstrap自带了一些预定义的按钮颜色。浅蓝色 btn-info 被用在那些用户可能会采取的操作上。

    <button class="btn btn-block btn-info">Info</button>

## Warn your Users of a Dangerous Action
Bootstrap自带了一些预定义的按钮颜色。红色btn-danger被用来提醒用户该操作具有“破坏性”，例如删除一张猫的图片。注意：这些标签仍然需要 btn 与 btn-block class。

    <button class="btn btn-block btn-danger">Delete</button>

## Use the Bootstrap Grid to Put Elements Side By Side
Bootstrap 使用一种响应式网格布局——可轻松实现将多个元素放入一行并指定各个元素的相对宽度的需求。

![Example:Stacked-to-horizontal](http://i.imgur.com/FaYuui8.png)

请注意，在这张图表中，class属性`col-md-*`正被使用。在这里，`md`表示 medium (中等的)，`*`代表一个数字，它指定了这个元素所占的列宽。

    <div class="row">
      <div class="col-xs-4"><button class="btn btn-block btn-primary">Like</button></div>
      <div class="col-xs-4"><button class="btn btn-block btn-info">Info</button></div>
      <div class="col-xs-4"><button class="btn btn-block btn-danger">Delete</button></div>
    </div>

## Ditch Custom CSS for Bootstrap
现在，让我们清理一下之前的代码了，以让我们的 Cat Photo 应用看起来更简洁，用 Bootstrap 内置的样式来替换我们之前自定义的样式。

这些CSS内置样式可以在这里找到：[http://getbootstrap.com/css/](CSS class)

## Use Spans for Inline Elements
你可以用`span`标签来创建行内(inline)元素。通过使用`span`元素，你可以把几个元素放在一起。你甚至可以用此为一个元素的不同部分指定样式。

    <p>Things cats <span class="text-danger">love</span>:</p>

## Create a Custom Heading
使用 `div` 和网格部局来创建我们自己的标题。

    <div class="row">
      <div class="col-xs-8">
        <h2 class="text-primary text-center">CatPhotoApp</h2>
      </div>
      <div class="col-xs-4">
        <a href="#"><img class="img-responsive thick-green-border" src="/images/relaxing-cat.jpg"></a>
      </div>
    </div>

## Add Font Awesome Icons to our Buttons
Font Awesome 是一个非常方便的图标库。这些图标都是矢量图形，被保存在 .svg 的文件格式中。这些图标就和字体一样，你可以通过像素单位指定它们的大小，它们将会继承其父HTML元素的字体大小。

`<button class="btn btn-block btn-primary"><i class="fa fa-thumbs-up">Like</i></button>`

## Add Font Awesome Icons to all of our Buttons
`<i class="fa fa-trash"></i>` 添加了一个 trash 图标
	
`<i class="fa fa-info-circle"></i>` 添加了一个 info 图标

## Responsively Style Radio Buttons
你还可以将 Bootstrap 的 `col-xs-*` 用在 `form` 元素中。这样的话，我们的单选按钮就可以均匀地在页面上展开，不需要知道屏幕的分辨率有多宽。

将页面中的两个单选按钮放置于一个 `<div class="row">` 元素中。然后，添加 `<div class="col-xs-6">` 元素并分别包裹每一个单选按钮。

    <div class="row">
      <div class="col-xs-6">
        <label><input type="radio" name="indoor-outdoor"> Indoor</label>
      </div>
      <div class="col-xs-6">
        <label><input type="radio" name="indoor-outdoor"> Outdoor</label>
      </div>
    </div>

## Responsively Style Checkboxes

    <div class="row">
      <div class="col-xs-4">
        <label><input type="checkbox" name="personality">Loving</label>
      </div>
      <div class="col-xs-4">
        <label><input type="checkbox" name="personality">Lazy</label>
      </div>
      <div class="col-xs-4">
        <label><input type="checkbox" name="personality">Crazy</label>
      </div>
    </div>

## Style Text Inputs as Form Controls
你可以在你的 `button` 提交按钮上添加 Font Awesome的 `fa-paper-plane` 图标，方法是在元素中增加 `<i class="fa fa-paper-plane"></i>` 。

`<button class="btn btn-primary" type="submit"><i class="fa fa-paper-plane"></i>Submit</button>`

## Line up Form Elements Responsively with Bootstrap
现在让我们把 input 元素和提交按钮 button 放到同一行。我们将使用div元素。

    <div class="row">
      <div class="col-xs-7">
        <input type="text" class="form-control" placeholder="cat photo URL" required>
      </div>
      <div class="col-xs-5">
        <button type="submit" class="btn btn-primary"><i class="fa fa-paper-plane"></i> Submit</button>
      </div>
    </div>

## Create a Bootstrap Headline
`<h3 class="text-primary text-center">jQuery Playground</h3>`

## House our page within a Bootstrap Container Fluid Div
    <div class="container-fluid">
    <h3 class="text-primary text-center">jQuery Playground</h3>
    </div>

## Create a Bootstrap Row
创建一个 `div` 元素，并且带有 `class` 属性 `row` `<div class="row"> </div>`

## Split your Bootstrap Row
添加两个 div 元素，每个都具有 `col-xs-6` `class` 属性

    <div class="container-fluid">
      <h3 class="text-primary text-center">jQuery Playground</h3>
      <div class="row">
        <div class="col-xs-6"></div>
        <div class="col-xs-6"></div>
      </div>
    </div>

## Create Bootstrap Wells
Bootstrap 有一个 class 属性叫做 `well`，它的作用是为设定的列创造出一种视觉上的深度感（一种视觉上的效果，动手写代码体会一下）。

在你的每一个class为col-xs-6的 `div` 元素中都嵌入一个带有 `well class` 属性的 `div` 元素。

    <div class="container-fluid">
      <h3 class="text-primary text-center">jQuery Playground</h3>
      <div class="row">
        <div class="col-xs-6">
          <div class="well">
    	  
    	  </div>
        </div>
        <div class="col-xs-6">
          <div class="well">
    	  
    	  </div>
        </div>
      </div>
    </div>

## Add Elements within your Bootstrap Wells
现在我们已经在行内的每一列都嵌套了好几层 `div` 元素了。这已经足够了。现在让我们添加 button 元素。

## Apply the Default Bootstrap Button Style
Bootstrap 还有一种属于按钮的 `class` 属性叫做 `btn-default` 。

`<button class="btn btn-default"></button>`

## Create a Class to Target with jQuery Selectors
并不是每一个 class 属性都是用于 CSS 的。 有些时候我们创建一些 class 只是为了更方便地在jQuery中选中这些元素。

为你的每一个 `button` 都添加 `target` class。

## Add ID Attributes to Bootstrap Elements
回忆一下，我们除了可以给元素增加 class 属性，还可以给你的每个元素增添一个 id 属性。

可以像这样赋予一个元素 id：`<div class="well" id="right-well">`

## Label Bootstrap Wells
在 left-well 之上，class为 col-xs-6 的 div 元素里面，添加一个文本为 #left-well 的 h4元素。

在 right-well 之上，class为 col-xs-6 的 div 元素里面，添加一个文本为 #right-well 的 h4元素。

## Give Each Element a Unique ID
我们也可以使用jQuery并通过每个按钮各自唯一的 id 来标识出它们。

## Label Bootstrap Buttons
正如我们标注了每个 wells， 我们同样想要标注每一个按钮。

## Use Comments to Clarify Code
当我们开始使用jQuery，我们将修改HTML元素，但是实际上我们并不是直接在 HTML 文本中修改。

记住，你可以在 `<!-- and end a comment with -->` 的地方进行评论注释。

    <!-- Only change code above this line.  -->
    <div class="container-fluid">
      <h3 class="text-primary text-center">jQuery Playground</h3>
      <div class="row">
        <div class="col-xs-6">
          <h4>#left-well</h4>
          <div class="well" id="left-well">
            <button class="btn btn-default target" id="target1">#target1</button>
            <button class="btn btn-default target" id="target2">#target2</button>
            <button class="btn btn-default target" id="target3">#target3</button>
          </div>
        </div>
        <div class="col-xs-6">
          <h4>#right-well</h4>
          <div class="well" id="right-well">
            <button class="btn btn-default target" id="target4">#target4</button>
            <button class="btn btn-default target" id="target5">#target5</button>
            <button class="btn btn-default target" id="target6">#target6</button>
          </div>
        </div>
      </div>
    </div>


