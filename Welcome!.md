#Welcome to the adri326.github.io wiki!

This repository is a project that I am running, to create a big standalone CSS framework. This project is based on the multitude of possibilities of website, which can be accessed only using a class name. Example:
```
<body class="blue-main">
  <div class="small-bar mainBG">This bar will be displayed with a blue background</div>
</body>
```
And if one day you would like to change the color scheme of your website, you can easily change it just by modifying the color name in the ```body``` element.

Maybe you noticed the ```small-bar``` class, this allows you to create an small horizontal bar where you can put text in it. Additionally, you can change the size of this element just by changing its class; There are a few basic elements : 
* very-seal-bar
* small-bar
* medium-bar
* big-bar
* very-small-circle [-hover]
* small-circle [-hover]
* medium-circle [-hover]
* *horizontal-line*
* *vertical-line*

All of those elements needs an background color, else they'll be transparent (and useless)

The ```horizontal-line``` class and the ```vertical-line``` class needs an additional class which specifies its size:
* small-line
* medium-line
* big-line