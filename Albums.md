## Overview:


**Jump to:** [Basic Scrolling Album](https://github.com/clube-fed/essential-templates-2020/wiki/Albums#basic-scrolling-album) , [Basic Thumbnails Gallery](https://github.com/clube-fed/essential-templates-2020/wiki/Albums#basic-thumbnails-gallery)
***

### Basic Scrolling Album:
![Basic Scrolling Album](https://clubessential.s3.us-east-1.amazonaws.com/sites/FED_2020_Essential_Sites/images/githubwiki/albums-basic-scrolling.jpg)

*Version-specific HTML:*
```html
<div class="scroll-album">
[PHOTO ALBUM PLUGIN HERE]
</div>
```
**Photo Album Settings:**

![Basic Scrolling Album Settings](https://clubessential.s3.us-east-1.amazonaws.com/sites/FED_2020_Essential_Sites/images/githubwiki/albums-scrolling-settings.jpg)

**Fields to copy/paste:**

*Next Image/Page Text:* `<em class="nc-icon-glyph arrows-1_minimal-right"><span class="sr-only">Next</span></em>`

*Previous Image/Page Text:* `<em class="nc-icon-glyph arrows-1_minimal-left"><span class="sr-only">Previous</span></em>`

*Events:* (all fields empty)

*Image* - Plugin HTML Layout:
```html
<div class="album-image" style="background-image:url(##IMAGEPATH##);"><span style="opacity: 0;">##IMAGE##</span>##PREVIOUSIMAGE####NEXTIMAGE##</div>
```

[Example](https://www.ceclients.com/sites/FED_2020_Essential_Sites/default.aspx?p=DynamicModule&pageid=9&ssid=100048)
***

### Basic Thumbnails Gallery:
![Basic Thumbnails Gallery](https://clubessential.s3.us-east-1.amazonaws.com/sites/FED_2020_Essential_Sites/images/githubwiki/albums-basic-thumbs.jpg)

*Version-specific HTML:*
```html
<div class="thumbs-album">
[PHOTO ALBUM PLUGIN HERE]
</div>
```
**Photo Album Settings:**

![Basic Thumbnails Gallery Settings](https://clubessential.s3.us-east-1.amazonaws.com/sites/FED_2020_Essential_Sites/images/githubwiki/albums-thumbs-settings.jpg)

**Fields to copy/paste:**

*Next Image/Page Text:* `<em class="nc-icon-glyph arrows-1_minimal-right"><span class="sr-only">Next</span></em>`

*Previous Image/Page Text:* `<em class="nc-icon-glyph arrows-1_minimal-left"><span class="sr-only">Previous</span></em>`

*Events:* (all fields empty)

*Image* - Plugin HTML Layout:
```html
##THUMBSTABLE##<div class="thumbs-arrows-wrap">##PREVIOUSIMAGE####CURRENTIMAGENUMBER## of ##TOTALIMAGESCOUNT####NEXTIMAGE##</div>
```

*Thumbnails* - HTML Template:
```html
##STARTTHUMBLINK####LIGHTBOXIMAGE####ENDTHUMBLINK##
```

[Example](https://www.ceclients.com/sites/FED_2020_Essential_Sites/default.aspx?p=DynamicModule&pageid=9&ssid=100048)
***