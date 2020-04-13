# 1、CSS的发展历程

​	从HTML被发明开始，样式就以各种形式存在，不同的浏览器结合他们各自的样式语言为用户提供页面效果的控制。最初的HTML只包含很少的显示属性。

​	随着HTML的成长，为了满足页面设计者的需求，HTML添加了很多显示功能。但是随着这些功能的增加，HTML变得越来越杂乱，而且HTML页面也越来越臃肿，于是CSS便诞生了。

​	CSS用于控制网页的样式和布局, 修饰页面效果，可以配合脚本语言动态的对网页各元素进行格式化，在提升用户体验方面功不可没。

> - CSS1： W3C 推荐，CSS1 发布于 1996 年 12 月 17 日。1999 年 1 月 11 日，此推荐被重新修订。
> - CSS2：W3C 推荐，CSS2 发布于 1999 年 1 月 11 日。CSS2 添加了对媒介（打印机和听觉设备）和可下载字体的支持。
> - CSS3：将 CSS 划分为多个小模块:盒子模型、列表模块、超链接方式 、语言模块 、背景和边框 、文字特效 、多栏布局等。

# 2、CSS网页的美容师

CSS的出现，拯救了混乱的HTML，也拯救了我们web开发者，让我们的网页更加丰富多彩。

CSS最大的贡献就是：让HTML从样式中脱离苦海，实现了HTML专注做结构，样式使用CSS来实现。

如果JavaScript是网页的魔法师，那么CSS就是网页的美容师。

![对比照](./imgs/化妆前后对比图.png)

有人说：没有不漂亮的女人，只有不会打扮的女人。

我想说：没有不好看的网页，只有不会CSS的前端



网页添加CSS和不添加CSS的对比：

带有CSS的页面：

![1524034983019](./imgs/有CSS的网页.png)

没有CSS的页面：

![1524034936871](./imgs/没有CSS的网页.png)

理解：

HTML-->生活：房子、家电等东西。
CSS-->生活：装修房子、布局家电家具等。





# 3、CSS初识

CSS(Cascading Style Sheets的缩写)

CSS通常称为CSS样式表或层叠样式表（级联样式表），主要用于设置HTML页面中的文本内容（字体、大小、对齐方式等）、图片的外形（宽高、边框样式、边距等）以及版面的布局等外观显示样式。

CSS以HTML为基础，提供了丰富的功能，如字体、颜色、背景的控制及整体排版等。而且还可以针对不同的浏览器设置不同的样式。



# 4、CSS样式规则

使用CSS时，需要了解CSS样式规则，具体格式如下：

CSS规则主要由两个主要部分构成：选择器，以及一条或多条声明。

![CSS样式规则](imgs/CSS样式规则.png)

> 在上面的样式规则中：
>
> 1. 选择器用于指定css样式作用的HTML对象，花括号内是对该对象设置的具体样式。
> 2. 属性和属性值之间以“键值对”的形式出现。
> 3. 属性是对指定的对象设置的样式属性，例如字体大小、文本颜色等。
> 4. 属性和属性值之间用英文“：”连接。
> 5. 多个键值对之间使用英文“；”区分。

示例

```css
h1 {  /*选择器*/
    color: red;	/*声明*/
    font-size: 14px;  /*声明*/
}
```



**CSS3 选择器分类**

根据所获取页面中元素的不同，把 CSS3 选择器分为五大类：基本选择器、层次选择器、伪类选择器、伪元素和属性选择器。其中，伪类选择器又分为六种：动态伪类选择器、 目标伪类选择器、语言伪类、UI 元素状态伪类选择器，结构伪类选择器和否定伪类选择器， 如下图所示。

 

![img](http://www.ybao.org/data/upload/201705/f_b70ef562ab15bae0c2b2d5669cb3aaef.png)

本文在第10部分对"基本选择器"和常用的"动态伪类、目标伪类、结构伪类、否定伪类选择器"进行了介绍；在第11部分"CSS复合选择器"中对"层次选择器"、"属性选择器"、"伪元素选择器"进行了介绍。





# 5、CSS引入方式

## 5.1 行内样式表

直接在标签的属性中使用style声明，在style属性中添加css声明即可。

由于要将表现和内容混杂在一起，行内样式表会损失掉样式表的许多优势。请慎用这种方法，例如当样式仅需要在一个元素上应用一次时。

```html
<!--在标签内部再嵌套一个内嵌标签来设置样式-->
<h1>这是一个<span style="color: red;">行内样式表</span>的css</h1>
```



## 5.2 内部样式表

定义在head或body标签中,使用style标签.

当单个文档需要特殊的样式时，就应该使用内部样式表。

```css
/*内部定义的style样式*/
<style type="text/css">
	h1 {
        background-color: deeppink;
        color: blue;
	}
</style>

```



## 5.3 外部样式表

定义在外部的css文件中，需要在head中引入相应的css文件

当样式需要应用于很多页面时，外部样式表将是理想的选择。在使用外部样式表的情况下，你可以通过改变一个文件来改变整个站点的外观。每个页面使用\<link> 标签链接到样式表。

### 5.3.1 html文件中：使用link来导入css文件

```css
/*关联外部的css样式文件*/
<link type="text/css" rel="stylesheet" href="../css/test.css" />

type:定义链接文档的类型，在这里需要指定为"text/css",表示链接的外部文件为css样式表。
rel：定义当前文档与被链接文档之间的关系，在这里需要指定为"stylesheet"，表示被链接的文档是一个样式表文件。
href：定义所链接外部样式表文件的url，可以是相对路径，也可以是绝对路径。
```

### 5.3.2 css文件中：定义CSS样式

```css
h1{
	background-color: rosybrown;
	color: #0000FF;	
}
```



## 5.4 三种样式表总结

|     样式表     |           优点           |           缺点           |    使用情况    |      控制范围      |
| :------------: | :----------------------: | :----------------------: | :------------: | :----------------: |
| **行内样式表** |     书写方便，权重高     | 没有实现结构与样式相分离 |      较少      | 控制一个标签（少） |
| **内部样式表** |   部分结构和样式相分离   |       没有彻底分离       |      较多      | 控制一个页面（中） |
| **外部样式表** | 完全实现结构和样式相分离 |         需要引入         | 最多，强烈推荐 | 控制整个站点（多） |

优先级：

- 优先级是指最终哪个样式规则作用于指定元素； 
- 就近原则；
- 理论：行内>内嵌>引入；
- 实际：内嵌、导入在同一个文件头部，谁离的近谁的优先级高；



# 6、CSS字体属性

## 6.1 font-size：字号大小

```html
<style>
	h1 {
		font-size: 40px;
	}
	h2 {
		font-size: 30px;
	}
	p {
		font-size: 14px;
	}
</style>

<h1>This is heading 1</h1>
<h2>This is heading 2</h2>
<p>This is a paragraph.</p>
```



| 相对长度单位 | 说明                           |
| :----------: | ------------------------------ |
|    **em**    | 相对于当前对象内文本的字体尺寸 |
|    **px**    | 像素                           |

- **em**

  em：相对长度单位。相对于当前对象内文本的字体尺寸。如当前行内文本的字体尺寸未被人为设置，则相当于浏览器的默认字体尺寸。1em=16px

- **px**

  px：像素（Pixel）,相对于设备的长度单位，像素是相对于显示器屏幕分辨率而言的。譬如，WINDOWS的用户所使用的分辨率一般是96像素/英寸。而MAC的用户所使用的分辨率一般是72像素/英寸。

  

## 6.2 font-family：字体

[字体对比网](https://www.fontke.com/)

font-family属性用于设置字体。网页中常用的字体有宋体、微软雅黑、黑体等。例如将网页中所有段落文本的字体都设置为微软雅黑，可以使用如下CSS样式代码：

```css
p {
    font-family:"微软雅黑","黑体","宋体";
}
/*可以同时指定多个字体，中间以逗号隔开，表示如果浏览器不支持第一个字体，则会尝试下一个，直到找到合适的字体*/
```

常用技巧：

> 1. 现在网页中普遍使用14px+。
> 2. 尽量使用偶数的数字字号，ie6等老式浏览器支持奇数会有bug。
> 3. 各种字体之间必须使用英文状态下的逗号“,”分隔。
> 4. 中文字体需要加英文状态下的引号，英文字体一般不需要加引号。当需要设置英文字体时，英文字体名必须位于中文字体名之前。例如：font-family: Arial, "微软雅黑"; 。
> 5. 如果字体名中包含空格、#、$等符号，则该字体必须加英文状态下的单引号或双引号，例如：font-family: "Times New Roman";。
> 6. 尽量使用系统默认字体，保证在任何用户的浏览器中都能正确显示。
> 7. 英文字体要写在中文字体之前
>
> 

## 6.3 CSS Unicode字体

在CSS中设置字体名称，是可以直接写中文的。但是在文件编码（GB2312、utf-8等）不匹配时会产生乱码的错误。xp系统不支持类似“微软雅黑”的中文。

方案一：可以使用英文来替代，比如：font-family:"Microsoft Yahei"; 。

方案二：在CSS中直接使用Unicode编码来写字体名称可以避免这些错误。使用Unicode写中文字体名称，浏览器是可以正确解析的。比如：font-family:"\5FAE\8F6F\96C5\9ED1",表示设置字体为“微软雅黑”。

| 字体名称        | 英文名称        | Unicode编码          |
| --------------- | --------------- | -------------------- |
| **宋体**        | Simsun          | \5B8B\4F53           |
| **新宋体**      | NSimsun         | \65B0\5B8B\4F53      |
| **黑体**        | SimHei          | \9ED1\4F53           |
| **微软雅黑**    | Microsoft YaHei | \5FAE\8F6F\96C5\9ED1 |
| **楷体_GB2312** | KaiTi_GB2312    | \6977\4F53_GB2312    |
| **隶书**        | LiSu            | \96B6\4E66           |
| **幼圆**        | YouYuan         | \5E7C\5706           |
| **华文细黑**    | STXihei         | \534E\6587\7EC6\9ED1 |
| **细明体**      | MingLiU         | \7EC6\660E\4F53      |
| **新细明体**    | PMingLiU        | \65B0\7EC6\660E\4F53 |

## 6.4 font-weight：字体粗细

字体加粗除了用 b 和 strong 标签外，还可以使用CSS来实现，但CSS是没有语义的。

```
font-weight属性用于定义字体的粗细，其可用属性值：bolder、bold、normal、lighter、100~900（100的整数倍）。
```

```html
<style type="text/css">
	p {
		font-weight: normal;
	}
	div {
		font-weight: bold;
	}
	span {
		font-weight: bolder;
	}
</style>

<p>这是normal的文本</p>
<div>这是bold的文本</div>
<span>这是bolder的文本</span>

```

小技巧：

```css
数字 400 等价于 normal， 而 700 等价于 bold。

```



## 6.5 font-style：字体风格

字体倾斜除了用 i 和 em 标签外，可以使用CSS实现，但CSS是没有语义的。

font-style属性用于定义字体风格，如设置斜体、倾斜或正常字体，其可用属性值如下：

- **normal**：默认值，浏览器会显示标准的字体样式。
- **italic**：浏览器会显示斜体的字体样式。
- **oblique**：浏览器会显示倾斜的字体样式。

```html
<style>
	p {
		font-style: normal;
	}		
	div {
		font-style: italic;
	}		
	span {
		font-style: oblique;
	}
</style>

<p>这是一个段落,正常。</p>
<div>这是一个段落,斜体。</div>
<span>这是一个段落,斜体。</span>

```

小技巧：

平时我们很少给文字加斜体，反而是给斜体标签（i，em）改为普通模式。



## 6.6 font综合设置字体样式

font属性用于对字体样式进行综合设置，其基本语法如下：

```css
选择器 {
    font： font-style  font-weight  font-size/line-height  font-family;
}

注意：使用font属性时，必须按照上面语法格式中的顺序书写，不能更换顺序，各个属性以空格隔开。
	其中不需要的属性可以省略（取默认值），但必须保留font-size、font-family属性，否则font属性将不起作用。

```

```html
<style type="text/css">
	p{
		font: italic bold 12px/30px Georgia, serif;
	}
</style>

<p>这是一个设置了字体样式的文本</p>

```

# 7、CSS文本属性

## 7.1 color 文本颜色

color属性用于指定文本的颜色，有3种表现形式。

- color-name：使用颜色名称，如：red
- hex-number：使用十六进制数表示，取值时0~f，每个颜色使用两位表示，如：#ff0000；

​                                 如果颜色值每两位都是相同的，可以简写为一位，比如：#ff0000可以简写为 #f00；

​                                 aabbcc可以简写为 #abc，#aabb12  这种情况就不能简写了；

​                                 要么是6位要么是3位。

- rgb-number：使用rgb颜色值表示，取值0~255，如rgb(255,0,0)，rgba(100%, 0%, 0%, 50%)

  需要注意的是，如果使用RGB代码的百分比颜色值，取值为0时也不能省略百分号，必须写为0%。

```html
<style type="text/css">
	h1 {
		color: red;
	}
	h2 {
		color: #00ff00;
	}
	h3 {
		color: rgb(0, 0, 255);
	}
</style>

<h1>标题1</h1>
<h2>标题2</h2>
<h3>标题3</h3>

```



## 7.2 text-align 文本对齐方式

text-align用于指定块级元素文本的水平对齐方式，取值有left、right、center

```html
<style type="text/css">
	h1 {
		text-align: left;	/*左对齐*/
	}
	h2 {
		text-align: center;	/*居中对齐*/
	}
	h3 {
		text-align: right; /*右对齐*/
	}
</style>

<h1>标题1</h1>
<h2>标题2</h2>
<h3>标题3</h3>	

```



## 7.3 text-decoration 文本修饰

text-decoration用于对文本添加修饰，如下划线、删除线等。有如下取值：

- none：默认，定义标准的文本，没有任何修饰。
- underline：定义在文本下方的一条线
- overline：定义在文本上方的一条线
- line-through：定义穿过文本的一条线

```html
<style type="text/css">
	h1 {
		text-decoration: none;
	}
	h2 {
		text-decoration: overline;
	}		
	h3 {
		text-decoration: line-through;
	}		
	h4 {
		text-decoration: underline;
	}
	h5 {
		text-decoration: blink;
	}
</style>

```

**使用技巧**：text-decoration: none; 去掉超链接标签a标签的下划线。



## 7.4 text-transform 文本转换

text-transform用于转换文本的大小写（主要用于英文），其取值有：

- none：默认
- capitalize：文本中每个单词以大写字母开头
- uppercase：所有单词字母都大写
- lowercase：所有单词字母都小写

```html
<style>
	h1 {text-transform:uppercase;}
	h2 {text-transform:lowercase;}
	h3 {text-transform:capitalize;}
</style>

```



## 7.5 text-indent 文本缩进

text-indent 属性规定文本块中首行文本的缩进。取值有：

- 数值：表示像素值
- 百分比：基于父元素宽度的百分比的缩进。

**注意：** 负值是允许的。如果值是负数，将第一行左缩进。

```html
<style>
	p {
        text-indent:50px;
    }
</style>

<!-- 小技巧： 首行缩进2字符使用 2em -->

```

## 

## 7.6  text-shadow 文本阴影

text-shadow用于设置文本的阴影效果。语法格式是

```html
text-shadow: h-shadow v-shadow blur color;
```

- h-shadow：必需。水平阴影的位置。允许负值。horizontal
- v-shadow：必需。垂直阴影的位置。允许负值。 vertical
- blur：可选。模糊的距离。
- color：可选。阴影的颜色。

```html
<style type="text/css">
	h1 {
		text-shadow: 2px 2px #FF0000;
	}	
	h2 {
		text-shadow: 2px 2px 8px #FF0000;
	}		
	h3 {
		color: white;
		text-shadow: 2px 2px 4px #000000;
	}		
	h4 {
		text-shadow: 0 0 3px #FF0000;
	}
</style>

```



## 7.7 direction 文本方向

direction 用于指定块级文本的方向。取值如下：

ltr：默认的，文本方向从左到右 left to right

rtl：文本方向从右到左。right to left

```html
<style type="text/css">
	p {
		direction: ltr;
	}		
	div {
		direction: rtl;
	}
</style>

```

需要注意的是如果是设置rtl属性的时候文字的前后顺序是不变的 ，如果需要文字方向改变，则需要加unicode-bidi属性

```css
div 
{
     direction: rtl;
     unicode-bidi:bidi-override;
}

```



## 7.8 letter-spacing 字符间距

letter-spacing 属性增加或减少字母/汉字间的空白（字符间距），使用数值表示，可以是负数。

```html
<style>
	h1 {
        letter-spacing:2px;
  	}
	h2 {
      	letter-spacing:-3px;
  	}
</style>

```



## 7.9 word-spacing 字间距

word-spacing属性增加或减少单词之间的空白（如果文本中没有出现空白符，该属性不起作用 ），允许使用负值。

```html
<style>
  p{ 
      word-spacing:30px;
  }
</style>
<p>
    Age has reached the end of the beginning of a word. May be guilty in his seems to passing a lot of different life became the appearance of the same day; May be back in the past, to oneself the paranoid weird belief disillusionment, these days, my mi
</p>

```



## 7.10 line-height 行高

line-height 用于设置行高。取值如下：

- number：设置数字，此数字会与当前的字体尺寸相乘来设置行间距。

- length：设置固定的行间距。

- %：基于当前字体尺寸的百分比行间距。

  注意：一般情况下，行距比字号大7 8像素即可。

```html
<style>
    span {
    	line-height:2;
    }
    p {
        line-height:20px;
    }
    div {
        line-height:100%;
    }
</style>

```

**使用技巧**：在一行的盒子内，我们设定行高等于盒子的高度，就可以使文字垂直居中。

## 7.11 综合案例

案例一：

![搜索趣图](imgs/fontstudy.png)

分析：宽、高、边框border: 1px solid black、字体大小、水平居中、垂直居中、字体，字间距



# 8、基本选择器

要想将CSS样式应用于特定的HTML元素，首先需要找到该目标元素。在CSS中，执行这一任务的样式规则部分被称为选择器。



## 8.1 标签选择器（元素选择器）

标签选择器是指用HTML标签名作为选择器，按标签名称分类，为页面中某一类标签指定统一的CSS样式。其基本语法格式如下：

```
标签名{属性1：属性值1; 属性2：属性值2; ...}

```

标签选择器最大的优点是能快速为页面中同类型的标签统一样式，同时这也是它的缺点，不能设计差异化样式。

示例：

```css
h1 {
    color: red;
}

p {
    color: green;
}

```



## 8.2 id选择器

id选择器使用“**#**”进行标识，后面紧跟id值，基本语法格式如下：

```html
#id值{属性1：属性值1; 属性2：属性值2; ...}

<标签名 id="id值"></标签名>

```

该语法中，id名即为HTML元素的id属性值，大多数HTML元素都可以定义id属性，元素的id值是唯一的，只能对应于文档中某一个具体的元素。用法基本与类选择器相同。

```html
<div class="lin">林黛玉</div>	<!-- 使用类选择器 -->
<div id="xue">薛宝钗</div>		<!-- 使用id选择器 -->

```

```css
<style>
	.lin {			/*类选择器， 在元素中使用class属性*/
		color: blue;
	}
	#xue {			/*id选择器， 在元素中使用id属性*/
		color: red;
	}
</style>

```



## 8.3 类选择器

类选择器使用“**.**”（英文点）进行标识，后面紧跟类名，其基本语法格式如下：

```HTML
定义：
.类名{属性1：属性值1; 属性2：属性值2; ...}

调用：
<标签名 class="类名"></标签名>

```

类选择器最大的优势是可以为元素对象定义单独或相同的样式。

示例：

```html
<div class="demo">这是一个div</div>

```

```css
.demo {
    color: red;
}

```



## 8.4 多类选择器

我们可以给标签指定多个类名，从而达到更多的选择目的。

```html
<!--在class属性中使用多个类名，表示同时满足多个样式 -->
<div class="font20 red fontWeight">西游记</div> 
<div class="font20">红楼梦</div>
<div class="font14 fontWeight">三国演义</div>
<div class="font14">水浒传</div>

```

```css
<style>
	.font20 {
		font-size: 20px;
	}
	.font14 {
		font-size: 14px;
	}
	.red {
		color: red;
	}
	.fontWeight {
		font-weight: bold;
	}
</style>

```

![1524122555963](imgs/多类名选择器.png)

注意：

> 1. 样式显示效果跟HTML元素中的类名先后顺序没有关系，受CSS样式书写的上下顺序有关。
> 2. 各个类名中间用空格隔开

多类名选择器在后期布局较为复杂的情况下使用较多。



W3C标准规定，在同一个页面内，不允许有相同值的id对象出现，但是允许相同值的class。

类选择器（class）好比人的名字，可以重复使用，如：李伟、张伟

id选择器（id）好比人的身份证号，是唯一的，不允许重复，只能使用一次。





# 9、CSS复合选择器

复合选择器是由两个或多个基础选择器，通过不同的方式组合而成的，目的是为了可以选择更准确更精细的目标元素标签。

## 9.1 交集选择器

交集选择器由两个选择器构成，其中第一个为标签选择器，第二个为class选择器，两个选择器之间不能有空格，如h1.red。

![交集选择器](imgs/交集选择器.png)

**记忆技巧：**

交集选择器是并且的意思，即...又...的意思

**注意点：**

```
1、选择器之间没有任何的连接符号
2、选择器可以是class，也可以是id，还可以是标签，但标签要放在前面

比如： p.one 表示选择类名为.one的段落标签。


```

示例：

```html
<p class="red">段落1</p>
<p id="pink">段落2</p>
<p class="red" id="pink">段落3</p>

```

```css
<style type="text/css">
	p.red {
		color: red;
	}
	p#pink {
		color: pink;
	}
	.red#pink {
		color: blue;
	}
</style>

```



## 9.2 并集选择器

并集选择器是各个选择器通过**逗号连接**而成的，任何形式的选择器，都可以作为并集选择器的一部分。如果某些选择器定义的样式完全相同，或部分相同，就可以使用并集选择器。

![并集](imgs/并集选择器.png)

**记忆技巧：**

并集选择器表示 和 的意思，只要使用逗号分隔，所有选择器都会执行后面的样式。

```css
比如： .one, p, #id {color:red;} 表示.one  p  #id这3个选择器都会执行同一个样式，通常用于集体声明。

```

示例：

```html
<div>这是一个div</div>
<p>段落</p>
<h1>孙悟空</h1>
<h1 class="pig">猪八戒</h1>
<h2>沙悟净</h2>
<h2 id="sanzang">唐三藏</h2>

```

```css
<style type="text/css">
	div, 
	p,
	.pig,
	#sanzang {
		color: red;
	}			
</style>

```



## 9.3 后代选择器

元素之间的关系有：

​       子代：父亲和儿子；

​       后代：包括子子孙孙；

​       兄弟：他们是并列的标签；

后代选择器又称为包含选择器，用来选择元素或元素组的后代。其写法就是把外层标签写在前面，中间用空格分隔。当标签发生嵌套时，内层标签就成为外层标签的后代。

i![后代](imgs/后代选择器.png)

子孙后代都可以这么选择。或者说，它能选择任何包含在内的标签。

示例：

```html
<p>王者荣耀</p>

<div>
	<p>王源</p>
</div>

<div class="wangjianlin">
	<p>王思聪</p>
</div>

<div id="wang">
	<p>王宝强</p>
</div>

```

```css
<style type="text/css">
	div p {
		color: red;
	}
	.wangjianlin p {
		color: green;
	}
	#wang p{
		color: blue;
	}
</style>

```



## 9.4 子元素选择器

子元素选择器只能选择作为其元素子元素的元素。其写法就是父亲标签写在前面，子级标签写在后面，中间跟一个“>”进行连接,注意，符号左右两侧各保留一个空格。

![子元素](imgs/子元素选择器.png)



注意：这里的子元素表示**亲儿子**，不包含孙子、重孙子之类。

示例：

```html
<ul class="nav">
	<li>一级菜单
		<ul>
			<li>二级菜单</li>
			<li>二级菜单</li>
			<li>二级菜单</li>
		</ul>
	</li>
</ul>

```

```css
<style type="text/css">
	.nav li { /*后代选择器*/
		border:1px solid red;
	}
	.nav > li { /*子元素选择器*/
		border:1px solid red;
	}
</style>

/*子级元素选择器会覆盖后代选择器，但是只覆盖了一级菜单（.nav的儿子）*/

```



# 10、CSS背景（background）

CSS可以添加背景颜色和背景图片。

| background-color                                             | 背景颜色         |
| ------------------------------------------------------------ | ---------------- |
| **background-image**                                         | 背景图片地址     |
| **background-repeat**                                        | 是否平铺         |
| **background-position**                                      | 背景位置         |
| **background-attachment**                                    | 背景固定还是滚动 |
| 背景的合写（复合属性）                                       |                  |
| **background**: 背景颜色  背景图片地址  背景平铺  背景滚动  背景位置 |                  |

## 10.1 背景颜色（background-color）

background-color属性设置一个元素的背景颜色。元素的背景是元素的总大小，包括填充和边界（但不包括外边距）。

指定背景颜色透明时可使用transparent作为属性值。默认是transparent

语法格式：

```css
background-color: red;
background-color: transparent;	/*透明*/

```



## 10.2 背景图片（background-image）

background-image属性设置一个元素的背景图像。元素的背景是元素的总大小，包括填充和边界（但不包括边距）。默认情况下，background-image放置在元素的左上角，并重复垂直和水平方向。

提示：请设置一种可用的背景颜色，这样的话，假如背景图像不可用，可以使用背景色带代替。

语法格式：

```css
background-image: url(图片路径);	/*设置图片显示*/

```

示例：

```html
<div id="example1"></div>

```

```css
#example1 {
	width: 500px;
	height: 300px;
	background-image: url(../img/a1.PNG);
}

```



## 10.3 背景平铺（background-repeat）

设置如何平铺对象的 background-image 属性。默认情况下，重复background-image的垂直和水平方向。

语法格式：

```css
background-repeat: repeat-y; 

```

属性值：

| 值        | 说明                           |
| --------- | ------------------------------ |
| repeat    | 背景图像将向垂直和水平方向重复 |
| repeat-x  | 只有在水平方向会重复背景图像   |
| repeat-y  | 只有在垂直方向会重复背景图像   |
| no-repeat | 不会重复                       |

示例：

```css
background-image: url('paper.gif');
background-repeat: no-repeat;

```



## 10.4 背景位置（background-position）

background-position属性设置背景图像的起始位置

语法：

```css

background-position: 50px 100px;

```



## 10.5 背景缩放（CSS3）

通过background-size设置背景图片的尺寸。其参数设置如下：

1.可以设置长度单位（px）或百分比（设置百分比时，参照盒子的宽高）。

2.设置为cover时，会自动调整缩放比例，保证图片始终填充满背景区域，如有溢出部分则会被隐藏。

3.设置为contain时，会自动调整缩放比例，保证图片始终完整显示在背景区域。

```css
background-image: url(../img/blue.jpg);
background-size: 300px 100px;
/*background-size: contain;*/
/*background-size: cover;*/

```

示例：

```css
div {
	width: 500px;
	height: 500px;
	background-color: pink;
	background-image: url(img/boy.png);
	background-size: 300px 100px;
	background-repeat: no-repeat;
}

```



# 11、盒子模型

其实，CSS就三大模块：盒子模型、浮动、定位。

所谓盒子模型就是把HTML页面中的元素看作是一个矩形的盒子，也就是一个装内容的容器。每个矩形都由元素的内容、内边距（padding）、边框（border）和外边距（margin）组成

![标准](imgs/标准盒子模型.jpg)



## 11.1 盒子边框（border）

边框就是元素最外层的包装。CSS边框属性允许你指定一个元素边框的样式和颜色。

语法：

```css
border： border-width || border-style || border-color
```

- **border-width**：用于指定边框的粗细。
- **border-style**：用于定义边框的样式。
- **border-color**：用于设置边框的颜色。



### 11.1.1 边框颜色

- name - 指定颜色的名称，如 "red"
- RGB - 指定 RGB 值, 如 "rgb(255,0,0)"
- Hex - 指定16进制值, 如 "#ff0000"

```
border-color:#98bf21;
```

### 11.1.2 边框的粗细

通过 border-width 属性为边框指定宽度

```
border-width:5px;
```

### 11.1.3 边框的样式

- dotted: 定义一个点线边框
- dashed: 定义一个虚线边框
- solid: 定义实线边框

```
border-style:solid;
```



## 11.2 内边距（padding）

padding属性用于设置内边距。是指边框与内容之间的距离。

**padding-top**: 上内边距

**padding-right**:  右内边距

**padding-bottom**: 下内边距

**padding-left**:  左内边距

**padding**: 上右下左内边距

```
padding-top:25px;
padding-bottom:25px;
padding-right:50px;
padding-left:50px;
```



## 11.3 外边距（margin）

margin属性用于设置外边距。设置外边距会在元素之间创建“空白”，这段空白通常不能放置其他内容。

**margin-top**:  上外边距

**margin-right**:   右外边距

**margin-bottom**:  下外边距

**margin-left**:   左外边距

**margin**:  上   右   下   左

实现水平居中：

```css
.header {
	width: 960px;
  	margin: 0 auto;	/*表示上下外边距为0，左右水平居中*/
}

```

> ###### 清除元素的默认内外边距

为了更方便地控制网页中的元素，制作网页时，可以使用如下代码清除元素默认的内外边距：

```css
* {
	padding: 0;	/*清除内边距*/
  	margin: 0;	/*清除外边距*/
}

```

###### 

# 12、弹性盒子

Flex 是 Flexible Box 的缩写，意为"弹性布局"，用来为盒状模型提供最大的灵活性。

```
.box{
  display: flex;
}
```

采用 Flex 布局的元素，称为 Flex 容器（flex container），简称"容器"。它的所有子元素自动成为容器成员，称为 Flex 项目（flex item），简称"项目"。

![](imgs/12弹性盒子-01.png)

容器默认存在两根轴：水平的主轴（main axis）和垂直的交叉轴（cross axis）。

## 12.1 容器的属性

- flex-direction
- flex-wrap
- justify-content
- align-items
- align-content

### 12.1.1 flex-direction属性

flex-direction属性决定主轴的方向

```
.box {
  flex-direction: row | row-reverse | column | column-reverse;
}
```

![](imgs/12弹性盒子-02.png)

- `row`（默认值）：主轴为水平方向，起点在左端。
- `row-reverse`：主轴为水平方向，起点在右端。
- `column`：主轴为垂直方向，起点在上沿。
- `column-reverse`：主轴为垂直方向，起点在下沿。



### 12.1.2 flex-wrap属性

```css
.box{
  flex-wrap: nowrap | wrap | wrap-reverse;
}
```

(1)  nowrap:不换行

![](imgs/12弹性盒子-03.png)

(2) wrap：换行，第一行在上方

![](imgs/12弹性盒子-04.jpg)



(3) wrap-reverse：换行，第一行在下方

![](imgs/12弹性盒子-05.jpg)

### 12.1.3 justify-content属性

justify-content属性定义了项目在主轴上的对齐方式

```
.box {
  justify-content: flex-start | flex-end | center | space-between | space-around;
}
```

![](imgs/12弹性盒子-06.png)

- `flex-start`（默认值）：左对齐
- `flex-end`：右对齐
- `center`： 居中
- `space-between`：两端对齐，项目之间的间隔都相等。
- `space-around`：每个项目两侧的间隔相等。所以，项目之间的间隔比项目与边框的间隔大一倍。



### 12.1.4 align-items属性

align-items属性定义项目在交叉轴上如何对齐。

```
.box {
  align-items: flex-start | flex-end | center | baseline | stretch;
}
```

![](imgs/12弹性盒子-07.png)

- `flex-start`：交叉轴的起点对齐。
- `flex-end`：交叉轴的终点对齐。
- `center`：交叉轴的中点对齐。
- `baseline`: 项目的第一行文字的基线对齐。
- `stretch`（默认值）：如果项目未设置高度或设为auto，将占满整个容器的高度。

## 12.2 项目的属性

- `order`
- `flex-grow`
- `align-self`

### 12.2.1 order属性

属性定义项目的排列顺序。数值越小，排列越靠前，默认为0。

```css
.item {
  order: <integer>;
}
```

![](imgs/12弹性盒子-09.png)

### 12.2.2 flex-grow属性

flex-grow属性定义项目的放大比例，默认为0

```css
.item {
  flex-grow: <number>; /* default 0 */
}
```

![](imgs/12弹性盒子-10.png)



### 12.2.3 align-self属性

```css
.item {
  align-self: auto | flex-start | flex-end | center | baseline | stretch;
}
```

![](imgs/12弹性盒子-11.png)

### 12.2 综合案例

![](imgs/12弹性盒子-12.jpg)

# 13定位

第一幅图：红色的小方块可以在图片上移动。

![1526047534620](imgs/13-定位01.gif)



第二幅图：左右箭头可以切换图片

![1526047791912](imgs/13-定位02.gif)



## 13.1 元素的定位属性

元素的定位属性主要包括**定位模式**和**边偏移**两部分

| 边偏移属性 | 描述                                           |
| ---------- | ---------------------------------------------- |
| top        | 顶端偏移量，定义元素相对于其父元素上边线的距离 |
| bottom     | 底部偏移量，定义元素相对于其父元素下边线的距离 |
| left       | 左侧偏移量，定义元素相对于其父元素左边线的距离 |
| right      | 右侧偏移量，定义元素相对于其父元素右边线的距离 |

定位要与边偏移一起搭配使用，如top: 100px; left:30px;



### 13.1.1 定位模式

在CSS中，position属性用于定义元素的定位模式，其基本语法如下：

```css
选择器 {
    position:  属性值;
}

```

position属性的常用值

| 属性值   | 描述                                             |
| -------- | ------------------------------------------------ |
| static   | 默认值，自动定位。                               |
| relative | 相对位置，相对于其原文档流的位置进行定位         |
| absolute | 绝对定位，相对于其上一个已经定位的父元素进行定位 |
| fixed    | 固定定位，相对于浏览器窗口是固定位置             |

#### (1) 静态定位static

静态定位是所有元素的默认定位方式，当position属性的取值为static时，可以将元素定位于静态位置。所谓静态位置就是各个元素在HTML文档流中默认的位置。

在静态定位状态下，无法通过偏移属性（top、bottom、left、right）来改变元素的位置。

一般用来清除定位，比如一个原来有定位的盒子，不写定位了，就可以加static



#### (2) 相对定位relative

**设置为相对定位的元素框会偏移某个距离。元素仍然保持其未定位前的形状，它原本所占的空间仍保留。** 

如果对一个元素进行相对定位，它将出现在它所在的位置上。然后，可以通过设置垂直或水平位置，让这个元素“相对于”它的起点进行移动。 

示例：如果将 top 设置为 20px，那么框将在原位置顶部下面 20 像素的地方。如果 left 设置为 30 像素，那么会在元素左边创建 30 像素的空间，也就是将元素向右移动。 

```css
#box_relative {
  position: relative;
  left: 30px;
  top: 20px;
}

```

![相对定位](imgs/13-定位03.gif)

#### (3) 绝对定位absolute

```css
#box_relative {
  position: absolute;
  left: 30px;
  top: 20px;
}

```

![绝对定位](imgs/13-定位04.gif)







#### （4）固定定位fixed

固定定位是绝对定位的一种特殊形式，它以**浏览器窗口**作为参照物来定义网页元素。当position属性的取值为fixed时，即可将元素的定位模式设置为固定定位。

当对元素设置固定定位后，它将脱离标准文档流的控制，始终依据浏**览器窗口**来定义自己的显示位置。不管浏览器滚动条如何滚动，也不管浏览器窗口大小如何变化，该元素都会始终显示在浏览器窗口的固定位置。

脱离文档流：fixed、absolute。



#### （5）叠放次序（z-index）

当多个元素同时设置定位时，定位元素之间有可能发生重叠。

拥有更高堆叠顺序的元素总是会处于堆叠顺序较低的元素的上面。 

```html
<h1>This is a heading</h1>
<img src="./img/a0.png" width="100" height="140" />
<p>因为图像元素设置了 z-index 属性值为 -1, 所以它会显示在文字之后。</p>
```

```css
img {
	position:absolute;
	left:0px;
	top:0px;
	z-index:1;
}
```

在CSS中，要想调整重叠定位元素的堆叠顺序，可以对定位元素使用z-index层叠等级属性，其取值可为正整数、负整数、0.

#### 案例：

![搜索趣图](E:/04临时资料/01课件/02CSS基础/图片/mi-index.jpg)





## 14、元素的显示隐藏

- display属性 

  - display:none;  隐藏元素，不是删除，元素看不见了，但是元素一直存在页面中,但是不占位置
  - display:block; 显示元素

  特点隐藏之后不保留位置

- visibility属性

  - visibility：hidden,隐藏元素，但是占有位置
  - visibility:visible，显示元素

来两个盒子，第一个盒子隐藏显示

- display:none第一个盒子隐藏的时候，不占位置
- visibility：hidden:第一个盒子隐藏的时候，占位置。

## 15、overflow

overflow 属性规定当内容溢出元素框时发生的事情。 

| visible | 默认值。内容不会被修剪，会呈现在元素框之外。                 |
| ------- | ------------------------------------------------------------ |
| hidden  | 内容会被修剪，并且其余内容是不可见的。**用的最多**           |
| scroll  | 内容会被修剪，但是浏览器会显示滚动条以便查看其余的内容。一直会显示滚动条 |
| auto    | 如果内容被修剪，则浏览器会显示滚动条以便查看其余的内容。如果内容超出盒子大小，则会显示滚动条，反之不显示 |

> 

