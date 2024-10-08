## Overview:


**Jump to:** 
|[Calendar 1](https://github.com/clube-fed/essential-templates-2020/wiki/Calendars#calendar-1)|[Calendar 2](https://github.com/clube-fed/essential-templates-2020/wiki/Calendars#calendar-2)|[Calendar 3](https://github.com/clube-fed/essential-templates-2020/wiki/Calendars#calendar-3)|
| ------------- | ------------- | ------------- |
|[![Calendar 1](https://static.clubessential.com/sites/FED_2020_Essential_Sites/images/githubwiki/v2022/calendar-1.jpg)](https://github.com/clube-fed/essential-templates-2020/wiki/Calendars#calendar-1)|[![Calendar 2](https://static.clubessential.com/sites/FED_2020_Essential_Sites/images/githubwiki/v2022/calendar-2.jpg)](https://github.com/clube-fed/essential-templates-2020/wiki/Calendars#calendar-2)|[![Calendar 3](https://static.clubessential.com/sites/FED_2020_Essential_Sites/images/githubwiki/v2022/calendar-3.jpg)](https://github.com/clube-fed/essential-templates-2020/wiki/Calendars#calendar-3)|
 
Archived: [Calendar 4](https://github.com/clube-fed/essential-templates-2020/wiki/Calendars#calendar-4---archived)
***

### Calendar 1:
![Calendar v1](https://static.clubessential.com/sites/FED_2020_Essential_Sites/images/githubwiki/v2022/calendar-1.jpg)

*Version-specific HTML:*
```html
<div class="calendar opt1">
<div class="priv-hm-title">Upcoming Featured Events</div>
<a class="view-all-link float-lg-right" href="FULLCALENDARURL">View Full Calendar</a>[CALENDAR PLUGIN HERE]</div>
```
*Calendar - **Day HTML**:*
```html
##EVENTSTRING##
```
*Calendar - **Item HTML**:*
```html
<a class="event-link" href="##LINKTOEVENT##">
<div class="event-date">##EVENTDATE##</div>
<div class="event-image">##EVENTIMAGE##[DEFAULT THUMBNAIL IMAGE HERE]</div>
<div class="event-info">
<div class="event-title">##TITLE##</div>
<div class="event-cta">Event Details<span class="nc-icon-outline arrows-1_circle-right-37"></span></div>
</div>
</a>
```
*Version-specific JS:*
```javascript
$j('.calendar.opt1 [id$="EventsWrapper"] > div').each(function(){
    $j(this).contents().unwrap();
});
$j('.calendar.opt1 [id$="EventsWrapper"] > a').each(function(){
    $j('.event-image', this).css('background-image', "url("+ $j('.event-image img', this).attr("src") +")");
    //var eventTitle = $j('.event-title',this).text();
    //$j( '.event-image img:first-child', this ).attr('alt',eventTitle);
    $j( '.event-image img', this ).attr('alt','');
    $j( '.event-image img + img', this ).attr('aria-hidden','true').attr('alt','');
});
```
[Example](https://summitparkclub.com/default.aspx?p=dynamicmodule&pageid=117&ssid=100362&vnf=1)

***
### Calendar 2:
![Calendar v2](https://static.clubessential.com/sites/FED_2020_Essential_Sites/images/githubwiki/v2022/calendar-2.jpg)

*Version-specific HTML:*
```html
<div class="calendar opt2">
<div class="priv-hm-title">Upcoming Events</div>
<a class="view-all-link float-md-right" href="FULLCALENDARURL">View Full Calendar</a>
[CALENDAR PLUGIN HERE]
</div>
<!-- end calendar -->
```
*Calendar - **Day HTML**:*
```html
##EVENTSTRING##
```
*Calendar - **Item HTML**:*
```html
<a class="event-link" href="##LINKTOEVENT##">
<div class="event-image">##EVENTIMAGE##[DEFAULT THUMBNAIL IMAGE HERE]</div>
<div class="event-info">
<div class="event-date"><span class="nc-icon-outline ui-1_calendar-57"></span>##EVENTDATE##</div>
<div class="event-title">##TITLE##</div>
</div>
</a>
```
*Version-specific JS:*
```javascript
$j('.calendar.opt2 [id$="EventsWrapper"] > div').each(function(){
    $j(this).contents().unwrap();
});  
$j('.calendar.opt2 [id$="EventsWrapper"] > a').each(function(){
    $j('.event-image', this).css('background-image', "url("+ $j('.event-image img', this).attr("src") +")");
    //var eventTitle = $j('.event-title',this).text();
    //$j( '.event-image img:first-child', this ).attr('alt',eventTitle);
    $j( '.event-image img', this ).attr('alt','');
    $j( '.event-image img + img', this ).attr('aria-hidden','true').attr('alt','');
});
```
[Example](https://summitparkclub.com/default.aspx?p=dynamicmodule&pageid=118&ssid=100363&vnf=1)

*Two Column HTML*
```html
<div class="container-fluid two-column">
<div class="row">
<div class="col-lg-9">Calendar</div>
<div class="col-lg-3">Articles</div>
</div>
</div>
```
***
### Calendar 3:
![Calendar v3](https://static.clubessential.com/sites/FED_2020_Essential_Sites/images/githubwiki/v2022/calendar-3.jpg)

*Version-specific HTML:*
```html
<div class="calendar opt3">
<div class="priv-hm-title">Upcoming Featured Events</div>
<a class="view-all-link" href="FULLCALENDARURL">Full Calendar</a>[CALENDAR PLUGIN HERE]</div>
```
*Calendar - **Day HTML**:*
```html
##EVENTSTRING##
```
*Calendar - **Item HTML**:*
```html
<a class="event-link" href="##LINKTOEVENT##">
<div class="event-image">##EVENTIMAGE##[DEFAULT THUMBNAIL IMAGE HERE]
<div class="event-date">##EVENTDATE##</div>
</div>
<div class="event-info">
<div class="event-title">##TITLE##</div>
<div class="event-cta"><span class="nc-icon-outline arrows-1_circle-right-37"></span></div>
</div>
</a>
```
*Version-specific JS:*
```javascript
$j('.calendar.opt3 [id$="EventsWrapper"] > div').each(function(){
    $j(this).contents().unwrap();
});
$j('.calendar.opt3 [id$="EventsWrapper"] > a').each(function(){
    $j('.event-image', this).css('background-image', "url("+ $j('.event-image img', this).attr("src") +")");
    //var eventTitle = $j('.event-title',this).text();
    //$j( '.event-image img:first-child', this ).attr('alt',eventTitle);
    $j( '.event-image img', this ).attr('alt','');
    $j( '.event-image img + img', this ).attr('aria-hidden','true').attr('alt','');
});
```
[Example](https://summitparkclub.com/default.aspx?p=dynamicmodule&pageid=119&ssid=100364&vnf=1)
***
### Calendar 4 - Archived:
![Calendar v4](https://static.clubessential.com/sites/FED_2020_Essential_Sites/images/githubwiki/calendar-4.jpg)
* This layout uses calendar plugin and slick slider

*Version-specific HTML:*
```html
<div class="calendar opt4">[MINIPAGE PLUGIN HERE]
[CALENDAR PLUGIN HERE][OBJECT PLUGIN HERE]</div>
```
*Calendar - **Day HTML**:*
```html
##EVENTSTRING##
```
*Calendar - **Item HTML**:*
```html
<div class="event-wrap">
<div class="event-image">##EVENTIMAGE##[DEFAULT THUMBNAIL IMAGE HERE]</div>
<div class="event-info">
<div class="event-date"><span class="nc-icon-mini ui-1_calendar-60"></span>##EVENTDATE##</div>
<div class="event-title">##TITLE##</div>
<div class="event-summary">##EVENTSUMMARY##</div>
<a class="event-cta" href="##LINKTOEVENT##">Event Details<span class="nc-icon-outline arrows-1_circle-right-37"></span></a>
</div>
</div>
```
*Object Plugin JS:*
```
<link rel="stylesheet" type="text/css" href="https://static.clubessential.com/libs/slick/slick.css"/>
<script type="text/javascript" src="https://static.clubessential.com/libs/slick/slick.min.js"></script>
<script>
$j('.calendar.opt4 [id$="EventsWrapper"] > div[class^="calPlugin"] > .event-wrap').unwrap();

function setSlickArrowsHeight() {
  $j('.slick-arrow').css('height', $j('.event-wrap.slick-active .event-image').outerHeight() + "px");
}

function checkForSlickComplete() {
 if ($j('[id$="EventsWrapper"]').hasClass('slick-slider')){
  $j('[id$="EventsWrapper"]').css('opacity','1');
    setSlickArrowsHeight();}
  else {setTimeout(checkForSlickComplete, 500);}
}

$j(window).load(function(){
    checkForSlickComplete();    
  $j('div[id$="EventsWrapper"]').slick({
        dots: false,
        arrows: true,
        infinite: true,
        slidesToShow: 1,    
        fade: true,
        speed: 1500,
        slidesToScroll: 1,
        autoplay: true,
	autoplaySpeed: 10000,
        prevArrow: '<button type="button" class="slick-prev"><span class="nc-icon-glyph arrows-1_minimal-left"></span><span class="sr-only">Previous</span></button>',
        nextArrow: '<button type="button" class="slick-next"><span class="nc-icon-glyph arrows-1_minimal-right"></span><span class="sr-only">Next</span></button>',
        responsive: [
        {
      		breakpoint: 1025,
      		settings: {
        		arrows: false
      		}
    	},
	{
		breakpoint: 769,
                settings: {
                        fade: false,
                        speed: 500
    			/*arrows: true,
    			prevArrow: $j('button.prev-slide'),
    			nextArrow: $j('button.next-slide'),*/
    /*appendArrows: $j('.slide-arrows')*/
    		}
	},
	]
});
setSlickArrowsHeight();
});

$j('div[id$="EventsWrapper"]').on('afterChange', function(event, slick, currentSlide, nextSlide){
    setSlickArrowsHeight();
  });    
$j(window).resize(function(){
	$j('div[id$="EventsWrapper"]').slick('resize');
    setSlickArrowsHeight();
});
</script>
```
*Version-specific JS:*
```javascript
$j('.calendar.opt4 > .mpContent:first-child').each(function(){
    $j(this).css('background-image', "url("+ $j('img', this).attr("src") +")");
});
```
[Example](https://www.summitparkclub.com/default.aspx?p=dynamicmodule&pageid=23&ssid=100066&vnf=1)
***