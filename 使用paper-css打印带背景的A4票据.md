下面的代码，是利用paper css库，实现利用已设计好的pdf文件作为背景，然后使用绝对定位在背景图片上填写动态内容，最后使用浏览器打印出填写后的pdf，具体步骤如下

1. 准备一个设计好的pdf文件
2. 使用pdf24工具 https://tools.pdf24.org/en/pdf-to-images ，把pdf转换成DPI为300的png图片
3. 在css style中，为`.sheet`设置背景图像
4. 使用css绝对定位，在特定的区域设置div， 填写内容
5. 在chrome打印的时候，不要忘勾选打印背景图片

```html
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="utf-8">
  <title>A4 Report</title>

  <!-- Normalize or reset CSS with your favorite library -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/normalize/7.0.0/normalize.min.css">

  <!-- Load paper.css for happy printing -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/paper-css/0.4.1/paper.css">

  <!-- Set page size here: A5, A4 or A3 -->
  <!-- Set also "landscape" if you need -->
  <style>
	@page { 
	    size: A4
	}
        
        /* Add Google Fonts */
        @import url('https://fonts.googleapis.com/css2?family=Hanuman:wght@100..900');
        @import url('https://fonts.googleapis.com/css2?family=Moul');
        @import url('https://fonts.googleapis.com/css2?family=Noto+Sans+SC:wght@100..900');

        .sheet  {
            background-image: url('0.png');
            background-position: center; /* 居中显示 */
	    background-size: contain;
        }
	/* 绝对定位div样式 */
        .positioned-div {
            position: absolute; /* 绝对定位 */
	    top: 40mm;
	    left: 20mm;
            width: 50mm; /* 示例宽度 */
            height: 30mm; /* 示例高度 */
            border: 2px solid red; /* 红色边框 */
            background-color: rgba(255, 255, 0, 0.5); /* 半透明黄色背景，方便观察 */
            text-align: center;
            line-height: 30mm;
            font-size: 16px;
            color: black;
        }
  </style>
</head>

<!-- Set "A5", "A4" or "A3" for class name -->
<!-- Set also "landscape" if you need -->
<body class="A4">

  <!-- Each sheet element should have the class "sheet" -->
  <!-- "padding-**mm" is optional: you can set 10, 15, 20 or 25 -->
  <section class="sheet padding-10mm"">

    <!-- Write HTML just like a web page -->
    <article>This is an A4 document.</article>
    <div class="positioned-div"></div>

  </section>

</body>

</html>

```