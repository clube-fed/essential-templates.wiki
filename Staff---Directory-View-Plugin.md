Based off the Directory View plugin, this setup lets the client handle all staff changes inside the Directory on site instead of using Minipages, which should save the hassle of needing to tweak things twice. Only exception is that bigger bio items can't be applied to this view and would need to be added separately via something akin to a Modal Popup or something similar.

Demo Page [here](https://demo.grandkeyclub.com/default.aspx?p=DynamicModule&pageid=408424&ssid=).

Demo Image:

![Demo Image](https://www.ceclients.com/sites/TheRogerHodgeClub/images/dynamic/getImage.gif?ID=100032)


## Setup

The initital setup for this requires a few things:

* This consists of 1-3 Plugins (Directory View is bare minimum, scripts and styles can either go in Object/Style/Script or in separate files). 
* The Directory View is going to vary from site to site but you need to make sure at least one Custom Definition (IE: udef_Text3, udef_Text4, etc) is available in order to have an image display as the Profile Image pulled from the Directory View has a host of issues in the form of Sizing + Permissions being invalid for public view. 
* Additionally, you will want to have a Static Group that a client can assign instead of pulling all Staff Members (Potentially multiple if they have different subsets IE: Golf, Tennis, Dining, etc.)

### Scripts

This is needed to deal with the email, its why the wrapper for that section is an attr-email instead of just mailto: in an href. For some reason the plugin does not like mailto: being used so we need to add it in manually after the page is loaded.

```javascript
$j('.prepend-email').each(function(){
    $j(this).on('click', function (event) { event.preventDefault(); var email = $j(this).attr('attr-email'); window.location = 'mailto:' + email; });
});
```

### Directory Plugin

***Example Plugin Code for the First Layout in the Image Above (Uses udef3):***
```html
<div class="staff-card">
<!-- Begin Card -->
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
```

***Example Plugin Settings for the First Layout in the Image Above (Uses udef3):***
![Directory Plugin](https://www.ceclients.com/sites/TheRogerHodgeClub/images/dynamic/getImage.gif?ID=100033)

### Page Wrapper
```html
<div class="meet-the-team-1">
<h3>Meet Your Team</h3>
DIRECTORY PLUGIN GOES HERE
</div>
```

### Styles
Remember these styles are specific to the version one item in the image at the top. You can adjust all styles as needed on your end.

```css
.meet-the-team-1{ display: flex; flex-wrap: wrap; justify-content: center; margin: 0 auto; padding: 65px 60px 35px; }
.meet-the-team-1 > h3{ flex: 0 0 100%; margin-bottom: 12px; text-align: center; }
.meet-the-team-1 .directoryViewWrapper, .meet-the-team-1 .RadAjaxPanel{ display: block; width: 100%; }
.meet-the-team-1 .profileDisplay{ margin-bottom: 4px; border: none; flex: 0 1 265px; max-width: 265px; background: transparent; margin-left: 10px; margin-right: 10px; }
.meet-the-team-1 .card-bg-img { background-size: cover; background-repeat: no-repeat; background-position: center center; background-color: #434a59; display: block; max-width: 100%; position: relative; }
.meet-the-team-1 .card-bg-img[style*="url('')"]{ background-image: url('https://placehold.co/265x350?text=No+Image+Available') !important; } 
.meet-the-team-1 .card-bg-img > *{ display: block; height: 100%; left: 0; position: absolute; top: 0; width: 100%; }
.meet-the-team-1 .card-bg-img:before { content: ''; display: block; padding-top: calc((350/265) * 100%); }
.meet-the-team-1 .card-bg-img >  img { visibility: hidden; width: 100%; }
.meet-the-team-1 .card-text { top: auto; height: auto; padding: 2.2rem 0 2.9rem; border-bottom: none; display: flex; justify-content: center; flex-direction: column; flex-grow: 1; }
.meet-the-team-1 .card-text > div{ font-size: 2.1rem; font-weight: 500; line-height: 1.2; color: #434a59; z-index: 1; position: relative; transition: color 0.3s ease-in-out; }
.meet-the-team-1 .card-text  h4, .meet-the-team-1 .card-text  .formSection .rosterletteroff, .formSection .meet-the-team-1 .card-text  .rosterletteroff { text-transform: none; font-weight: 500; font-family: "brandon-grotesque", sans-serif; margin-bottom: 3px; }
.meet-the-team-1 .card-text > div div { font-style: italic; color: #777777; font-size: 1.8rem; margin-bottom: 11px; }
.meet-the-team-1 .card-text  a { text-decoration: none; font-size: 0; color: #434a59; }
.meet-the-team-1 .card-text  a:nth-of-type(n+2) { margin-left: 15px; }
.meet-the-team-1 .card-text  span[class*="icon"] { color: #f06a42; font-size: 1.8rem; }
.meet-the-team-1 .card-bg-img > * > *{  display: block; height: 100%; left: 0; position: absolute; top: 0; width: 100%; opacity: 0; }
.meet-the-team-1 [id^="directoryViewProfilesWrapper"]{ display: flex; flex-direction: column; justify-content: center; flex-wrap: wrap; margin: 0 auto; padding: 15px 30px; }
.ce-icon{ display: inline-block; font: normal normal normal 1em/1 'Nucleo2020'; speak: none; text-transform: none; -webkit-font-smoothing: antialiased; -moz-osx-font-smoothing: grayscale; }
.prepend-email{ cursor: pointer; }
.card-text a[href="tel:"], .card-text div span[attr-email=""]{ display: none !important; }
@media (max-width: 1199px){ 
  .meet-the-team-1 { padding-left: 15px; padding-right: 15px; } 
}
@media (min-width: 576px){
  .meet-the-team-1 [id^="directoryViewProfilesWrapper"]{ flex-flow: row wrap; margin-right: -15px; margin-left: -15px; }
}
```


## Version 2 In the Image
### Directory Plugin
The Plugin settings themselves are the same the HTML changes as you can see below.

### Page Wrapper
```html
<div class="meet-the-team-2">
<div class="col-12 col-lg-9">
<div>
MINIPAGE HERE
</div>
DIRECTORY PLUGIN
</div>
</div>
```

***Example Plugin Code for the Second Layout in the Image Above (Uses udef3):***
```html
<div class="staff-card">
<!-- Begin Card -->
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
<!-- End Card -->
</div>
```

### Styles
Remember these styles are specific to the version two item in the image at the top. You can adjust all styles as needed on your end.

```css
.meet-the-team-2{ display: flex; justify-content: center; margin: 0 auto; padding: 65px 60px 35px; }
.meet-the-team-2 > .col-12 { margin-bottom: 5.4rem; }
.meet-the-team-2 > h3 { flex: 0 0 100%; margin-bottom: 12px; text-align: center; }
.meet-the-team-2 .directoryViewWrapper,
.meet-the-team-2 .RadAjaxPanel{ display: block; width: 100%; }
.meet-the-team-2 .profileDisplay{ margin-bottom: 50px; border: none; flex: 0 1 383px; max-width: 383px; background: transparent; margin-left: auto; margin-right: auto; padding: 0 15px; }
.meet-the-team-2 .staff-card{ position: relative; text-decoration: none; display: flex; flex-wrap: wrap;     align-content: center; align-items: center; }
.meet-the-team-2 .card-bg-img { width: 110px; height: 110px; margin-right: 20px; position: relative; }
.meet-the-team-2 .card-bg-img div[style*="url('')"]{ background-image: url('https://placehold.co/100x70?text=No+Image+Available') !important; } 
.meet-the-team-2 .card-bg-img > div { width: 110px; height: 110px; border-radius: 50%; background-size: cover; background-repeat: no-repeat; background-position: center center; box-shadow: 0 2px 4px 0 rgba(0, 0, 0, 0.09); }
.meet-the-team-2 .card-bg-img > div img { visibility: hidden; width: 100%; }
.meet-the-team-2 .card-bg-img > div img > * { display: block; height: 100%; left: 0; position: absolute; top: 0; width: 100%; }
.meet-the-team-2 .card-bg-img > div img:before { content: ''; display: block; padding-top: calc((350/383) * 100%); }
.meet-the-team-2 .card-name { border-bottom: 1px solid #d0d0d0; padding: 15px 10px; flex: 1; display: flex; align-items: center; }
.meet-the-team-2 .card-name strong { color: #434a59; font-weight: 500; font-size: 2.1rem; line-height: 1.14; }
.meet-the-team-2 .card-name em { color: #777777; font-weight: 400; line-height: 1.333; font-size: 1.8rem; }
.meet-the-team-2 .card-text { top: auto; height: auto; padding: 2.4rem 0 2.9rem; border-bottom: none; display: flex; justify-content: center; flex-direction: column; flex: 0 0 100%; }
.meet-the-team-2 .card-text div { font-size: 2.1rem; font-weight: 400; line-height: 1.2; color: #434a59; z-index: 1; position: relative; transition: color 0.3s ease-in-out; }
.meet-the-team-2 .card-text div br { display: none; }
.meet-the-team-2 .card-text div a, .meet-the-team-2 .card-text div > span{ text-decoration: none; font-size: 1.6rem; color: #434a59; display: flex; align-items: center; margin-bottom: 1.2rem; transition: color 0.3s ease-in-out; }
.meet-the-team-2 .card-text div a:hover, .meet-the-team-2 .card-text div a:focus,
.meet-the-team-2 .card-text div > span:hover,  .meet-the-team-2 .card-text div > span:focus{ color: #f06a42; }
.meet-the-team-2 .card-text div a:hover span[class*="icon"], .meet-the-team-2 .card-text div a:focus span[class*="icon"],
.meet-the-team-2 .card-text div > span:hover span[class*="icon"],  .meet-the-team-2 .card-text div > span:focus  span[class*="icon"]{ color: #f06a42; }
.meet-the-team-2 .card-text div a:last-child,  .meet-the-team-2 .card-text div > span:last-child{ margin-bottom: 0; }
.meet-the-team-2 .card-text div span[class*="icon"] { color: #434a59; font-size: 2.2rem; margin-right: 15px; transition: color 0.3s ease-in-out; }
.meet-the-team-2 [id^="directoryViewProfilesWrapper"]{ display: flex; justify-content: center; flex-wrap: wrap; margin: 0 auto; padding: 15px 0; max-width: 1315px; background: #fff; }
.ce-icon{ display: inline-block; font: normal normal normal 1em/1 'Nucleo2020'; speak: none; text-transform: none; -webkit-font-smoothing: antialiased; -moz-osx-font-smoothing: grayscale; }
.prepend-email{ cursor: pointer; }
.card-text a[href="tel:"], .card-text div span[attr-email=""]{ display: none !important; }
@media (max-width: 1199px){ 
  .meet-the-team-2{ padding-left: 15px; padding-right: 15px; }
}
@media (min-width: 1200px){ 
  .meet-the-team-2 > h3 { text-align: left; padding-left: 10px; } 
}
```