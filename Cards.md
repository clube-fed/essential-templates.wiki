## Overview:
Cards, aka Callouts, are leveraging bootstrap's card model.

**Reference links:** [Bootstrap 4.3 Cards](https://getbootstrap.com/docs/4.3/components/card/)

**Jump to:** 
|[Cards 1](https://github.com/clube-fed/essential-templates-2020/wiki/Cards#cards-1)|[Cards 2](https://github.com/clube-fed/essential-templates-2020/wiki/Cards#cards-2)|[Cards 3](https://github.com/clube-fed/essential-templates-2020/wiki/Cards#cards-3)|[Cards 4](https://github.com/clube-fed/essential-templates-2020/wiki/Cards#cards-4)|
| ------------- | ------------- | ------------- | ------------- |
|[![Cards 1](https://static.clubessential.com/sites/FED_2020_Essential_Sites/images/githubwiki/v2022/cards-1.jpg)](https://github.com/clube-fed/essential-templates-2020/wiki/Cards#cards-1)|[![Cards 2](https://static.clubessential.com/sites/FED_2020_Essential_Sites/images/githubwiki/v2022/cards-2.jpg)](https://github.com/clube-fed/essential-templates-2020/wiki/Cards#cards-2)|[![Cards 3](https://static.clubessential.com/sites/FED_2020_Essential_Sites/images/githubwiki/v2022/cards-3.jpg)](https://github.com/clube-fed/essential-templates-2020/wiki/Cards#cards-3)|[![Cards 4](https://static.clubessential.com/sites/FED_2020_Essential_Sites/images/githubwiki/v2022/cards-4.jpg)](https://github.com/clube-fed/essential-templates-2020/wiki/Cards#cards-4)|
***


### Linked Captions (All Cards)
```html
<a href="#">Callout Title Here</a>
```

### Cards 1:
![Cards v1](https://static.clubessential.com/sites/FED_2020_Essential_Sites/images/githubwiki/v2022/cards-1.jpg)  
*Version-specific HTML:*
```html
<div class="card-deck opt1">
<div class="card">
<div class="card-bg-img">[MINIPAGE PLUGIN HERE]</div>
<div class="card-img-overlay">[MINIPAGE PLUGIN HERE]</div>
</div>
<div class="card">
<div class="card-bg-img">[MINIPAGE PLUGIN HERE]</div>
<div class="card-img-overlay">[MINIPAGE PLUGIN HERE]</div>
</div>
<div class="card">
<div class="card-bg-img">[MINIPAGE PLUGIN HERE]</div>
<div class="card-img-overlay">[MINIPAGE PLUGIN HERE]</div>
</div>
</div>
<!-- end card-deck -->
```
*Version-specific JS:*
```javascript
$j( '.card-deck.opt1 .card' ).each( function(){    
    if (!$j.trim($j('.card-img-overlay .mpContent a',this).html()).length){ 
	   $j(this).addClass('card-no-link');
    };
    var callout_href = $j('.card-img-overlay .mpContent a',this).attr("href");
    var callout_target = $j('.card-img-overlay .mpContent a',this).attr("target");
    var outerCalloutAnchor = $j( "<a class='card-link-wrap'></a>" ).attr( "href", callout_href).attr( "target", callout_target);
    $j(this).wrapInner( outerCalloutAnchor );
    $j(this).append("<div class='card-admin'><div class='card-cte-img'></div><div class='card-cte-txt'></div></div>");    
    $j(this).find('.card-bg-img').css('background-image', "url("+ $j(this).find('.card-bg-img .mpContent img').attr("src") +")");    
    var calloutTitle = $j.trim($j('.card-img-overlay .mpContent',this).text());
    var ImageAltText = "" + calloutTitle;
    var altAttr = $j('.card-bg-img .mpContent img',this).attr('alt');
    if (typeof altAttr !== typeof undefined && altAttr !== false) {
      // Element has alt attribute
    }else {
        $j('.card-bg-img .mpContent img',this).attr('alt',ImageAltText);
    }
    if(!$j.trim($j('.card-bg-img .mpContent',this).html()).length) { 
	$j(this).addClass('emptyCard');
    };
    var imgCte = $j('.card-bg-img', this).children('.clickToEditDiv').detach();
    var txtCte = $j('.card-img-overlay', this).children('.clickToEditDiv').detach();
    $j(this).find('.card-admin .card-cte-img').append(imgCte);
    $j(this).find('.card-admin .card-cte-txt').append(txtCte);
    $j(this).find('.figure-bg-img .mpContent').contents().unwrap();
    $j(this).find('.card-img-overlay .mpContent a').contents().unwrap();
});
```
[Example](https://summitparkclub.com/default.aspx?p=dynamicmodule&pageid=108&ssid=100353&vnf=1)
***
### Cards 2:
![Cards v2](https://static.clubessential.com/sites/FED_2020_Essential_Sites/images/githubwiki/v2022/cards-2.jpg)  
*Version-specific HTML:*
```html
<div class="card-deck opt2">
<div class="card">
<div class="card-bg-img">[MINIPAGE PLUGIN HERE]</div>
<div class="card-img-overlay">[MINIPAGE PLUGIN HERE]</div>
</div>
<div class="card">
<div class="card-bg-img">[MINIPAGE PLUGIN HERE]</div>
<div class="card-img-overlay">[MINIPAGE PLUGIN HERE]</div>
</div>
<div class="card full-width">
<div class="card-bg-img">[MINIPAGE PLUGIN HERE]</div>
<div class="card-img-overlay">[MINIPAGE PLUGIN HERE]</div>
</div>
</div>
<!-- end card-deck -->
```
*Version-specific JS:*
```javascript
$j( '.card-deck.opt2 .card' ).each( function(){    
    if (!$j.trim($j('.card-img-overlay .mpContent a',this).html()).length){ 
	   $j(this).addClass('card-no-link');
    };
    var callout_href = $j('.card-img-overlay .mpContent a',this).attr("href");
    var callout_target = $j('.card-img-overlay .mpContent a',this).attr("target");
    var outerCalloutAnchor = $j( "<a class='card-link-wrap'></a>" ).attr( "href", callout_href).attr( "target", callout_target);
    $j(this).wrapInner( outerCalloutAnchor );
    $j(this).append("<div class='card-admin'><div class='card-cte-img'></div><div class='card-cte-txt'></div></div>");    
    $j(this).find('.card-bg-img').css('background-image', "url("+ $j(this).find('.card-bg-img .mpContent img').attr("src") +")");    
    var calloutTitle = $j.trim($j('.card-img-overlay .mpContent',this).text());
    var ImageAltText = "" + calloutTitle;
    var altAttr = $j('.card-bg-img .mpContent img',this).attr('alt');
    if (typeof altAttr !== typeof undefined && altAttr !== false) {
      // Element has alt attribute
    }else {
        $j('.card-bg-img .mpContent img',this).attr('alt',ImageAltText);
    }
    if(!$j.trim($j('.card-bg-img .mpContent',this).html()).length) { 
	$j(this).addClass('emptyCard');
    };
    var imgCte = $j('.card-bg-img', this).children('.clickToEditDiv').detach();
    var txtCte = $j('.card-img-overlay', this).children('.clickToEditDiv').detach();
    $j(this).find('.card-admin .card-cte-img').append(imgCte);
    $j(this).find('.card-admin .card-cte-txt').append(txtCte);
    $j(this).find('.figure-bg-img .mpContent').contents().unwrap();
    $j(this).find('.card-img-overlay .mpContent a').contents().unwrap();
    $j(this).find('.card-img-overlay .mpContent').append("<span class='nc-icon-outline arrows-1_circle-right-37'></span>");
});
```
[Example](https://summitparkclub.com/default.aspx?p=dynamicmodule&pageid=109&ssid=100354&vnf=1)
***
### Cards 3:
![Cards v3](https://static.clubessential.com/sites/FED_2020_Essential_Sites/images/githubwiki/v2022/cards-3.jpg)  
*Version-specific HTML:*
```html
<div class="card-deck opt3">
<div class="card">
<div class="card-bg-img">[MINIPAGE PLUGIN HERE]</div>
<div class="card-text">[MINIPAGE PLUGIN HERE]</div>
</div>
<div class="card">
<div class="card-bg-img">[MINIPAGE PLUGIN HERE]</div>
<div class="card-text">[MINIPAGE PLUGIN HERE]</div>
</div>
<div class="card">
<div class="card-bg-img">[MINIPAGE PLUGIN HERE]</div>
<div class="card-text">[MINIPAGE PLUGIN HERE]</div>
</div>
<div class="card">
<div class="card-bg-img">[MINIPAGE PLUGIN HERE]</div>
<div class="card-text">[MINIPAGE PLUGIN HERE]</div>
</div>
</div>
<!-- end card-deck -->
```
*Version-specific JS:*
```javascript
$j( '.card-deck.opt3 .card' ).each( function(){    
    if (!$j.trim($j('.card-text .mpContent a',this).html()).length){ 
	   $j(this).addClass('card-no-link');
    };
    var callout_href = $j('.card-text .mpContent a',this).attr("href");
    var callout_target = $j('.card-text .mpContent a',this).attr("target");
    var outerCalloutAnchor = $j( "<a class='card-link-wrap'></a>" ).attr( "href", callout_href).attr( "target", callout_target);
    $j(this).wrapInner( outerCalloutAnchor );
    $j(this).append("<div class='card-admin'><div class='card-cte-img'></div><div class='card-cte-txt'></div></div>");    
    $j(this).find('.card-bg-img').css('background-image', "url("+ $j(this).find('.card-bg-img .mpContent img').attr("src") +")");    
    var calloutTitle = $j.trim($j('.card-text .mpContent',this).text());
    var ImageAltText = "" + calloutTitle;
    var altAttr = $j('.card-bg-img .mpContent img',this).attr('alt');
    if (typeof altAttr !== typeof undefined && altAttr !== false) {
      // Element has alt attribute
    }else {
        $j('.card-bg-img .mpContent img',this).attr('alt',ImageAltText);
    }
    if(!$j.trim($j('.card-bg-img .mpContent',this).html()).length) { 
	$j(this).addClass('emptyCard');
    };
    var imgCte = $j('.card-bg-img', this).children('.clickToEditDiv').detach();
    var txtCte = $j('.card-text', this).children('.clickToEditDiv').detach();
    $j(this).find('.card-admin .card-cte-img').append(imgCte);
    $j(this).find('.card-admin .card-cte-txt').append(txtCte);
    $j(this).find('.figure-bg-img .mpContent').contents().unwrap();
    $j(this).find('.card-text .mpContent a').contents().unwrap();
});
```
[Example](https://summitparkclub.com/default.aspx?p=dynamicmodule&pageid=110&ssid=100355&vnf=1)
***
### Cards 4:
![Cards v4](https://static.clubessential.com/sites/FED_2020_Essential_Sites/images/githubwiki/v2022/cards-4.jpg)  
*Version-specific HTML:*
```html
<div class="card-panels opt4">
<div class="card">
<div class="row">
<div class="card-bg-img">[MINIPAGE PLUGIN HERE]</div>
<div class="card-text">[MINIPAGE PLUGIN HERE]</div>
</div>
</div>
<div class="card">
<div class="row">
<div class="card-bg-img">[MINIPAGE PLUGIN HERE]</div>
<div class="card-text">[MINIPAGE PLUGIN HERE]</div>
</div>
</div>
<div class="card">
<div class="row">
<div class="card-bg-img">[MINIPAGE PLUGIN HERE]</div>
<div class="card-text">[MINIPAGE PLUGIN HERE]</div>
</div>
</div>
</div>
<!-- end card-panels -->
```
*Version-specific JS:*
```javascript
$j( '.card-panels.opt4 .card' ).each( function(){
    $j('.card-text .mpContent > a, .card-text .mpContent p a:last-child', this).append("<span class='nc-icon-outline arrows-1_circle-right-37'></span>");
    if (!$j.trim($j('.mpContent',this).html()).length) {
        $j(this).addClass('has-empty-column');
    }
    $j(this).find('.card-bg-img .mpContent').css('background-image', "url("+ $j(this).find('.card-bg-img .mpContent img').attr("src") +")");
    $j(this).find('.card-bg-img .mpContent img').wrap("<span style='opacity:0;'></span>");
    var calloutTitle = $j.trim($j('.card-text .mpContent > *:first-child',this).text());
    var ImageAltText = "" + calloutTitle;
    var altAttr = $j('.card-bg-img .mpContent img',this).attr('alt');
    if (typeof altAttr !== typeof undefined && altAttr !== false) {
      // Element has alt attribute
    }else {
        $j('.card-bg-img .mpContent img',this).attr('alt',ImageAltText);
    }
});
```
[Example](https://summitparkclub.com/default.aspx?p=dynamicmodule&pageid=111&ssid=100356&vnf=1)
***