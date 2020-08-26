## Overview:
Below are examples of static image minipage collages.

**Note:** These are not typically options for Essential sites, and only used on Premier and Platinum sites.

**Jump to:** [Collage 1](https://github.com/clube-fed/essential-templates-2020/wiki/Collages#collage-1) , [Collage 2](https://github.com/clube-fed/essential-templates-2020/wiki/Collages#collage-2) , [Collage 3](https://github.com/clube-fed/essential-templates-2020/wiki/Collages#collage-3) , [Collage 4](https://github.com/clube-fed/essential-templates-2020/wiki/Collages#collage-4)
***

### Collage 1:
![Collage v1](https://clubessential.s3.us-east-1.amazonaws.com/sites/FED_2020_Essential_Sites/images/githubwiki/collage-1.png)
*Version-specific HTML:*
```html
<div class="collage opt1">
<div>
<div>
<div class="one">[MINIPAGE PLUGIN HERE]</div>
<div class="two">[MINIPAGE PLUGIN HERE]</div>
<div class="three">[MINIPAGE PLUGIN HERE]</div>
</div>
<div>
<div class="four">[MINIPAGE PLUGIN HERE]</div>
<div class="five">[MINIPAGE PLUGIN HERE]</div>
</div>
</div>
</div>
<!-- end collage opt1 -->
```
*Version-specific JS:*
```javascript
$j('.collage.opt1 .mpContent').each(function(){
    if($j(this).find('img').length){
        $j(this).css('background-image', "url("+ $j(this).find('img').attr("src") +")");       
        }
    else {
        $j(this).parent().addClass('no-collage-img');
    }
    if($j(this).find('a').length) {
        $j(this).parent().addClass('hasCalloutLink').parent().addClass('hasCalloutLink');
        $j(this).find('a').addClass('abut-transparent');
        var collage_callout_href = $j('a', this).attr('href');
        var collage_callout_title = $j('a',this).text();
        var ImageAltText = "Image for " + collage_callout_title;
        $j( 'img',this).attr('alt',ImageAltText);
        var outerCollageCalloutAnchor = $j( "<a class='outerCollageCalloutAnchor'></a>" ).attr( "href", collage_callout_href);
        $j( this ).find('img').wrap( outerCollageCalloutAnchor );
        //var ariaLinkLabel = "Click to view " + $j('.event-info-wrap .event-title',this).text();	
    }
    else{}
});
```
[Example](https://www.ceclients.com/sites/FED_2020_Essential_Sites/default.aspx?p=dynamicmodule&pageid=82&ssid=100338&vnf=1)
***
### Collage 2:
![Collage v2](https://clubessential.s3.us-east-1.amazonaws.com/sites/FED_2020_Essential_Sites/images/githubwiki/collage-2.png)
*Version-specific HTML:*
```html
<div class="collage opt2">
<div>
<div>
<div class="one">[MINIPAGE PLUGIN HERE]</div>
<div class="two">[MINIPAGE PLUGIN HERE]</div>
<div class="three">[MINIPAGE PLUGIN HERE]</div>
</div>
<div>
<div class="four">[MINIPAGE PLUGIN HERE]</div>
<div class="five">[MINIPAGE PLUGIN HERE]</div>
</div>
<div>
<div class="six">[MINIPAGE PLUGIN HERE]</div>
<div class="seven">[MINIPAGE PLUGIN HERE]</div>
</div>
</div>
</div>
<!-- end collage-opt2 -->
```
*Version-specific JS:*
```javascript
$j('.collage.opt2 .mpContent').each(function(){
    if($j(this).find('img').length){
        $j(this).css('background-image', "url("+ $j(this).find('img').attr("src") +")");       
        }
    else {
        $j(this).parent().addClass('no-collage-img');
    }
    if($j(this).find('a').length) {
        $j(this).parent().addClass('hasCalloutLink').parent().addClass('hasCalloutLink');
        $j(this).find('a').addClass('abut-transparent');
        var collage_callout_href = $j('a', this).attr('href');
        var collage_callout_title = $j('a',this).text();
        var ImageAltText = "Image for " + collage_callout_title;
        $j( 'img',this).attr('alt',ImageAltText);
        var outerCollageCalloutAnchor = $j( "<a class='outerCollageCalloutAnchor'></a>" ).attr( "href", collage_callout_href);
        $j( this ).find('img').wrap( outerCollageCalloutAnchor );
        //var ariaLinkLabel = "Click to view " + $j('.event-info-wrap .event-title',this).text();	
    }
    else{}
});
```
[Example](https://www.ceclients.com/sites/FED_2020_Essential_Sites/default.aspx?p=dynamicmodule&pageid=83&ssid=100339&vnf=1)
***
### Collage 3:
![Collage v3](https://clubessential.s3.us-east-1.amazonaws.com/sites/FED_2020_Essential_Sites/images/githubwiki/collage-3.png)
*Version-specific HTML:*
```html
<div class="collage opt3">
<div>
<div>
<div class="one">[MINIPAGE PLUGIN HERE]</div>
<div class="two">[MINIPAGE PLUGIN HERE]</div>
<div class="three">[MINIPAGE PLUGIN HERE]</div>
<div class="four">[MINIPAGE PLUGIN HERE]</div>
<div class="five">[MINIPAGE PLUGIN HERE]</div>
</div>
<div>
<div class="six">[MINIPAGE PLUGIN HERE]</div>
<div class="seven">[MINIPAGE PLUGIN HERE]</div>
<div class="eight">[MINIPAGE PLUGIN HERE]</div>
</div>
<div>
<div class="nine">[MINIPAGE PLUGIN HERE]</div>
<div class="ten">[MINIPAGE PLUGIN HERE]</div>
<div class="eleven">[MINIPAGE PLUGIN HERE]</div>
<div class="twelve">[MINIPAGE PLUGIN HERE]</div>
</div>
</div>
</div>
<!-- end collage opt-3 -->
```
*Version-specific JS:*
```javascript
$j('.collage.opt3 .mpContent').each(function(){
    if($j(this).find('img').length){
        $j(this).css('background-image', "url("+ $j(this).find('img').attr("src") +")");       
        }
    else {
        $j(this).parent().addClass('no-collage-img');
    }
    if($j(this).find('a').length) {
        $j(this).parent().addClass('hasCalloutLink').parent().addClass('hasCalloutLink');
        $j(this).find('a').addClass('abut-transparent');
        var collage_callout_href = $j('a', this).attr('href');
        var collage_callout_title = $j('a',this).text();
        var ImageAltText = "Image for " + collage_callout_title;
        $j( 'img',this).attr('alt',ImageAltText);
        var outerCollageCalloutAnchor = $j( "<a class='outerCollageCalloutAnchor'></a>" ).attr( "href", collage_callout_href);
        $j( this ).find('img').wrap( outerCollageCalloutAnchor );
        //var ariaLinkLabel = "Click to view " + $j('.event-info-wrap .event-title',this).text();	
    }
    else{}
});
```
[Example](https://www.ceclients.com/sites/FED_2020_Essential_Sites/default.aspx?p=dynamicmodule&pageid=84&ssid=100340&vnf=1)
***
### Collage 4:
![Collage v4](https://clubessential.s3.us-east-1.amazonaws.com/sites/FED_2020_Essential_Sites/images/githubwiki/collage-4.png)
**Note:** This layout uses CSS Grid.

*Version-specific HTML:*
```html
<section class="collage opt4">
<div>[MINIPAGE PLUGIN HERE]</div>
<div>[MINIPAGE PLUGIN HERE]</div>
<div>[MINIPAGE PLUGIN HERE]</div>
<div>[MINIPAGE PLUGIN HERE]</div>
<div>[MINIPAGE PLUGIN HERE]</div>
<div>[MINIPAGE PLUGIN HERE]</div>
<div>[MINIPAGE PLUGIN HERE]</div>
</section>
<!-- end collage opt4 -->
```

[Example](https://www.ceclients.com/sites/FED_2020_Essential_Sites/default.aspx?p=dynamicmodule&pageid=85&ssid=100341&vnf=1)
***