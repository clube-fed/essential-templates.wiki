## Overview:


**Jump to:** 
|[Basic Scrolling Album](https://github.com/clube-fed/essential-templates-2020/wiki/Albums#basic-scrolling-album)|[Basic Thumbnails Gallery](https://github.com/clube-fed/essential-templates-2020/wiki/Albums#basic-thumbnails-gallery)|[Album 1](https://github.com/clube-fed/essential-templates-2020/wiki/Albums#album-1)|[Album 3](https://github.com/clube-fed/essential-templates-2020/wiki/Albums#album-3)|
| ------------- | ------------- | ------------- | ------------- |
|[![Basic Scrolling Album](https://static.clubessential.com/sites/FED_2020_Essential_Sites/images/githubwiki/albums-basic-scrolling.jpg)](https://github.com/clube-fed/essential-templates-2020/wiki/Albums#basic-scrolling-album)|[![Basic Thumbnails Gallery](https://static.clubessential.com/sites/FED_2020_Essential_Sites/images/githubwiki/albums-basic-thumbs.jpg)](https://github.com/clube-fed/essential-templates-2020/wiki/Albums#basic-thumbnails-gallery)|[![Album 1](https://static.clubessential.com/sites/FED_2020_Essential_Sites/images/githubwiki/v2022/album-1.jpg)](https://github.com/clube-fed/essential-templates-2020/wiki/Albums#album-1)|[![Album 3](https://static.clubessential.com/sites/FED_2020_Essential_Sites/images/githubwiki/v2022/album-3.jpg)](https://github.com/clube-fed/essential-templates-2020/wiki/Albums#album-3)

Additional: [Video & Image Album](https://github.com/clube-fed/essential-templates-2020/wiki/Albums#video--image---additional)

Archived: [Album 2](https://github.com/clube-fed/essential-templates-2020/wiki/Albums#album-2---archived) , [Album 4](https://github.com/clube-fed/essential-templates-2020/wiki/Albums#album-4---archived) , [Album 5](https://github.com/clube-fed/essential-templates-2020/wiki/Albums#album-5---archived)
***

### Basic Scrolling Album:
![Basic Scrolling Album](https://static.clubessential.com/sites/FED_2020_Essential_Sites/images/githubwiki/albums-basic-scrolling.jpg)

*Version-specific HTML:*
```html
<div class="scroll-album">
[PHOTO ALBUM PLUGIN HERE]
</div>
```
**Photo Album Settings:**

![Basic Scrolling Album Settings](https://static.clubessential.com/sites/FED_2020_Essential_Sites/images/githubwiki/albums-scrolling-settings.jpg)

**Fields to copy/paste:**

*Next Image/Page Text:* 
```html
<em class="nc-icon-glyph arrows-1_minimal-right"><span class="sr-only">Next</span></em>
```

*Previous Image/Page Text:* 
```html
<em class="nc-icon-glyph arrows-1_minimal-left"><span class="sr-only">Previous</span></em>
```

*Events:* (all fields empty)

*Image* - Plugin HTML Layout:
```html
<div class="album-image" style="background-image:url(##IMAGEPATH##);">
<span style="opacity: 0;">##IMAGE##</span>
##PREVIOUSIMAGE####NEXTIMAGE##
</div>
```

[Example](https://www.summitparkclub.com/default.aspx?p=DynamicModule&pageid=9&ssid=100048)
***

### Basic Thumbnails Gallery:
![Basic Thumbnails Gallery](https://static.clubessential.com/sites/FED_2020_Essential_Sites/images/githubwiki/albums-basic-thumbs.jpg)

*Version-specific HTML:*
```html
<div class="thumbs-album">
[PHOTO ALBUM PLUGIN HERE]
</div>
```
**Photo Album Settings:**

![Basic Thumbnails Gallery Settings](https://static.clubessential.com/sites/FED_2020_Essential_Sites/images/githubwiki/albums-thumbs-settings.jpg)

**Fields to copy/paste:**

*Next Image/Page Text:* 
```html
<em class="nc-icon-glyph arrows-1_minimal-right"><span class="sr-only">Next</span></em>
```

*Previous Image/Page Text:* 
```html
<em class="nc-icon-glyph arrows-1_minimal-left"><span class="sr-only">Previous</span></em>
```

*Events* - OnPluginLoadFinish:
```html
$j('.thumbs-arrows-wrap').each(function () {
var totalPagesText = $j(this).find('span[id^="totalImagesCount"]').text();
$j(this).addClass("totalpages" + totalPagesText);
});
$j('.thumbs-album .carousel > div > img').each(function () {
	var altAttr = $j(this).attr('alt');
	if (typeof altAttr !== typeof undefined && altAttr !== false) {
		// Element has alt attribute
	} else {
		$j(this).attr('alt', '');
	}
});
```

*Events* - OnAfterCategoryChange:
```html
$j('#thumbs-arrows-wrap').removeClass();
$j('#thumbs-arrows-wrap').each(function () {
setTimeout(function () {
        var totalPagesText = $j('#thumbs-arrows-wrap').find('span[id^="totalImagesCount"]').text();
$j('#thumbs-arrows-wrap').addClass("thumbs-arrows-wrap totalpages" + totalPagesText);
    }, 10);
});
```

*Image* - Plugin HTML Layout:
```html
##THUMBSTABLE##<div id="thumbs-arrows-wrap" class="thumbs-arrows-wrap">
##PREVIOUSIMAGE####CURRENTIMAGENUMBER## of ##TOTALIMAGESCOUNT####NEXTIMAGE##
</div>
```

*Thumbnails* - HTML Template:
```html
##STARTTHUMBLINK####LIGHTBOXIMAGE####ENDTHUMBLINK##
```

[Example](https://www.summitparkclub.com/default.aspx?p=DynamicModule&pageid=9&ssid=100048)

*Autosize Thumbnails HTML:*
```html
##STARTTHUMBLINK##
<div class="thumbs-album-thumb" style="background-image:url(##IMAGEPATH##);">##LIGHTBOXIMAGE##</div>
##ENDTHUMBLINK##
```
*Autosize Thumbnails CSS (Can add to Object Plugin):*
```css
.thumbs-album-thumb {
  padding-bottom: 56.25%; /* Adjust to your needed size */
  position: relative; height: 0; background-size: cover; background-position: 50% 50%; overflow: hidden;
}
.thumbs-album-thumb img { opacity: 0; display: block; position: absolute; top: 0; right: 0; bottom: 0; left: 0; width: 100%; height: 100%; }
```
***

### Album 1:
![Album 1](https://static.clubessential.com/sites/FED_2020_Essential_Sites/images/githubwiki/v2022/album-1.jpg)

*Version-specific HTML:*
```html
<div class="banner opt1">
[PHOTO ALBUM PLUGIN HERE]
<div class="scroll-down">
Discover Our Club
<span class="nc-icon-outline arrows-1_minimal-down"></span>
</div>
</div>
<!-- end banner -->
```
**Photo Album Settings:**

![Album 1 Gallery Settings](https://static.clubessential.com/sites/FED_2020_Essential_Sites/images/githubwiki/album1-settings.jpg)

**Fields to copy/paste:**

*Next Image/Page Text:* 
```html
<i class="nc-icon-glyph arrows-1_minimal-right"></i><span class="aria-hidden:true;">Next Image</span>
```

*Previous Image/Page Text:* 
```html
<i class="nc-icon-glyph arrows-1_minimal-left"></i><span class="aria-hidden:true;">Previous Image</span>
```

*Events > OnPluginLoadFinish:* 
```html
aFirstLoad(gallerySettings);
$j().responsifyPhotoAlbum();
```

*Events > OnBeforeTransitionStarts:* 
```html
aBeforeTransition(gallerySettings);
```

*Image* - Plugin HTML Layout:
```html
<div class="banner-image" style="background-image: url(##IMAGEPATH##);">
<span style="opacity: 0;">##IMAGE##</span>
<div class="banner-arrows">##PREVIOUSIMAGE####NEXTIMAGE##</div>
</div>
```

[Example](https://www.summitparkclub.com/v2022/public-home-option1)
***

### Album 2 - Archived:
![Album 2](https://static.clubessential.com/sites/FED_2020_Essential_Sites/images/githubwiki/album-2.jpg)

*Version-specific HTML:*
```html
<div class="banner opt2">
[PHOTO ALBUM PLUGIN HERE]
</div>
```
**Photo Album Settings:**

![Album 2 Gallery Settings](https://static.clubessential.com/sites/FED_2020_Essential_Sites/images/githubwiki/album2-settings.jpg)

**Fields to copy/paste:**

*Next Image/Page Text:* 
```html
<i class="nc-icon-glyph arrows-1_minimal-right"></i><span class="aria-hidden:true;">Next Image</span>
```

*Previous Image/Page Text:* 
```html
<i class="nc-icon-glyph arrows-1_minimal-left"></i><span class="aria-hidden:true;">Previous Image</span>
```

*Events > OnPluginLoadFinish:* 
```html
aFirstLoad(gallerySettings);
$j(".photoGalleryWrapDiv").each(function(i) {
    $j('.counter').append('<li id="'+ $j(this).attr('id')  +'_listItem"></li>');
    $j('.counter #' + gallerySettings.CurrentDivID + '_listItem').addClass('active');
	var $jthis = $j(this);
    if($jthis[0] === $j('.photoGalleryWrapDiv').last()[0]) {
        $j(".counter").each(function(e) {
			$j(this).children().sort(function(a, b){return ($j(b).attr('id')) < ($j(a).attr('id')) ? 1 : -1;}).appendTo(this);
		});
    }
});
$j('.counter li').click(function(){
 if($j(this).attr('id') != gallerySettings.CurrentDivID + '_listItem'){
 var ActiveID = gallerySettings.CurrentDivID;
 var NextID = $j(this).next('li').attr('id');//.replace('_listItem', '');
//$j('#' + ActiveID).fadeOut(500);
 if($j(this).next('li').length = 0 ){
  NextID = $j(this).parent().children('li').first().attr('id').replace('_listItem', '');
 }
 $j(".photoGalleryWrapDiv").each(function(i) {
 	$j('.counter > li').removeClass();
 });
 gallerySettings.CurrentDivID = $j(this).attr('id').replace('_listItem', '');
 gallerySettings.NewDivID = NextID;
 gallerySettings.CurrentIndex = $j(this).index();
 gallerySettings.StopRotation();
 DoTransition(gallerySettings.TransType, $j(this).attr('id').replace('_listItem', ''), ActiveID,  

gallerySettings.TransitionDuration);
 gallerySettings.TransitionComplete(NextID);
}
});
setTimeout($j().responsifyPhotoAlbum, 750);
```

*Events > OnBeforeTransitionStarts:* 
```html
aBeforeTransition(gallerySettings);
$j('.counter > li').removeClass();
```

*Events > OnAfterImageChange:* 
```html
$j('.counter #'+gallerySettings.CurrentDivID + '_listItem').addClass('active');
$j().responsifyPhotoAlbum();
```

*Image* - Plugin HTML Layout:
```html
<div class="banner-image" style="background-image: url(##IMAGEPATH##);">
<span style="opacity: 0;">##IMAGE##</span>
<div class="banner-arrows">##PREVIOUSIMAGE##
<div class="countWrap">
<ul class="counter"></ul>
    </div>
    ##NEXTIMAGE##</div>
    </div>
```

[Example](https://www.summitparkclub.com/public-home-option2)
***

### Album 3:
![Album 3](https://static.clubessential.com/sites/FED_2020_Essential_Sites/images/githubwiki/v2022/album-3.jpg)

*Version-specific HTML:*
```html
<div class="banner opt3">
[PHOTO ALBUM PLUGIN HERE]
<div class="scroll-down">Discover The Club
<span class="nc-icon-outline arrows-1_minimal-down"></span>
</div>
</div>
```
**Photo Album Settings:**

![Album 3 Gallery Settings](https://static.clubessential.com/sites/FED_2020_Essential_Sites/images/githubwiki/album3-settings.jpg)

**Fields to copy/paste:**

*Next Image/Page Text:* 
```html
<i class="nc-icon-glyph arrows-1_minimal-right"></i><span class="aria-hidden:true;">Next Image</span>
```

*Previous Image/Page Text:* 
```html
<i class="nc-icon-glyph arrows-1_minimal-left"></i><span class="aria-hidden:true;">Previous Image</span>
```

*Events > OnPluginLoadFinish:* 
```html
aFirstLoad(gallerySettings);
$j().responsifyPhotoAlbum();
```

*Events > OnBeforeTransitionStarts:* 
```html
aBeforeTransition(gallerySettings);
```

*Image* - Plugin HTML Layout:
```html
<div class="banner-image" style="background-image: url(##IMAGEPATH##);">
<span style="opacity: 0;">##IMAGE##</span>
<div class="banner-arrows">##PREVIOUSIMAGE####NEXTIMAGE##</div>
</div>
```

[Example](https://www.summitparkclub.com/v2022/public-home-option3)
***

### Album 4 - Archived:
![Album 4](https://static.clubessential.com/sites/FED_2020_Essential_Sites/images/githubwiki/album-4.jpg)

*Version-specific HTML:*
```html
<div class="banner opt4">
[PHOTO ALBUM PLUGIN HERE]
<div class="scroll-down">
<span class="nc-icon-outline arrows-1_minimal-down"></span>
</div>
</div>
```
**Photo Album Settings:**

![Album 4 Gallery Settings](https://static.clubessential.com/sites/FED_2020_Essential_Sites/images/githubwiki/album4-settings.jpg)

**Fields to copy/paste:**

*Next Image/Page Text:* 
```html
<i class="nc-icon-glyph arrows-1_minimal-right"></i><span class="aria-hidden:true;">Next Image</span>
```

*Previous Image/Page Text:* 
```html
<i class="nc-icon-glyph arrows-1_minimal-left"></i><span class="aria-hidden:true;">Previous Image</span>
```

*Events > OnPluginLoadFinish:* 
```html
aFirstLoad(gallerySettings);
setTimeout($j().responsifyPhotoAlbum,500);
```

*Events > OnBeforeTransitionStarts:* 
```html
aBeforeTransition(gallerySettings);
```

*Image* - Plugin HTML Layout:
```html
<div class="banner-image" style="background-image: url(##IMAGEPATH##);">
<span style="opacity: 0;">##IMAGE##</span>
</div>
<div class="banner-text">Arrive. Exhale. Unwind.</div>
```

[Example](https://www.summitparkclub.com/public-home-option4)
***

### Album 5 - Archived:
![Album 5](https://static.clubessential.com/sites/FED_2020_Essential_Sites/images/githubwiki/album-5.jpg)

*Version-specific HTML:*
```html
<div class="banner opt5">
[PHOTO ALBUM PLUGIN HERE]
<div class="scroll-down">Discover Summit Park
<span class="nc-icon-outline arrows-1_minimal-down"></span>
</div>
</div>
```
**Photo Album Settings:**

![Album 5 Gallery Settings](https://static.clubessential.com/sites/FED_2020_Essential_Sites/images/githubwiki/album5-settings.jpg)

**Fields to copy/paste:**

*Next Image/Page Text:* 
```html
<i class="nc-icon-glyph arrows-1_minimal-right"></i><span class="aria-hidden:true;">Next Image</span>
```

*Previous Image/Page Text:* 
```html
<i class="nc-icon-glyph arrows-1_minimal-left"></i><span class="aria-hidden:true;">Previous Image</span>
```

*Events > OnPluginLoadFinish:* 
```html
aFirstLoad(gallerySettings);
setTimeout($j().responsifyPhotoAlbum,500);
```

*Events > OnBeforeTransitionStarts:* 
```html
aBeforeTransition(gallerySettings);
```

*Image* - Plugin HTML Layout:
```html
<div class="banner-image" style="background-image: url(##IMAGEPATH##);">
<span style="opacity: 0;">##IMAGE##</span>
</div>
```

[Example](https://www.summitparkclub.com/public-home-option5)
***

### Video & Image - Additional:
![Video & Image](https://static.clubessential.com/sites/FED_2020_Essential_Sites/images/githubwiki/video-image.jpg)
Based on Album 3, has base styles from it. Needs to be set on User Scrolling in order for the Play / Pause and Mute Functionality to work properly.

*Version-specific HTML:*
```html
<div class="video-image-banner">
[PHOTO ALBUM PLUGIN HERE]
</div>
```
**Photo Album Settings:**

![Album 5 Gallery Settings](https://static.clubessential.com/sites/FED_2020_Essential_Sites/images/githubwiki/album5-settings.jpg)

**Fields to copy/paste:**

*Next Image/Page Text:* 
```html
<i class="nc-icon-glyph arrows-1_tail-right"></i><span class="aria-hidden:true;">Next Image</span>
```

*Previous Image/Page Text:* 
```html
<i class="nc-icon-glyph arrows-1_tail-left"></i><span class="aria-hidden:true;">Previous Image</span>
```

*Events > OnPluginLoadFinish:* 
```html
aFirstLoad(gallerySettings);
$j(".photoGalleryWrapDiv").each(function(i) {
if($j(this).find('[video-url^="https://static.clubessential"]')){
$j(this).prepend('<video id="pbHmVid" src="'+$j(this).find('[video-url^="https://static.clubessential"]').attr('video-url')+'" playsinline autoplay webkit-playsinline  loop muted></video>');
}
    $j('.counter').append('<li id="'+ $j(this).attr('id')  +'_listItem"></li>');
    $j('.counter #' + gallerySettings.CurrentDivID + '_listItem').addClass('active');
	var $jthis = $j(this);
    if($jthis[0] === $j('.photoGalleryWrapDiv').last()[0]) {
        $j(".counter").each(function(e) {
			$j(this).children().sort(function(a, b){return ($j(b).attr('id')) < ($j(a).attr('id')) ? 1 : -1;}).appendTo(this);
		});
    }
});
$j('.counter li').click(function(){
 if($j(this).attr('id') != gallerySettings.CurrentDivID + '_listItem'){
 var ActiveID = gallerySettings.CurrentDivID;
 var NextID = $j(this).next('li').attr('id');//.replace('_listItem', '');
//$j('#' + ActiveID).fadeOut(500);
 if($j(this).next('li').length = 0 ){
  NextID = $j(this).parent().children('li').first().attr('id').replace('_listItem', '');
 }
 $j(".photoGalleryWrapDiv").each(function(i) {
 	$j('.counter > li').removeClass();
 });
 gallerySettings.CurrentDivID = $j(this).attr('id').replace('_listItem', '');
 gallerySettings.NewDivID = NextID;
 gallerySettings.CurrentIndex = $j(this).index();
 gallerySettings.StopRotation();
 DoTransition(gallerySettings.TransType, $j(this).attr('id').replace('_listItem', ''), ActiveID,  

gallerySettings.TransitionDuration);
 gallerySettings.TransitionComplete(NextID);
}
});
setTimeout($j().responsifyPhotoAlbum, 750);
```
*Events > OnBeforeImageChange:* 
```html
$j('#pbHmVid')[0].pause();
```

*Events > OnBeforeTransitionStarts:* 
```html
aBeforeTransition(gallerySettings);
$j('.counter > li').removeClass();
```

*Events > OnAfterImageChange:* 
```html
$j('.counter #'+gallerySettings.CurrentDivID + '_listItem').addClass('active');
$j().responsifyPhotoAlbum();
if($j('#'+gallerySettings.CurrentDivID).find('#pbHmVid')){
$j('#'+gallerySettings.CurrentDivID).find('#pbHmVid')[0].play();
}
```

*Image* - Plugin HTML Layout:
```html
<div class="banner-image" style="background-image: url(##IMAGEPATH##);">
<span style="opacity: 0;"><img src="##IMAGEPATH##" video-url="##IMAGEURL##"></span>
</div>
<div class="banner-bar">
<div class="mute"><span class="nc-icon-outline media-1_volume-ban"></span></div>
<div class="countWrap"><ul class="counter"></ul></div>
<div class="banner-arrows">##PREVIOUSIMAGE## ##NEXTIMAGE##</div>
</div>
```

*Object Plugin Script Additions:* 
```html
$j('body').on('click', '.banner-bar .mute', function(){
   if($j(this).parent().siblings('#pbHmVid')[0]){
     var video = $j(this).parent().siblings('#pbHmVid');
     if($j(this).find('.media-1_volume-ban')[0]){
        video.prop('muted', false);
        video.prop("volume", 0.5);
        $j(this).find('.media-1_volume-ban').removeClass('media-1_volume-ban').addClass('media-1_volume-98');
     }else{
		video.prop('muted', true);
        video.prop("volume", 0);
      	$j(this).find('.media-1_volume-98').removeClass('media-1_volume-98').addClass('media-1_volume-ban');
     }
  }
});
```

*SCSS / CSS:*
```html
// VARIABLES
$pub-home-banner-width-value: 1600; // omit unit from value
$pub-home-banner-height-value: 850; // omit unit from value
.video-image-banner{
    background-color: $color-darkest;
    position: relative;
    z-index: 1;
    font-size: 0;
	overflow: hidden;
    .emptyBannerAlbum & {        
        @media (min-width:$desktop-nav-min-brkpt) {
            padding-top: $navbar-height;
        }
    }
    > table {
        position: absolute;
        right: 1.5rem;
        bottom: 1.5rem;
        z-index: 98;
        width: auto;
        display: flex;
        justify-content: flex-end;
        a {
            background: $white;
            box-shadow: 0 0 5px 2px rgba(0, 0, 0, .1);
            border-radius: 5px;
            display: flex;
            padding: 5px;
            justify-content: center;
            align-items: center;
            font-size: 0;
            font-family: Arial, sans-serif;
            width: auto;
            &:before {
                // content: "Banner";
            }
        }        
        .sitewrap.emptyBannerAlbum & {
            position: relative;
            top: auto;
            right: auto;
        }
    }
    [id^=photoPlugin] {
        width: 100%!important;
        height: auto!important;
        padding-bottom: calc((#{$pub-home-banner-height-value}/#{$pub-home-banner-width-value})*100%);
        min-height: 125px;
		overflow: hidden;
		z-index: 1;
    }
    .banner-image {
        background-size: cover;
        background-position: 50% 50%;
        position: relative;
        font-size: 0;
        &:after {
            content: '';
            position: absolute;
            left: 0;
            bottom: 0;
            width: 100%;
            height: 28rem;
			background-image: linear-gradient(to bottom, rgba(0, 0, 0, 0), rgba(0, 0, 0, 0.7) 88%);
        }
    }
	&.no-shadow{
		.banner-image:after { display: none; }
	}
	.public-home-banner-footer{
		position: absolute;
		bottom: 40px;
		left: 100px;
		max-width: calc(100% - 420px);
		font-size: 1.6rem;
		font-weight: 400;
		line-height: 1.75;
		color: #fff;
		z-index: 2;
		span{ margin-right: 45px; }
		@media(max-width: 1500px){
			left: 50px;
			max-width: calc(100% - 370px);
			span{ margin-right: 25px; }
		}
		@media(max-width: 991px){
			left: 0; right: 0;
			max-width: 100%;
			text-align: center;
			span{ margin: 0; width: 100%; display: block; }
		}
		a{
			color: #fff;
			&:hover, &:active, &:focus{
				color: #eee;
			}
		}
	}
	.banner-bar{
		position: absolute; z-index: 3;
		bottom: 40px; right: 100px;
		display: flex;
		flex-wrap: wrap;
		justify-content: space-between;
		align-content: center;
		align-items: center;
		margin-top: 2rem;
		@media(max-width: 1500px){
			right: 50px;
		}
		@media(max-width: 991px){
			bottom: 15px;
			left: 0;
			right: 0;
			margin: 0 auto;
			justify-content: center;
		}
                .mute{
                  display: none;
                  width: 30px;
                  margin-right: 20px;
                  font-size: 3rem;
                  color: #fff;
                  cursor: pointer;
                }
		a[class*="nextImg"], a[class*="prevImg"] {
                  text-align: center;
                  color: $white;
                  font-size: 0;
                  border-radius: 50%;
                  padding: 0 1.2rem;
                  text-decoration: none;
                  transition: background 0.3s ease-in-out;
			&:first-child{ 
				padding-left: 0; 
			}
			&:last-child{
				padding-right: 0; 
			}
			.nc-icon-glyph{
                display: block;
				font-size: 3rem;
				height: 30px;
				width: 30px;
                transition: all .3s ease-out;
				@media(max-width: 991px){
					height: 20px;
					width: 20px;
					font-size: 2rem;
				}
            }
            &:hover {
				.nc-icon-glyph{ opacity: 0.7; }
            }
        }
        a[class*="nextImg"] {
            right: 0;
        }
        a[class*="prevImg"] {
            left: 0;
        }
	}
	.banner-arrows{
		display: flex;
		flex-wrap: wrap;
		align-items: center;
		align-content: center;
		justify-content: flex-end;
		width: 110px;
	}
	.countWrap {
        width: auto !important;
        z-index: 999;
        font-size: 0;
        .counter {
            margin: 0;
            padding: 0;
            > li {
                display: inline-block !important;
                background: #fff;
                height: 5px;
                width: 22px;
                cursor: pointer;
				opacity: 0.3;
                &.active {
                    opacity: 1;
                }
            }
        }
    }
    #pbHmVid{ position: absolute; z-index: 2; top: 0; left: 0; right: 0; bottom: 0; width: 100%; }
    #pbHmVid ~ .banner-bar .mute{ display: block; }
}
/* Homepage Specific to force 100% view height */
.public.home{
	.banner.opt3 {
		height: 100vh;
		min-height: 300px;
		.banner-image{
			height: 100vh;
			min-height: 300px;
			img {
				max-height: 100vh;
				#adminDashboard:not([style*="none"]) ~ div[id^="masterPageUC_MSTR"] & {
					max-height: calc(100vh - 46px);
				}
			}
		}
	}
}
```