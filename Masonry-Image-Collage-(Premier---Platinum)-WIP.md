# Masonry Collage (Premier + Platinum)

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
  if($j('.grid-item')[0]){
    var elem = document.querySelector('.grid');
    var msnry = new Masonry( elem, {
      // options
      columnWidth: '.grid-sizer',
      itemSelector: '.grid-item'
    });
  }
});
</script>
```

# Example 1
![collage1](https://github.com/clube-fed/essential-templates-2020/assets/117372265/a887b213-e326-47db-91dc-216342dcc836)

This example has content blended in, but it needs to be of a certain size or it will break. I'd recommend having minimum padding on the content so as to give as much space as possible for autosizing to work. This example also has several grid items being hidden at different breakpoints to maintain a reasonable size since it does contain text.

**Required CSS:**
```html
.image-collage .mpContent img{ width: 100%; }
.image-collage .clickToEditDiv{ position: absolute; top: 0; left: 0; }
.grid-item, .grid-sizer{ width: 25%; position: relative; min-height: 20px; }
.grid-item .mpContent:after { content: ''; position: absolute; top: 0; left: 0; right: 0; bottom: 0; border: 1px solid #fff; }
.grid-item--width2{ width: 50%; }
.grid-item.content{
	img{ width: 100%; }
	.mpContent{
		position: absolute; top: 0; left: 0; right: 0; bottom: 0;
		max-width: 470px; margin: 0 auto; padding: 45px 15px;
		display: flex;
		flex-wrap: wrap;
		flex-direction: column;
		justify-content: center; 
	}
}
@media(max-width: 1099px){
	.grid-item, .grid-sizer{ width: 33.333333333333333%; }
	.grid-item--width2{ width: 66.666666666666666%; }
	.grid-item.hide-first{ display: none; }
}
@media(max-width: 800px){
	.grid-item, .grid-sizer{ width: 50%; }
	.grid-item--width2{ width: 100%; }
	.grid-item.hide-second{ display: none; }
	.grid-item.content{
		img{ display: none; }
		.mpContent{ position: relative; } 
	}
}
```

**Required HTML:**
```html
```
# Example 2
![collage2](https://github.com/clube-fed/essential-templates-2020/assets/117372265/2bc2eb95-155e-427f-813f-8417628549b2)


# Example 3 (Carousel Album Fixed Amount)

This is an example of a Carousel Album using a fixed amount of images (16 in this case) to achieve a offset look.

**Required HTML:**
```html
<div class="image-collage album">
ALBUM GOES HERE
</div>
```

**Required CSS:**
```html
```

**Required OnPluginLoadFinish:**
```html
if($j('.grid-item')[0]){
	var elem = document.querySelector('.carousel');
	var msnry = new Masonry( elem, { itemSelector: '.grid-item', percentPosition: true });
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

# Example 4 ( Carousel Album Variable Amount)