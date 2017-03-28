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

