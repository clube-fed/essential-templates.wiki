## Overview:
**Desktop Nav:** The desktop nav is triggered by the `navbar-expand-*` class in the `nav` element. For example, all version examples below (except for v4) use `navbar-expand-xl`, which shows the desktop nav menu at 1200px and up. Header version 4 is always a hamburger menu, so no `navbar-expand-*` class is needed since the hamburger is the default state.

**Mobile:** The mobile header should always look the same, regardless of which desktop version they have chosen (per Design Team). For this reason, there is a dedicated `header-mobile.scss` file in the layout folder.

**Resource links:** [Bootstrap 4.3 Navbar](https://getbootstrap.com/docs/4.3/components/navbar/)

**Jump to:** 
|[Header 1](https://github.com/clube-fed/essential-templates-2020/wiki/Headers#header-1)|[Header 1a](https://github.com/clube-fed/essential-templates-2020/wiki/Headers#header-1)|[Header 3](https://github.com/clube-fed/essential-templates-2020/wiki/Headers#header-3)|[Header 5](https://github.com/clube-fed/essential-templates-2020/wiki/Headers#header-5)|
| ------------- | ------------- | ------------- | ------------- |
|[![Header 1](https://static.clubessential.com/sites/FED_2020_Essential_Sites/images/githubwiki/v2022/header-1.jpg)](https://github.com/clube-fed/essential-templates-2020/wiki/Headers#header-1)|[![Header 1a](https://static.clubessential.com/sites/FED_2020_Essential_Sites/images/githubwiki/v2022/header-1a.jpg)](https://github.com/clube-fed/essential-templates-2020/wiki/Headers#header-1)|[![Header 3](https://static.clubessential.com/sites/FED_2020_Essential_Sites/images/githubwiki/v2022/header-3.jpg)](https://github.com/clube-fed/essential-templates-2020/wiki/Headers#header-3)|[![Header 5](https://static.clubessential.com/sites/FED_2020_Essential_Sites/images/githubwiki/v2022/header-5.jpg)](https://github.com/clube-fed/essential-templates-2020/wiki/Headers#header-5)|

Archived: [Header 2](https://github.com/clube-fed/essential-templates-2020/wiki/Headers#header-2---archived) , [Header 4](https://github.com/clube-fed/essential-templates-2020/wiki/Headers#header-4---archived) 
***

### Header 1:
![Header v1](https://static.clubessential.com/sites/FED_2020_Essential_Sites/images/githubwiki/v2022/header-1.jpg)  
![Header v1a](https://static.clubessential.com/sites/FED_2020_Essential_Sites/images/githubwiki/v2022/header-1a.jpg)
* Left-aligned logo
* Right-aligned navigation
* Login/Logout with icon OR button style. In the Login/Logout item's sitebuilder properties, place either  
`nc-icon-glyph ui-1_lock` or `abut` (with Wrap Title box checked) in the Page Title Class field. 

*Version-specific HTML:*
```html
<header class="opt1">
<nav class="navbar navbar-expand-xl hideNav">
<a class="navbar-brand" href="[LINK TO HOME PAGE]"><img src="https://static.clubessential.com/CEFED/_Axis-Website/Sites/SITEFOLDERNAME/images/logo.svg" alt="Club logo"></a>
<button class="navbar-toggler" type="button" data-toggle="collapse" data-target="#navbarSupportedContent" aria-controls="navbarSupportedContent" aria-expanded="false" aria-label="Toggle navigation">
<span class="icon-bar bar-one"></span>
<span class="icon-bar bar-two"></span>
<span class="icon-bar bar-three"></span>
</button>
<div class="collapse navbar-collapse" id="navbarSupportedContent">[MENU PLUGIN HERE]</div>
<!-- end navbar-collapse -->
</nav>
<!-- end navbar -->
</header>
<!-- end header -->
```
[Lock icon Example](https://summitparkclub.com/default.aspx?p=dynamicmodule&pageid=108&ssid=100353&vnf=1)  
[Button style Example](https://summitparkclub.com/default.aspx?p=dynamicmodule&pageid=109&ssid=100354&vnf=1)
***
### Header 2 - Archived:
![Header v2](https://static.clubessential.com/sites/FED_2020_Essential_Sites/images/githubwiki/header-2.jpg)
* Has character separating top nav items.
* Left-aligned logo
* Center-aligned navigation
* Right-aligned login button
* Uses js to copy last child (login/logout) to outside of the navbar-collapse for flex purposes

*Version-specific HTML:*
```html
<header class="opt2">
<nav class="navbar navbar-expand-xl hideNav">
<a class="navbar-brand" href="[LINK TO HOME PAGE]"><img src="https://static.clubessential.com/CEFED/_Axis-Website/Sites/SITEFOLDERNAME/images/logo.svg" alt="Club logo"></a>
<button class="navbar-toggler" type="button" data-toggle="collapse" data-target="#navbarSupportedContent" aria-controls="navbarSupportedContent" aria-expanded="false" aria-label="Toggle navigation">
<span class="icon-bar bar-one"></span>
<span class="icon-bar bar-two"></span>
<span class="icon-bar bar-three"></span>
</button>
<div class="collapse navbar-collapse" id="navbarSupportedContent">[MENU PLUGIN HERE]</div>
<!-- end navbar-collapse -->
</nav>
<!-- end navbar -->
</header>
<!-- end header -->
```
*Version-specific JS:*
```javascript
// Copy last top nav item link to navbar for flex purposes
$j('header.opt2').each(function(){
    $j('.navbar-nav > li:last-child > .nav-link', this).clone().removeClass('.nav-link').addClass('abut-secondary log-link').appendTo('.navbar');
    $j('a.log-link', this).text('Login');
    $j('a.log-link', this).wrap( "<div class='nav-log-wrap'></div>" );
});
```
[Example](https://www.summitparkclub.com/default.aspx?p=dynamicmodule&pageid=11&ssid=100054&vnf=1)
***
### Header 3:
![Header v3](https://static.clubessential.com/sites/FED_2020_Essential_Sites/images/githubwiki/v2022/header-3.jpg)
* Has character separating top nav items.
* Left-aligned logo
* Right-aligned navigation
* Right-aligned login with icon
* Has semitransparent background
* Has dedicated white logo for desktop, since mobile will be dark logo on white background.

*Version-specific HTML:*
```html
<header class="opt3">
<nav class="navbar navbar-expand-xl hideNav">
<a class="navbar-brand" href="[LINK TO HOME PAGE]"><img src="https://static.clubessential.com/CEFED/_Axis-Website/Sites/SITEFOLDERNAME/images/logo.svg" alt="Club logo"></a>
<button class="navbar-toggler" type="button" data-toggle="collapse" data-target="#navbarSupportedContent" aria-controls="navbarSupportedContent" aria-expanded="false" aria-label="Toggle navigation">
<span class="icon-bar bar-one"></span>
<span class="icon-bar bar-two"></span>
<span class="icon-bar bar-three"></span>
</button>
<div class="collapse navbar-collapse" id="navbarSupportedContent">[MENU PLUGIN HERE]</div>
<!-- end navbar-collapse -->
</nav>
<!-- end navbar -->
</header>
<!-- end header -->
```
[Example](https://summitparkclub.com/default.aspx?p=dynamicmodule&pageid=110&ssid=100355&vnf=1)
***
### Header 4 - Archived:
![Header v4](https://static.clubessential.com/sites/FED_2020_Essential_Sites/images/githubwiki/header-4.jpg)
* Left-aligned hamburger menu (menu will flyout to display options)
* Center-aligned logo
* Right-aligned member login with icon

*Version-specific HTML:*
```html
<header class="opt4">
<nav class="navbar hideNav">
<a class="navbar-brand" href="[LINK TO HOME PAGE]"><img src="https://static.clubessential.com/CEFED/_Axis-Website/Sites/SITEFOLDERNAME/images/logo.svg" alt="Club logo"></a>
<button class="navbar-toggler" type="button" data-toggle="collapse" data-target="#navbarSupportedContent" aria-controls="navbarSupportedContent" aria-expanded="false" aria-label="Toggle navigation">
<span class="icon-bar bar-one"></span>
<span class="icon-bar bar-two"></span>
<span class="icon-bar bar-three"></span>
<span class="menu-label">Menu</span>
</button>
<div class="collapse navbar-collapse" id="navbarSupportedContent">[MENU PLUGIN HERE]</div>
<!-- end navbar-collapse -->
</nav>
<!-- end navbar -->
</header>
<!-- end header -->
```
*Version-specific js:*
```javascript
$j('header.opt4').each(function(){
    $j('.navbar-nav > li:last-child > .nav-link', this).clone().removeClass('.nav-link').addClass('log-link').appendTo('.navbar');    
    $j('a.log-link', this).text('Login');
    $j('a.log-link', this).wrap( "<div class='nav-log-wrap'></div>" );
    $j('a.log-link', this).prepend( "<span class='nc-icon-outline ui-1_lock'></span>" );
});
```
[Example](https://www.ceclients.com/sites/FED_2020_Essential_Sites/default.aspx?p=dynamicmodule&pageid=13&ssid=100056&vnf=1)
***
### Header 5: 
![Header v5](https://static.clubessential.com/sites/FED_2020_Essential_Sites/images/githubwiki/v2022/header-5.jpg)
* Split nav
* In sitebuilder, create separate folders for left-side nav items and right-side nav items.
* Logo is always centered on page.
* Has dedicated white logo for desktop, since mobile will be dark logo on white background.

*Version-specific HTML:*
```html
<header class="opt5">
<nav class="navbar navbar-expand-xl hideNav">
<a class="navbar-brand" tabindex="-1" href="[LINK TO HOME PAGE]"><img src="https://static.clubessential.com/CEFED/_Axis-Website/Sites/SITEFOLDERNAME/images/logo.svg" alt="Club logo"></a>
<button class="navbar-toggler" type="button" data-toggle="collapse" data-target="#navbarSupportedContent" aria-controls="navbarSupportedContent" aria-expanded="false" aria-label="Toggle navigation">
<span class="icon-bar bar-one"></span>
<span class="icon-bar bar-two"></span>
<span class="icon-bar bar-three"></span>
</button>
<div class="collapse navbar-collapse" id="navbarSupportedContent">
<div class="left-menu">[LEFT SIDE MENU PLUGIN HERE]</div>
<div class="logo-container"><a href="[LINK TO HOME PAGE]"><img src="https://static.clubessential.com/CEFED/_Axis-Website/Sites/SITEFOLDERNAME/images/logo_emblem.svg" alt="Club logo"></a></div>
<div class="right-menu">[RIGHT SIDE MENU PLUGIN HERE]</div>
</div>
<!-- end navbar-collapse -->
</nav>
<!-- end navbar -->
</header>
<!-- end header -->
```
[Example](https://summitparkclub.com/default.aspx?p=dynamicmodule&pageid=111&ssid=100356&vnf=1)
***
### Header Utility Bar: 
![Header Utility Bar](https://static.clubessential.com/sites/FED_2020_Essential_Sites/images/githubwiki/header-utility-bar.jpg)
* The utility bar can be placed above any header version (per Design Team).
* Utility bar will sit below the header on mobile, by giving it a flex order of 1.

*Place the HTML immediately inside the `header`, directly above the `nav` element:*
```html
<div class="header-utility-bar">
<div class="welcome">Welcome back, ##MEMNAME##!</div>
<div class="quick-links opt4">[UTILITY MENU PLUGIN HERE]</div>
</div>
```
[Example](https://www.summitparkclub.com/default.aspx?p=dynamicmodule&pageid=23&ssid=100066&vnf=1)
***