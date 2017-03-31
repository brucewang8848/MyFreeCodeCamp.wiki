## Learn how Script Tags and Document Ready Work
FCC居然在讲JavaScript之前讲jQuery。

首先在页面顶端增加一行 `script` 元素，然后写上结束符。

在你的script里，添加这个方法: `$(document).ready(function() {` 到你的script，接下来用 `});` 结束这个方法

    <script>
      $(document).ready(function() {
    
      });
    </script>

## Target HTML Elements with Selectors Using jQuery
现在我们已经知道 `document ready function` 的用法了.

现在让我们开始写第一个jQuery语句，所有jQuery方法都是由 `$` 开始的，通常称作为 `美元符号`，或者简称为 `bling`。

jQuery通过选择器来选择一个元素的，然后操作元素做些改变。

要让所有的按钮做弹回效果，只要把这段代码写在`document ready function`里面就可以了。

`$("button").addClass("animated bounce");`

## Target Elements by Class Using jQuery
我们来使用 `$(".well")` 来获取所有 `class` 为 `well` 的 `div` 元素

`$(".well").addClass("animated shake");`

这里用的是 `.well`，表示这是一个类选取器

## Target Elements by ID Using jQuery
你还可以根据id属性来获取元素，注意，就像CSS一样，在id的名字前加上 `#`。

`$("#target3").addClass("animated fadeOut");`

## Delete your jQuery Functions
在你的 `document ready function` 里删掉那三条语句，只留 `document ready function`。

## Target the same element with multiple jQuery Selectors
多重jQuery选取器：

1. By element: `$("button")`
2. By class: `$(".btn")` 
3. By id: `$("#target1")`

    <script>
      $(document).ready(function() {
        $("button").addClass("animated");
        $(".btn").addClass("shake");
        $("#target1").addClass("btn-primary");
      });
    </script>

## Remove classes from an element with jQuery
可以通过jQueryremoveClass()方法去掉元素上的class。

`$("button").removeClass("btn-default");`

## Change the CSS of an Element Using jQuery
我们可以通过jQuery来改变HTML元素的CSS样式。

jQuery有一个叫做.css()的方法能让你改变元素的CSS样式。

`$("#target1").css("color", "red");`

## Disable an Element Using jQuery
你还可以用jQuery改变除了CSS以外的属性。比如，你可以让按钮变不可选。

当你把按钮设置成不可选以后，这会让按钮变灰并且不能点击。

jQuery有一个`.prop()`的方法让你来调整元素的属性.

我们是这样来让按钮不可选的:`$("button").prop("disabled", true);`

## Change Text Inside an Element Using jQuery
jQuery不仅可以改变元素开始标记和结束标记间的文本，甚至可以改变元素标记本身。

jQuery的`.html()`方法可以添加HTML标签和文字到元素，而元素之前的内容都会被方法的内容所替换掉。

`$("h3").html("<em>jQuery Playground</em>");`

jQuery 还有一个类似的方法叫`.text()`，它只能改变文本但不能修改标记。

    <script>
      $(document).ready(function() {
        $("#target1").css("color", "red");
        $("#target4").html("<em>#target4</em>");
      });
    </script>

## Remove an Element Using jQuery
现在让我们用jQuery来移除页面上的HTML元素吧.

jQuery 有一个 `.remove()` 的方法可以移除HTML元素

`$("#target4").remove();`

## Use appendTo to Move Elements with jQuery
jQuery有一个 `appendTo()` 方法可以把选中的元素加到其他元素中。

比如，你想让 `target4` 从我们的从 `right-well` 移到` left-well` ，我们可以这样使用:

`$("#target4").appendTo("#left-well");`

## Clone an Element Using jQuery
jQuery的 `clone()` 方法可以拷贝元素。

比如，如果我想把 `target2` 从 `left-well` 拷贝到 `right-well`，我们可以这样写:

`$("#target2").clone().appendTo("#right-well");`

你有没有发现两个jQuery方法合在一起使用了？这就叫方法链 `function chaining`，使用起来很方便。

## Target the Parent of an Element Using jQuery
每个HTML元素根据继承属性都有父 `parent` 元素。

举个例子，`h3` 元素的父元素是 `<div class="container-fluid">`，`<div class="container-fluid">`的父元素是 `body`。

jQuery有一个方法叫parent()，它允许你访问指定元素的父元素。

举个例子：让 `left-well` 元素的父元素 `parent()` 的背景色变成蓝色。

`$("#left-well").parent().css("background-color", "blue");`

## Target the Children of an Element Using jQuery
许多HTML元素都有 `children(子元素)`，每个子元素都从父元素那里继承了一些属性。

举个例子，每个HTML元素都是 `body` 的子元素， 你的 `"jQuery Playground" h3` 元素是 `<div class="container-fluid">` 的子元素。

jQuery有一个方法叫 `children()`，它允许你访问指定元素的子元素。

举个例子：让left-well 元素的子元素 `children()` 的文本颜色变成蓝色。

`$("#left-well").children().css("color", "blue");`

## Target a Specific Child of an Element Using jQuery
jQuery 用CSS选择器来选取元素，`target:nth-child(n)` CSS选择器允许你按照索引顺序(从1开始)选择目标元素的所有子元素。

示例：你可以给目标元素的第三个子元素添加 `bounce class`。

`$(".target:nth-child(3)").addClass("animated bounce");`

## Target Even Numbered Elements Using jQuery
示例：获取class为 `target` 且索引为奇数的所有元素，并给他们添加class。

`$(".target:odd").addClass("animated shake");`

记住，jQuery里的索引是从0开始的，也就是说：`:odd` 选择第2、4、6个元素，因为target#2(索引为1)，target#4(索引为3)，target6(索引为5。

`:odd` 为奇数，`even` 为偶数：`$('.target:even').addClass("shake");`

## Use jQuery to Modify the Entire Page
我们让整个body都有淡出效果(fadeOut)：`$("body").addClass("animated fadeOut");`。

    <script>
      $(document).ready(function() {
        $("#target1").css("color", "red");
        $("#target1").prop("disabled", true);
        $("#target4").remove();
        $("#target2").appendTo("#right-well");
        $("#target5").clone().appendTo("#left-well");
        $("#target1").parent().css("background-color", "red");
        $("#right-well").children().css("color", "orange");
        $("#left-well").children().css("color", "green");
        $(".target:nth-child(2)").addClass("animated bounce");
        $(".target:even").addClass("animated shake");
        $("body").addClass("animated hinge");
      });
    </script>
    
    <!-- 只更改这条注释以上的代码。 -->
    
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
