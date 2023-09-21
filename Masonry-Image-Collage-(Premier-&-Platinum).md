![collage](https://github.com/clube-fed/essential-templates-2020/assets/117372265/99fc7980-8d5c-4d33-aa6e-5ca37cf314bd)

Using Masonry takes a bit of prep-work but afterwards it makes dealing with the weird Collage setups a lot easier. General setup is using minipages, but it can also work with a Carousel Photo Album.

**Somethings to keep in mind:**
* Order is left to right, top to bottom. All Grid Items are absolute positioned.

* You will want even numbers that add up a total. If you have 1600 wide and its divided up into 4 columns like the first image you will want each column to be tied to it while ignoring any padding/margins. So first column would be 25% or 400 second column another 25% and 400, while the last column which takes up two spaces would be 50% or 800 wide. Its important to also match heights, lets say the first image is 600 tall for the first image. You'd then want all the other images to be 300 high since they are half the height of the first image.

* Borders, Padding, Margin and so on can complicate the setup a lot more than it needs and causes alignment problems. Simplest method I've found to avoid any of these issues is if you need a gutter that is not ridiculous (Less than 20px) is to have a div inside the grid item and then use an after to overlay a border of what you need, while foregoing any padding, margins, or borders on the grid-item itself. This would have an issue working for non-solid backgrounds but I've not run into one of those yet with one of these collages.

* Items do not need to be images (Example 1) but the content that goes into those sections will need to be restricted in size since any content that exceeds the height of the row its on will be lost.

* You can hide items as needed as long as what is left over makes a sensible grid. (Example 1)

**Required Scripts:**
```html
<script type="text/javascript" language="javascript" src="https://static.clubessential.com/sites/A_Master/library/css/rhClub_css/Wiki/masonry.min.js"></script>
<script>
$j(window).bind("load", function() {
  /* Image Masonry */
  if($j('.image-collage .grid-item')[0]){
    var elem = document.querySelector('.image-collage .grid');
    var msnry = new Masonry( elem, {
      // options
      columnWidth: '.image-collage .grid-sizer',
      itemSelector: '.image-collage .grid-item'
    });
  }
});
</script>
```

# [Example 1 | Demo Link](https://www.ceclients.com/sites/TheVintageClub23/default.aspx?p=dynamicmodule&pageid=393040&ssid=314948&vnf=1)
![collage1](https://github.com/clube-fed/essential-templates-2020/assets/117372265/a887b213-e326-47db-91dc-216342dcc836)

This example has content blended in, but it needs to be of a certain size or it will break. I'd recommend having minimum padding on the content so as to give as much space as possible for autosizing to work. This example also has several grid items being hidden at different breakpoints to maintain a reasonable size since it does contain text.


**Required Scripts:**
```html
<script type="text/javascript" language="javascript" src="https://static.clubessential.com/sites/A_Master/library/css/rhClub_css/Wiki/masonry.min.js">
<script>
$j(window).bind("load", function() {
  /* Image Masonry */
  if($j('.image-collage .grid-item')[0]){
    var elem = document.querySelector('.grid');
    var msnry = new Masonry( elem, {
      // options
      columnWidth: '.image-collage .grid-sizer',
      itemSelector: '.image-collage .grid-item'
    });
  }
});
</script>
```

**Required CSS:**
```html
.image-collage .mpContent img{ width: 100%; }
.image-collage .clickToEditDiv{ position: absolute; top: 0; left: 0; }
.image-collage .grid-item, .image-collage .grid-sizer{ width: 25%; position: relative; min-height: 20px; }
.image-collage .grid-item .mpContent:after { content: ''; position: absolute; top: 0; left: 0; right: 0; bottom: 0; border: 1px solid #fff; }
.image-collage .grid-item--width2{ width: 50%; }
.image-collage .grid-item.content img{ width: 100%; }
.image-collage .grid-item.content .mpContent{
  position: absolute; top: 0; left: 0; right: 0; bottom: 0;
  max-width: 470px; margin: 0 auto; padding: 45px 15px;
  display: flex;
  flex-wrap: wrap;
  flex-direction: column;
  justify-content: center; 
}
@media(max-width: 1099px){
	.image-collage .grid-item, .image-collage .grid-sizer{ width: 33.333333333333333%; }
	.image-collage .grid-item--width2{ width: 66.666666666666666%; }
	.image-collage .grid-item.hide-first{ display: none; }
}
@media(max-width: 800px){
	.image-collage .grid-item, .grid-sizer{ width: 50%; }
	.image-collage .grid-item--width2{ width: 100%; }
	.image-collage .grid-item.hide-second{ display: none; }
	.image-collage .grid-item.content img{ display: none; }
	.image-collage .grid-item.content .mpContent{ position: relative; }
}
```

**Required HTML:**
```html
<div class="image-collage">
<div class="grid">
<div class="grid-sizer"></div>
<div class="grid-gutter"></div>
<div class="grid-item grid-item--width2 content">Minipage</div>
<div class="grid-item grid-item--width2 hide-first">Minipage</div>
<div class="grid-item hide-first">Minipage</div>
<div class="grid-item hide-second">Minipage</div>
<div class="grid-item hide-second">Minipage</div>
<div class="grid-item grid-item--width2">Minipage</div>
</div>
</div>
```

***

# [Example 2 | Demo Link](https://clubpelicanbay.com/default.aspx?p=dynamicmodule&pageid=30&ssid=100053&vnf=1)
![collage2](https://github.com/clube-fed/essential-templates-2020/assets/117372265/2bc2eb95-155e-427f-813f-8417628549b2)

**Required Scripts:**
```html
<script type="text/javascript" language="javascript" src="https://static.clubessential.com/sites/A_Master/library/css/rhClub_css/Wiki/masonry.min.js">
<script>
$j(window).bind("load", function() {
  /* Image Masonry */
  if($j('.image-collage .grid-item')[0]){
    var elem = document.querySelector('.grid');
    var msnry = new Masonry( elem, {
      // options
      columnWidth: '.image-collage .grid-sizer',
      itemSelector: '.image-collage .grid-item'
    });
  }
});
</script>
```

**Required CSS:**
```html
.image-collage{ width: 100%; max-width: 1630px; overflow: hidden; padding: 100px 15px; margin: 0 auto; }
@media (max-width: 1400px) {
  .image-collage{ padding: 80px 15px; } 
}
@media (max-width: 1200px) {
  .image-collage{ padding: 60px 15px; } 
}
@media (max-width: 1000px) {
  .image-collage{ padding: 40px 15px; } 
}
@media (max-width: 700px) {
  .image-collage{ padding: 15px; } 
}
.image-collage .mpContent img{ width: 100%; }
.image-collage .clickToEditDiv{ position: absolute; top: 0; left: 0; }
.image-collage .grid-item, .image-collage .grid-sizer{ width: 25%; position: relative; min-height: 20px; }
.image-collage .grid-item--width2{ width: 50%; }
.image-collage .grid-item .mpContent:after{ content: ''; position: absolute; top: 0; left: 0; right: 0; bottom: 0; border: 5px solid #fff; }
```

**Required HTML:**
```html
<div class="image-collage">
<div class="grid">
<div class="grid-sizer"></div>
<div class="grid-gutter"></div>
<div class="grid-item grid-item--width2">Minipage</div>
<div class="grid-item">Minipage</div>
<div class="grid-item">Minipage</div>
<div class="grid-item">Minipage</div>
<div class="grid-item grid-item--width2">Minipage</div>
</div>
</div>
```

***

# [Example 3 (Carousel Album Fixed Amount): Demo Link](https://www.ironoaksaz.com/default.aspx?p=dynamicmodule&pageid=242&ssid=100340&vnf=1)
![collage3](https://github.com/clube-fed/essential-templates-2020/assets/117372265/ce3650ce-7fc1-4d1b-a3b9-68adbee3ae68)

This is an example of a Carousel Album using a fixed amount of images (16 in this case) to achieve a offset look.

* You will want to make sure that for Columns and Thumbs you have All selected as the option so all Thumbnails are displayed on page. Pagination will break the layout.

* Can restrict images beyond a certain count using CSS / JS as a fallback (Images will still load in initially obviously but they will not break the layout at least) IE for Items beyond 16 which is the example amount:

**CSS:**
```html
.image-collage .grid-item:nth-child(n+17){ display: none; }
```
**JS (OnPluginLoadFinish):**
```html
$j('.image-collage .grid-item:nth-child(n+17)').remove();
```
* Several wrapping items are intentional (image-collage top level, image-grid + grid internal). In order to allow padding and backgrounds if needed without breaking the setup for the JS which is centered around the carousel portion of the album and the top most parent image-collage. You can easily remove the others if you don't need them.

**Required HTML:**
```html
<div class="image-collage">
ALBUM GOES HERE
</div>
```

**Required CSS:**
```html
.image-collage{ position: relative; max-width: 1400px; margin: 0 auto; }
.image-collage .photoPluginWrapper {
  padding: 0 !important;
  height: auto !important;
  width: 100% !important;
  min-height: 1px !important; }
.image-collage .photoGalleryThumbPageDiv{ position: relative !important; }
.image-collage .carousel{ opacity: 0; }
.image-collage .carousel[style*="height"]{ opacity: 1; }
.image-collage .grid-item, .image-collage .grid-sizer { width: 25%; float: left; }
.image-collage .grid-item{
  padding-bottom: 50%; border: 5px solid #fff;
  position: relative; height: 0; background-size: cover; background-position: 50% 50%; overflow: hidden;
}
.image-collage .grid-item:nth-child(1), .image-collage .grid-item:nth-child(3), 
.image-collage .grid-item:nth-child(7), .image-collage .grid-item:nth-child(8),
.image-collage .grid-item:nth-child(10), .image-collage .grid-item:nth-child(12),
.image-collage .grid-item:nth-child(15), .image-collage .grid-item:nth-child(16){ padding-bottom: 25%; }
.image-collage .grid-item img { opacity: 0; display: block; position: absolute; top: 0; right: 0; bottom: 0; left: 0; width: 100%; height: 100%; }
@media (max-width: 700px) {
  .image-collage .grid-item, .image-collage .grid-sizer { width: 50%; padding-bottom: 40% !important; }
}
```

**Required General Scripts:**
```html
<script type="text/javascript" language="javascript" src="https://static.clubessential.com/sites/A_Master/library/css/rhClub_css/Wiki/masonry.min.js">
```

**Required OnPluginLoadFinish:**
```html
if($j('.image-collage .grid-item')[0]){
	var elem = document.querySelector('.image-collage .carousel');
	var msnry = new Masonry( elem, { itemSelector: '.image-collage .grid-item', percentPosition: true });
}
```
  
**Required Image Plugin HTML Layout:**
```html
<h1 style="text-align: center;">Title Goes Here</h1>
<div class="image-grid">
<div class="grid">
<div class="grid-sizer"></div>
<div class="grid-gutter"></div>
##THUMBSTABLE##</div>
</div>
<div class="thumbs-arrows-wrap" data-uw-styling-context="true">##PREVIOUSIMAGE####CURRENTIMAGENUMBER## of ##TOTALIMAGESCOUNT####NEXTIMAGE##</div>
```

**Required Thumbnails HTML Template:**
```html
<div class="grid-item" style="background-image:url(##IMAGEPATH##);">##LIGHTBOXIMAGE##</div>
```

***

# [Example 4 ( Carousel Album Variable Amount) | Demo Link](https://www.ironoaksaz.com/default.aspx?p=dynamicmodule&pageid=243&ssid=100341&vnf=1)
![collage4](https://github.com/clube-fed/essential-templates-2020/assets/117372265/e7870513-c11f-4dad-bf94-b39b5e023202)

So what happens when you have a bunch of different images that don't really fit together but the client wants them laid out on the page? Using an album and letting Masonry do the work is the easiest way I've found. 

This is basically the same as the previous Album setup, but it does nothing to restrict the amount or size of images. The downside is the jagged bottom. You may also want to consider a cap when it breaks down to mobile level to save some screen space:
**CSS (Change 17 to whatever amount you want +1 IE: for 16 it is 17, for 20 its 21, etc.:**
```html
.image-collage .grid-item:nth-child(n+17){ display: none; }
```

**Required HTML:**
```html
<div class="image-collage">
ALBUM GOES HERE
</div>
```

**Required CSS:**
```html
.image-collage, .image-collage.album2 > div{ display: block; }
.image-collage .grid-item, .image-collage .grid-sizer { width: 25%; float: left; }
.image-collage .carousel .grid-item{ border: 5px solid #fff; background-size: cover; background-position: 50% 50%; overflow: hidden; }
@media (max-width: 700px) {
  .image-collage.album .grid-item, .image-collage.album .grid-sizer { width: 50%; }
}
```

**Required General Scripts:**
```html
<script type="text/javascript" language="javascript" src="https://static.clubessential.com/sites/A_Master/library/css/rhClub_css/Wiki/masonry.min.js">
```

**Required OnPluginLoadFinish:**
```html
if($j('.image-collage .grid-item')[0]){
	var elem = document.querySelector('.image-collage .carousel');
	var msnry = new Masonry( elem, { itemSelector: '.image-collage .grid-item', percentPosition: true });
}
```
  
**Required Image Plugin HTML Layout:**
```html
<h1 style="text-align: center;">Title Goes Here</h1>
<div class="image-grid">
<div class="grid">
<div class="grid-sizer"></div>
<div class="grid-gutter"></div>
##THUMBSTABLE##</div>
</div>
<div class="thumbs-arrows-wrap" data-uw-styling-context="true">##PREVIOUSIMAGE####CURRENTIMAGENUMBER## of ##TOTALIMAGESCOUNT####NEXTIMAGE##</div>
```

**Required Thumbnails HTML Template:**
```html
<div class="grid-item" style="background-image:url(##IMAGEPATH##);">##LIGHTBOXIMAGE##</div>
```