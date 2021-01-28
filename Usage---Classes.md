# Usage
All HTML tags have a custom CSS style, so simply start with your basic tags to see the design theme of the stylesheet.

## Custom Classes
As for the custom classes, you will need to enter one of the following into the ```html class=""``` property of your element. 

### Buttons:
* btn_yourcolour
```html
<button class="btn_purple">I'm a purple button!</button>
```

* btn_empt_yourcolour
```html
<button class="btn_empt_purple">I'm a purple button!</button>
```

### Notifications:
* notif_norm
```html
<div class="notif_norm">
<p>A normal, non threatening notification.</p>
</div>
```
* notif_cor
```html
<div class="notif_cor">
<p>Correct notification / success.</p>
</div>
```
* notif_warn
```html
<div class="notif_warn">
<p>An abnormal, somewhat threatening notification.</p>
</div>
```
* notif_danger
```html
<div class="notif_danger">
<p>A threatening notification.</p>
</div>
```

### Navigation:
* nav-li
```html
<div class="nav-li">
<h2>Light Navbar</h2>
<a class="selected" href="">Home</a> | <a href="">About</a> | <a href="">Contact</a> | <a href="">More</a>
<br>
</div>
```

* nav-drk
```html
<div class="nav-drk">
<h2>Dark Navbar</h2>
<a class="selected" href="">Home</a> | <a href="">About</a> | <a href="">Contact</a> | <a href="">More</a>
<br>
</div>
```

### Images
Normal image tags have been made repsonsive, however there are other classes availible: 
* image_large
```html
<img src="" class="image_large" alt="">
```

### % Text / Headings
Default heading tags have been modified to the Arial font family however, there are options available for scaling your text based on %:
* text_yoursize
  * Range: 25, 50, 75, 100, 150, 200, 250, 300, 350, 400, 450, 500
```html
<p class="text_500">SimplyCSS Huge</p>
```
```html
<p class="text_300">SimplyCSS Heading</p>
```
```html
<p class="text_25">SimplyCSS Tiny</p>
```

### Padded Containers
There are options available for custom padded containers.

* container_padPX
Container sizes are supported from 10px and 50px. (for example, container_pad10 or container_pad30)
```html
<div class="container_pad40">
</div>
```