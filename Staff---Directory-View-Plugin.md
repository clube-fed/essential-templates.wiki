Based off the Directory View plugin, this setup lets the client handle all staff changes inside the Directory on site instead of using Minipages, which should save the hassle of needing to tweak things twice. Only exception is that bigger bio items can't be applied to this view and would need to be added separately via something akin to a Modal Popup or something similar.

Demo Page [here](https://www.ceclients.com/sites/TheRogerHodgeClub/default.aspx?p=dynamicmodule&pageid=121&ssid=100106&vnf=1).

Demo Image:

![Demo Image](https://www.ceclients.com/sites/TheRogerHodgeClub/images/dynamic/getImage.gif?ID=100032)


## Setup

The initital setup for this requires a few things:

* This consists of 1-3 Plugins (Directory View is bare minimum, scripts and styles can either go in Object/Style/Script or in separate files). 
* The Directory View is going to vary from site to site but you need to make sure at least one Custom Definition (IE: udef_Text3, udef_Text4, etc) is available in order to have an image display as the Profile Image pulled from the Directory View has a host of issues in the form of Sizing + Permissions being invalid for public view. 
* Additionally, you will want to have a Static Group that a client can assign instead of pulling all Staff Members (Potentially multiple if they have different subsets IE: Golf, Tennis, Dining, etc.)


### Directory Plugin

***Example Plugin Code for the First Layout in the Image Above (Uses udef3):***
```html
<div class="card">
<!-- Begin Card -->
<div class="card-link-wrap">
<div class="card-bg-img" style="background-image: url('##UDEF_udef_Text3_value_UDEF##');">
<div><img src="##UDEF_udef_Text3_value_UDEF##" alt="##DISPLAYNAME## - Staff Headshot"></div>
</div>
<div class="card-text">
<div>
<h4>##FNAME## ##LNAME##</h4>
<div>##UDEF_udef_Text2_value_UDEF##</div>
<a href="tel:##ADDR_addPhone1_ADDR##"><span class="ce-icon ce-icon-phone-call" aria-hidden="true"></span></a>
<span attr-email="##EMAIL1##" class="prepend-email"><span class="ce-icon ce-icon-letter" aria-hidden="true"></span></span>
</div>
</div>
<!-- End Card -->
</div>
</div>
```

***Example Plugin Settings for the First Layout in the Image Above (Uses udef3):***
![Directory Plugin](https://www.ceclients.com/sites/TheRogerHodgeClub/images/dynamic/getImage.gif?ID=100033)

### Scripts

This is needed to deal with the email, its why the wrapper for that section is an attr-email instead of just mailto: in an href. For some reason the plugin does not like mailto: being used so we need to add it in manually after the page is loaded.

```javascript
$j('.prepend-email').each(function(){
    $j(this).on('click', function (event) { event.preventDefault(); var email = $j(this).attr('attr-email'); window.location = 'mailto:' + email; });
});
```

### Styles
Remember these styles are specific to the version one item in the image at the top. You can adjust all styles as needed on your end.

```css
.sitewrap:not(.essential) .card-deck.meet-the-team-1 { -webkit-box-pack: center; -ms-flex-pack: center; justify-content: center; -ms-flex-wrap: wrap; flex-wrap: wrap; margin: 0 auto; padding: 65px 60px 35px; background-image: url(images/tile_pattern_bg.jpg); }
@media (max-width: 1199px) { .sitewrap:not(.essential) .card-deck.meet-the-team-1 { padding-left: 15px; padding-right: 15px; } }
@media (max-width: 991px) { .sitewrap:not(.essential) .card-deck.meet-the-team-1 { -ms-flex-wrap: wrap; flex-wrap: wrap; -webkit-box-align: stretch; -ms-flex-align: stretch; align-items: stretch; } }
@media (max-width: 576px) { .sitewrap:not(.essential) .card-deck.meet-the-team-1 { -webkit-box-orient: horizontal; -webkit-box-direction: normal; -ms-flex-direction: row; flex-direction: row; } }
.sitewrap:not(.essential) .card-deck.meet-the-team-1 > h3 { -webkit-box-flex: 0; -ms-flex: 0 0 100%; flex: 0 0 100%; margin-bottom: 12px; text-align: center; }
@media (min-width: 1200px) { .sitewrap:not(.essential) .card-deck.meet-the-team-1 > h3 { text-align: left; padding-left: 10px; } }
.sitewrap:not(.essential) .card-deck.meet-the-team-1 .directoryViewWrapper,
.sitewrap:not(.essential) .card-deck.meet-the-team-1 .RadAjaxPanel{ display: block; width: 100%; }
.sitewrap:not(.essential) .card-deck.meet-the-team-1 .profileDisplay{ margin-bottom: 4px; border: none; -webkit-box-flex: 0; -ms-flex: 0 1 265px; flex: 0 1 265px; max-width: 265px; background: transparent; margin-left: 10px; margin-right: 10px; }
.sitewrap:not(.essential) .card-deck.meet-the-team-1 .card-link-wrap { position: relative; text-decoration: none; display: -webkit-box; display: -ms-flexbox; display: flex; -webkit-box-orient: vertical; -webkit-box-direction: normal; -ms-flex-direction: column; flex-direction: column; -ms-flex-preferred-size: 100%; flex-basis: 100%; }
.sitewrap:not(.essential) .card-deck.meet-the-team-1 .card-bg-img { background-size: cover; background-repeat: no-repeat; background-position: center center; background-color: #434a59; display: block; max-width: 100%; position: relative; }
.sitewrap:not(.essential) .card-deck.meet-the-team-1 .card-bg-img > * { display: block; height: 100%; left: 0; position: absolute; top: 0; width: 100%; }
.sitewrap:not(.essential) .card-deck.meet-the-team-1 .card-bg-img:before { content: ''; display: block; padding-top: calc((350/265) * 100%); }
@media (max-width: 991px) { .sitewrap:not(.essential) .card-deck.meet-the-team-1 .card-bg-img { position: relative; } }
.sitewrap:not(.essential) .card-deck.meet-the-team-1 .card-bg-img:after { content: ''; position: absolute; top: 0; left: 0; bottom: 0; right: 0; width: 100%; background-color: rgba(0, 0, 0, 0); -webkit-transition: background 0.3s ease-in-out; transition: background 0.3s ease-in-out; }
@media (max-width: 1024px) { .sitewrap:not(.essential) .card-deck.meet-the-team-1 .card-bg-img:after { content: none; } }
.sitewrap:not(.essential) .card-deck.meet-the-team-1 .card-bg-img >  img { visibility: hidden; width: 100%; }
.sitewrap:not(.essential) .card-deck.meet-the-team-1 .card-text { top: auto; height: auto; padding: 2.2rem 0 2.9rem; border-bottom: none; display: -webkit-box; display: -ms-flexbox; display: flex; -webkit-box-pack: center; -ms-flex-pack: center; justify-content: center; -webkit-box-orient: vertical; -webkit-box-direction: normal; -ms-flex-direction: column; flex-direction: column; -webkit-box-flex: 1; -ms-flex-positive: 1; flex-grow: 1; }
.sitewrap:not(.essential) .card-deck.meet-the-team-1 .card-text > div{ font-size: 2.1rem; font-weight: 500; line-height: 1.2; color: #434a59; z-index: 1; position: relative; -webkit-transition: color 0.3s ease-in-out; transition: color 0.3s ease-in-out; }
.sitewrap:not(.essential) .card-deck.meet-the-team-1 .card-text  h4, .sitewrap:not(.essential) .card-deck.meet-the-team-1 .card-text  .formSection .rosterletteroff, .formSection .sitewrap:not(.essential) .card-deck.meet-the-team-1 .card-text  .rosterletteroff { text-transform: none; font-weight: 500; font-family: "brandon-grotesque", sans-serif; margin-bottom: 3px; }
.sitewrap:not(.essential) .card-deck.meet-the-team-1 .card-text > div div { font-style: italic; color: #777777; font-size: 1.8rem; margin-bottom: 11px; }
.sitewrap:not(.essential) .card-deck.meet-the-team-1 .card-text  a { text-decoration: none; font-size: 0; color: #434a59; }
.sitewrap:not(.essential) .card-deck.meet-the-team-1 .card-text  a:nth-of-type(n+2) { margin-left: 15px; }
.sitewrap:not(.essential) .card-deck.meet-the-team-1 .card-text  span[class*="icon"] { color: #f06a42; font-size: 1.8rem; }
.sitewrap:not(.essential) .card-deck.meet-the-team-1 .card-admin { display: -webkit-box; display: -ms-flexbox; display: flex; -webkit-box-pack: center; -ms-flex-pack: center; justify-content: center; text-align: center; }
.sitewrap:not(.essential) .card-deck.meet-the-team-1 .card-admin > div { display: -webkit-box; display: -ms-flexbox; display: flex; -webkit-box-orient: vertical; -webkit-box-direction: normal; -ms-flex-direction: column; flex-direction: column; }
.sitewrap:not(.essential) .card-deck.meet-the-team-1 .card-admin > div .clickToEditDiv { border-color: #434a59; border-style: solid; border-width: 1px 0; padding: 0.5rem 1rem !important; margin: 5px 0 !important; height: 100%; }
.sitewrap:not(.essential) .card-deck.meet-the-team-1 .card-admin > div .clickToEditDiv:before { content: ''; display: block; font-size: 1.2rem; }
.sitewrap:not(.essential) .card-deck.meet-the-team-1 .card-admin > div .clickToEditDiv img { max-width: 100%; }
.sitewrap:not(.essential) .card-deck.meet-the-team-1 .card-admin > div.card-cte-img .clickToEditDiv:before { content: 'Image:'; }
.sitewrap:not(.essential) .card-deck.meet-the-team-1 .card-admin > div.card-cte-txt .clickToEditDiv:before { content: 'Info:'; }
.sitewrap:not(.essential) .card-deck.meet-the-team-1 .card-admin > div:first-child .clickToEditDiv { border-width: 1px 0 1px 1px; padding-left: 0.5rem !important; }
.sitewrap:not(.essential) .card-deck.meet-the-team-1 .card-admin > div:last-child .clickToEditDiv { border-width: 1px 1px 1px 0; padding-right: 0.5rem !important; }
.sitewrap:not(.essential) .card-deck.meet-the-team-1 .card-bg-img > * > *{  display: block; height: 100%; left: 0; position: absolute; top: 0; width: 100%; opacity: 0; }
.sitewrap:not(.essential) .card-deck.meet-the-team-1 [id^="directoryViewProfilesWrapper"]{  display: -ms-flexbox; display: flex; -ms-flex-direction: column; flex-direction: column; -webkit-box-pack: center; -ms-flex-pack: center; justify-content: center; -ms-flex-wrap: wrap; flex-wrap: wrap; margin: 0 auto; padding: 15px 30px; }
@media (min-width: 576px){
  .sitewrap:not(.essential) .card-deck.meet-the-team-1 [id^="directoryViewProfilesWrapper"]{  -ms-flex-flow: row wrap; flex-flow: row wrap; margin-right: -15px; margin-left: -15px; }
}
.ce-icon{ display: inline-block; font: normal normal normal 1em/1 'Nucleo2020'; speak: none; text-transform: none; -webkit-font-smoothing: antialiased; -moz-osx-font-smoothing: grayscale; }
.prepend-email{ cursor: pointer; }
.card-text a[href="tel:"], .card-text div span[attr-email=""]{ display: none !important; }
```


## Version 2 In the Image
### Directory Plugin
The Plugin settings themselves are the same the HTML changes as you can see below.

***Example Plugin Code for the Second Layout in the Image Above (Uses udef3):***
```html
<div class="card">
<!-- Begin Card -->
<div class="card-link-wrap">
<div class="card-bg-img">
<div style="background-image: url('##UDEF_udef_Text3_value_UDEF##');"><img src="##UDEF_udef_Text3_value_UDEF##" alt="##DISPLAYNAME## - Staff Headshot"></div>
</div>
<div class="card-name">
<div>
<strong>##FNAME## ##LNAME##</strong><br>
<em>##UDEF_udef_Text2_value_UDEF##</em>
</div>
</div>
<div class="card-text">
<div>
<a href="tel:##ADDR_addPhone1_ADDR##"><span class="ce-icon ce-icon-phone-call" aria-hidden="true"></span> ##ADDR_addPhone1_ADDR##</a><br>
<span attr-email="##EMAIL1##" class="prepend-email"><span class="ce-icon ce-icon-letter" aria-hidden="true"></span> ##EMAIL1##</span>
</div>
</div>
</div>
<!-- End Card -->
</div>
```

### Scripts
Scripts are identical to Version 1.

```javascript
$j('.prepend-email').each(function(){
    $j(this).on('click', function (event) { event.preventDefault(); var email = $j(this).attr('attr-email'); window.location = 'mailto:' + email; });
});
```

### Styles
Remember these styles are specific to the version two item in the image at the top. You can adjust all styles as needed on your end.

```css
.card-deck.meet-the-team-2 { -webkit-box-pack: center; -ms-flex-pack: center; justify-content: center; -ms-flex-wrap: wrap; flex-wrap: wrap; margin: 0 auto; padding: 113px 0 35px; max-width: 1315px; background: #fff; }
@media (max-width: 991px) { .card-deck.meet-the-team-2 { -ms-flex-wrap: wrap; flex-wrap: wrap; -webkit-box-align: stretch; -ms-flex-align: stretch; align-items: stretch; padding-top: 60px; } }
@media (max-width: 576px) { .card-deck.meet-the-team-2 { -webkit-box-orient: horizontal; -webkit-box-direction: normal; -ms-flex-direction: row; flex-direction: row; } }
.card-deck.meet-the-team-2 > .col-12 { margin-bottom: 5.4rem; }
.card-deck.meet-the-team-2 > h3 { -webkit-box-flex: 0; -ms-flex: 0 0 100%; flex: 0 0 100%; margin-bottom: 12px; text-align: center; }
@media (min-width: 1200px) { .card-deck.meet-the-team-2 > h3 { text-align: left; padding-left: 10px; } }
.sitewrap:not(.essential) .card-deck.meet-the-team-2 .directoryViewWrapper,
.sitewrap:not(.essential) .card-deck.meet-the-team-2 .RadAjaxPanel{ display: block; width: 100%; }
.card-deck.meet-the-team-2 .profileDisplay{ margin-bottom: 50px; border: none; -webkit-box-flex: 0; -ms-flex: 0 1 383px; flex: 0 1 383px; max-width: 383px; background: transparent; margin-left: auto; margin-right: auto; padding: 0 15px; }
.card-deck.meet-the-team-2 .card-link-wrap { position: relative; text-decoration: none; display: -webkit-box; display: -ms-flexbox; display: flex; -ms-flex-wrap: wrap; flex-wrap: wrap; }
.card-deck.meet-the-team-2 .card-bg-img { margin-right: 12px; min-height: 10.4rem; }
@media (max-width: 991px) { .card-deck.meet-the-team-2 .card-bg-img { position: relative; } }
.card-deck.meet-the-team-2 .card-bg-img:after { position: absolute; top: 0; left: 0; bottom: 0; right: 0; width: 100%; background-color: rgba(0, 0, 0, 0); -webkit-transition: background 0.3s ease-in-out; transition: background 0.3s ease-in-out; }
@media (max-width: 1024px) { .card-deck.meet-the-team-2 .card-bg-img:after { content: none; } }
.card-deck.meet-the-team-2 .card-bg-img > div { border-radius: 50%; background-size: cover; background-repeat: no-repeat; background-position: center center; -webkit-box-shadow: 0 2px 4px 0 rgba(0, 0, 0, 0.09); box-shadow: 0 2px 4px 0 rgba(0, 0, 0, 0.09); }
.card-deck.meet-the-team-2 .card-bg-img > div img { visibility: hidden; width: 100%; aspect-ratio: 1 / 1; width: 10.4rem; height: auto; }
@supports not (aspect-ratio: 1/1) { .card-deck.meet-the-team-2 .card-bg-img > div img { height: 10.4rem; display: block; max-width: 100%; position: relative; }
.card-deck.meet-the-team-2 .card-bg-img > div img > * { display: block; height: 100%; left: 0; position: absolute; top: 0; width: 100%; }
.card-deck.meet-the-team-2 .card-bg-img > div img:before { content: ''; display: block; padding-top: calc((350/383) * 100%); } }
.card-deck.meet-the-team-2 .card-name { border-bottom: 1px solid #d0d0d0; padding: 13px; -webkit-box-flex: 1; -ms-flex: 1; flex: 1; display: -webkit-box; display: -ms-flexbox; display: flex; -webkit-box-align: center; -ms-flex-align: center; align-items: center; }
.card-deck.meet-the-team-2 .card-name strong { color: #434a59; font-weight: 500; font-size: 2.1rem; line-height: 1.14; }
.card-deck.meet-the-team-2 .card-name em { color: #777777; font-weight: 400; line-height: 1.333; font-size: 1.8rem; }
.card-deck.meet-the-team-2 .card-text { top: auto; height: auto; padding: 2.4rem 0 2.9rem; border-bottom: none; display: -webkit-box; display: -ms-flexbox; display: flex; -webkit-box-pack: center; -ms-flex-pack: center; justify-content: center; -webkit-box-orient: vertical; -webkit-box-direction: normal; -ms-flex-direction: column; flex-direction: column; -webkit-box-flex: 0; -ms-flex: 0 0 100%; flex: 0 0 100%; }
.card-deck.meet-the-team-2 .card-text div { font-size: 2.1rem; font-weight: 400; line-height: 1.2; color: #434a59; z-index: 1; position: relative; -webkit-transition: color 0.3s ease-in-out; transition: color 0.3s ease-in-out; }
.card-deck.meet-the-team-2 .card-text div br { display: none; }
.card-deck.meet-the-team-2 .card-text div a, .card-deck.meet-the-team-2 .card-text div > span{ text-decoration: none; font-size: 1.6rem; color: #434a59; display: -webkit-box; display: -ms-flexbox; display: flex; -webkit-box-align: center; -ms-flex-align: center; align-items: center; margin-bottom: 1.2rem; }
.card-deck.meet-the-team-2 .card-text div a:hover, .card-deck.meet-the-team-2 .card-text div a:focus,
.card-deck.meet-the-team-2 .card-text div > span:hover,  .card-deck.meet-the-team-2 .card-text div > span:focus{ color: #f06a42; }
.card-deck.meet-the-team-2 .card-text div a:hover span[class*="icon"], .card-deck.meet-the-team-2 .card-text div a:focus span[class*="icon"],
.card-deck.meet-the-team-2 .card-text div > span:hover span[class*="icon"],  .card-deck.meet-the-team-2 .card-text div > span:focus  span[class*="icon"]{ color: #f06a42; }
.card-deck.meet-the-team-2 .card-text div a:last-child,  .card-deck.meet-the-team-2 .card-text div > span:last-child{ margin-bottom: 0; }
.card-deck.meet-the-team-2 .card-text div span[class*="icon"] { color: #434a59; font-size: 2.2rem; margin-right: 15px; -webkit-transition: color 0.3s ease-in-out; transition: color 0.3s ease-in-out; }
.card-deck.meet-the-team-2 [id^="directoryViewProfilesWrapper"]{ display: flex; -webkit-box-pack: center; -ms-flex-pack: center; justify-content: center;  -ms-flex-wrap: wrap; flex-wrap: wrap; margin: 0 auto; padding: 15px 0; max-width: 1315px; background: #fff; }
.ce-icon{ display: inline-block; font: normal normal normal 1em/1 'Nucleo2020'; speak: none; text-transform: none; -webkit-font-smoothing: antialiased; -moz-osx-font-smoothing: grayscale; }
.prepend-email{ cursor: pointer; }
.card-text a[href="tel:"], .card-text div span[attr-email=""]{ display: none !important; }
```