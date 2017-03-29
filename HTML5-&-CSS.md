## Say Hello to HTML Elements
HTML元素（Element）也可以称之为HTML标签（HTML tag）：
* HTML 标签是由尖括号包围的关键词，比如 <html>
* HTML 标签通常是成对出现的，比如 <b> 和 </b>
* 标签对中的第一个标签是开始标签，第二个标签是结束标签
* 开始和结束标签也被称为开放标签和闭合标签

## Headline with the h2 Element
可以使用**h1, h2, h3, h4, h5, h6**来定义不同尺寸的标题（Headline），h1最大，h6最小

    <h1>Hello World</h1>
    <h2>CatPhotoApp</h2>

## Inform with the Paragraph Element
p是英文paragraph段落的缩写，经常被用来创建一个段落。

例如我可以这样使用：`<p>This is a p tag!</p>`

    <h1>Hello World</h1>
    <h2>CatPhotoApp</h2>
    <p>Hello Paragraph</p>

## Uncomment HTML
在HTML中，可以使用`<!-- text -->`添加一个注释，注释可以用来：
* 描述一段代码
* 使一段代码不生效

## Comment out HTML
使用注释可以在不删除代码的情况下使一段代码不生效，并且`<!-- text -->`支持跨越多行：

    <!--
    <h1>Hello World</h1>
    <h2>我家的猫咪</h2>
    <p>Hello Paragraph</p>
    -->

## Fill in the Blank with Placeholder Text
Web开发者通常用lorem ipsum text来做占位符，占位符就是占着位置的一些文字，没有实际意义。

从公元16世纪开始lorem ipsum text就被当做占位符了，这种传统延续到了互联网时代。

    <h1>西游记</h1>
    <h2>齐天大圣</h2>
    <h2>孙悟空</h2>
    <p>Monkey code 猴哥猴哥，你真了不得，金箍棒在手，问世间谁是英雄。</p>

## Delete HTML Elements
删除标签非常简单，我们从开始标签起，到结束标签止，删除包括标签在内的全部内容即可。

## Change the Color of Text
CSS允许我们改变许多风格（style），要改变颜色，可以使用style的color属性。

这里描述的是如何将h2元素的文本颜色设置为蓝色：`<h2 style="color: blue">CatPhotoApp</h2>`

    <h2 style="color: red">我家的猫咪</h2>
    <p>在大家心目中，猫是慵懒的可爱的化身，它可以睡饱了再起来吃饭，可以逗趣小耗子，可以卖得了萌，使得了坏，这样百变的小怪兽就集结在一只宠物上，怎能不惹人怜爱。</p>

## Use CSS Selectors to Style Elements
使用内嵌样式(inline style)可以修饰一个HTML元素，如`<h2 style="color: red">CatPhotoApp</h2>`

我们可以创建一个这样的样式元素：`<style> ... </style>`，它被称之为层叠样式表CSS(Cascading Style Sheets)

在该元素内，我们可以可以为任何HTML元素创建CSS选择器(CSS Selector)。例如，我们希望所有的h2元素都是红色的，我们就可以这样作：`<style>h2 {color: red;}</style>`


## Import a Google Font
这里描述了一种引用外部字体的方法，使用link标签

`<link href="https://fonts.googleapis.com/css?family=Lobster" rel="stylesheet" type="text/css">`

    <link href="https://fonts.gdgdocs.org/css?family=Lobster" rel="stylesheet" type="text/css">

    <style>
      .red-text {
        color: red;
      }

      p {
        font-size: 16px;
        font-family: Monospace;
      }
  
      h2 {
        font-family: Lobster;
      }
    </style>

    <h2 class="red-text">CatPhotoApp</h2>
    <p class="red-text">在大家心目中，猫是慵懒的可爱的化身，它可以睡饱了再起来吃饭，可以逗趣小耗子，可以卖得了萌，使得了坏，这样百变的小怪兽就集结在一只宠物上，怎能不惹人怜爱。</p>
    <p class="red-text">养动物有的时候，就是介于爱与恨之间，当你钦羡别人萌宠这么可爱的时候，你一定没有想过，狗狗和猫猫会到处拉屎，甚至会屯老鼠，啃鞋子，用爪子爬门，你不理它，它就挠你，你要对它发脾气，它会比你更来劲。所以，狗猫慎入，没有一定的准备，切勿随便去侍养动物。它们一旦认定你了，你就是它们的主人，如果你抛弃它们，它们必定心中重创。</p>

## Specify How Fonts Should Degrade
浏览器都支持的默认字体有`Monospace `, `Serif `, `Sans-Serif`。

有时我们希望使用`Helvetica `字体，但在`Helvetica `不可用时可以降级为`Sans-Serif`字体，我们可以使用这样的CSS Style：`p { font-family: Helvetica, Sans-Serif; }`。

    <!--
    <link href="https://fonts.gdgdocs.org/css?family=Lobster" rel="stylesheet" type="text/css">
    -->

    <style>
      .red-text {
        color: red;
      }

      h2 {
        font-family: Lobster, Monospace;
      }

      p {
        font-size: 16px;
        font-family: Monospace;
      }
    </style>

    <h2 class="red-text">CatPhotoApp</h2>

    <p class="red-text">在大家心目中，猫是慵懒的可爱的化身，它可以睡饱了再起来吃饭，可以逗趣小耗子，可以卖得了萌，使得了坏，这样百变的小怪兽就集结在一只宠物上，怎能不惹人怜爱。</p>
    <p class="red-text">养动物有的时候，就是介于爱与恨之间，当你钦羡别人萌宠这么可爱的时候，你一定没有想过，狗狗和猫猫会到处拉屎，甚至会屯老鼠，啃鞋子，用爪子爬门，你不理它，它就挠你，你要对它发脾气，它会比你更来劲。所以，狗猫慎入，没有一定的准备，切勿随便去侍养动物。它们一旦认定你了，你就是它们的主人，如果你抛弃它们，它们必定心中重创。</p>

## Adjusting the Padding of an Element
三个影响HTML元素布局的重要属性：`padding(内边距)`、`margin(外边距)`、`border(边框)。`

这里`padding(内边距)`和`margin(外边距)`应该这样来理解，如果把一个HTML元素看成是一个盒子(Box)，那么HTML页面就像是盒子的嵌套与组合，padding对于一个盒子来说，就是这个盒子的边框与盒子里内容的距离(空隙)；margin对于一个盒子来说，就是盒子的边框与外面的盒子（嵌套或组合）之间的距离(空隙)。

注释：**不允许使用负值。**

可能的值：
* auto	     浏览器计算内边距。
* length     规定以具体单位计的内边距值，比如像素、厘米等。默认值是 0px。
* %	     规定基于父元素的宽度的百分比的内边距。
* inherit    规定应该从父元素继承内边距。

例子1：
`padding:10px 5px 15px 20px;`
* 上内边距是 10px
* 右内边距是 5px
* 下内边距是 15px
* 左内边距是 20px

例子2：
`padding:10px 5px 15px;`
* 上内边距是 10px
* 右内边距是 5px
* 下内边距是 15px

CSS padding(内边距)属性
* padding          简写属性。作用是在一个声明中设置元素的所内边距属性。
* padding-bottom   设置元素的下内边距。
* padding-left	   设置元素的左内边距。
* padding-right    设置元素的右内边距。
* padding-top      设置元素的上内边距。

示例：

      .green-box {
        background-color: green;
        padding: 20px;
      }

## Adjust the Margin of an Element
首先，margin属性允许使用负值，对于负值的使用去看参考资料。

CSS margin(外边距)属性
* margin	 简写属性。在一个声明中设置所有外边距属性。
* margin-bottom	 设置元素的下外边距。
* margin-left	 设置元素的左外边距。
* margin-right	 设置元素的右外边距。
* margin-top	 设置元素的上外边距。

margin 属性接受任何长度单位，可以是px(像素)、in(英寸)、毫米、百分比或 em。

参考资料：
* [The Definitive Guide to Using Negative Margins](https://www.smashingmagazine.com/2009/07/the-definitive-guide-to-using-negative-margins/)
* [CSS布局奇淫巧计之-强大的负边距](http://www.cnblogs.com/2050/archive/2012/08/13/2636467.html#2457812)
* [负值之美：负margin在页面布局中的应用](http://www.cnblogs.com/jscode/archive/2012/08/28/2660078.html)
* [CSS 外边距](http://www.w3school.com.cn/css/css_margin.asp)
* [CSS margin 属性](http://www.w3school.com.cn/cssref/pr_margin.asp)

示例：

      .green-box {
        background-color: green;
        padding: 20px;
        margin: 20px;
      }

## Add a Negative Margin to an Element

     .green-box {
      background-color: green;
      padding: 20px;
      margin: -15px;
      }

## Add Different Padding to Each Side of an Element
一种简化的写法是：`.green-box{padding: 40px 20px 20px 40px}`，分别表示上、右、下、左。当然也可以像下面这样：

    .green-box {
      background-color: green;
      padding-top: 40px;
      padding-right: 20px;
      padding-left: 40px;
      padding-bottom: 20px;
    }

## Add Different Margins to Each Side of an Element
CSS 允许你使用`margin-top`、`margin-right`、`margin-bottom` 和`margin-left` 来控制元素上右下左四个方向的`margin`。

    .green-box {
      background-color: green;
      margin: 40px 20px 20px 40px
    }

## Use Clockwise Notation to Specify the Padding of an Element
我们可以集中起来指定元素的`padding-top`、`padding-right`、`padding-bottom`和`padding-left`属性，例如：

`padding: 10px 20px 10px 20px;`

    .green-box {
      background-color: green;
      padding: 40px 20px 20px 40px;
    }

## Use Clockwise Notation to Specify the Margin of an Element
与上个练习类似，这次改用margin属性

    .green-box {
      background-color: green;
      margin: 40px 20px 20px 40px;
    }

## Style the HTML Body Element
每一个 HTML 页面都有一个 body 元素。

## Inherit Styles from the Body Element
你可以像对其他 HTML 元素一样对你的 body 元素应用样式

    <style>
      body {
        background-color: black;
        color: green;
        font-family: Monospace
      }
    
    </style>
    
    <h1>Hello World</h1>

## Prioritize One Style Over Another
Classes to individual elements take priority over general styles.

    <style>
      body {
        background-color: black;
        font-family: Monospace;
        color: green;
      }
      .pink-text{color: pink;}
    </style>
    <h1 class="pink-text">Hello World!</h1>

This makes for a pink h1 instead of a green one.

#Override Styles in Subsequent CSS
之前的pink-text覆盖了body元素的CSS声明，这次加入了一个新变化，两个相同的class，后者将会覆盖前者。

## Override Class Declarations by Styling ID Attributes
我们可以通过ID来覆盖CSS声明

    <style>
      body {
        background-color: black;
        font-family: Monospace;
        color: green;
      }
      .pink-text {
        color: pink;
      }
      .blue-text {
        color: blue;
      }
      #orange-text {
        color: orange;
      }
    </style>
    <h1 id="orange-text" class="pink-text blue-text">Hello World!</h1>

## Override Class Declarations with Inline Styles

## Use Hex Code for Specific Colors
在 CSS 中，我们可以使用 6 位十六进制数字来表示颜色，例如，`#000000`是黑色，同时也是可能的数值中最小的。

## Use Hex Code to Color Elements White
`0`是 hex code（十六进制编码）中最小的一个，它代表颜色的完全缺失。`F`是 hex code（十六进制编码）中最大的一个，它代表最大可能的亮度。

## Use Hex Code to Color Elements Red
Hex code 遵循 red-green-blue（红-绿-蓝），或者叫rgb格式。hex code中的前两位表示颜色中红色的数量，第三四位代表绿色的数量，第五六位代表蓝色的数量。

所以要得到绝对的纯红色，你只需要在第一和第二位使用`F`（最大可能的数值），且在第三、第四、第五和第六位使用`0`（最小可能数值）。

## Use Hex Code to Color Elements Green
与红色类似

    <style>
      body {
        background-color: #00FF00;
      }
    </style>

## Use Hex Code to Color Elements Blue
与红色类似

    <style>
      body {
        background-color: #0000FF;
      }
    </style>

## Use Hex Code to Mix Colors
橙色是纯红，混合一些绿，没有蓝。

    <style>
      body {
        background-color: #FFA500;
      }
    </style>

## Use Abbreviated Hex Code
红，hex code 是`#FF0000`，可被缩写成`#F00`。也就是说，一位表示红，一位表示绿，一位表示蓝。

这会把所有可能的颜色数减少至大约 4000 种，但是浏览器会把`#FF0000`和`#F00`解释为完全相同的颜色。

    <style>
      .red-text {
        color: #F00;
      }
      .fuchsia-text {
        color: #F0F;
      }
      .cyan-text {
        color: #0FF;
      }
      .green-text {
        color: #0F0;
      }
    </style>

## Use RGB values to Color Elements
在 CSS 中表示颜色的另一个方法是使用`rgb`值。

代表黑色的`RGB`值看起来是下面的样子：`rgb(0, 0, 0)`，代表白色的`RGB`值看起来是下面的样子：`rgb(255, 255, 255)`

使用`rgb`，你通过`0`至`255`之间的一个数字来指定每种颜色的亮度，如：`background-color: rgb(0, 0, 0);`

## Use RGB to Mix Colors
橙色的 RGB 值：`rgb(255, 165, 0)`。

