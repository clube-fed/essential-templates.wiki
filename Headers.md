## Overview:
The mobile menu is triggered by the `navbar-expand-*` class in the `nav` element. For example, all version examples below (except for v4) use `navbar-expand-xl`, which shows the hamburger menu at 1199px and down. Header version 4 is always a hamburger menu, so no `navbar-expand-*` class is needed.

Resource links: [Bootstrap 4.3 Navbar](https://getbootstrap.com/docs/4.3/components/navbar/)
***

### Header 1:
![Header v1](https://clubessential.s3.us-east-1.amazonaws.com/sites/FED_2020_Essential_Sites/images/githubwiki/header-1.jpg)
* Has character separating top nav items.
*Version-specific HTML:*
```html
<header class="opt1">
<nav class="navbar navbar-expand-xl hideNav">
<a class="navbar-brand" href="[LINK TO HOME PAGE]"><img src="https://www.ceclients.com/sites/SITEFOLDERNAME/images/logo.svg" alt="Club logo"></a>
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
***
### Header 2:
![Header v2](https://clubessential.s3.us-east-1.amazonaws.com/sites/FED_2020_Essential_Sites/images/githubwiki/header-2.jpg)

*Version-specific HTML:*
```html
<header class="opt2">
<nav class="navbar navbar-expand-xl hideNav">
<a class="navbar-brand" href="[LINK TO HOME PAGE]"><img src="https://www.ceclients.com/sites/SITEFOLDERNAME/images/logo.svg" alt="Club logo"></a>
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
***
### Header 3:
![Header v3](https://clubessential.s3.us-east-1.amazonaws.com/sites/FED_2020_Essential_Sites/images/githubwiki/header-3.jpg)

*Version-specific HTML:*
```html
<header class="opt3">
<nav class="navbar navbar-expand-xl hideNav">
<a class="navbar-brand" href="[LINK TO HOME PAGE]"><img src="https://www.ceclients.com/sites/SITEFOLDERNAME/images/logo.svg" alt="Club logo"></a>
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
***
### Header 4:
![Header v4](https://clubessential.s3.us-east-1.amazonaws.com/sites/FED_2020_Essential_Sites/images/githubwiki/header-4.jpg)

*Version-specific HTML:*
```html
<header class="opt4">
<nav class="navbar hideNav">
<a class="navbar-brand" href="[LINK TO HOME PAGE]"><img src="https://www.ceclients.com/sites/SITEFOLDERNAME/images/logo.svg" alt="Club logo"></a>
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
***
### Header 5: 
![Header v5](https://clubessential.s3.us-east-1.amazonaws.com/sites/FED_2020_Essential_Sites/images/githubwiki/header-5.jpg)
* Split nav
* Logo is always centered on page.
* In sitebuilder, create separate folders for left-side nav items and right-side nav items.

*Version-specific HTML:*
```html
<header class="opt5">
<nav class="navbar navbar-expand-xl hideNav">
<a class="navbar-brand" tabindex="-1" href="[LINK TO HOME PAGE]"><img src="https://www.ceclients.com/sites/SITEFOLDERNAME/images/logo.svg" alt="Club logo"></a>
<button class="navbar-toggler" type="button" data-toggle="collapse" data-target="#navbarSupportedContent" aria-controls="navbarSupportedContent" aria-expanded="false" aria-label="Toggle navigation">
<span class="icon-bar bar-one"></span>
<span class="icon-bar bar-two"></span>
<span class="icon-bar bar-three"></span>
</button>
<div class="collapse navbar-collapse" id="navbarSupportedContent">
<div class="left-menu">[LEFT SIDE MENU PLUGIN HERE]</div>
<div class="logo-container"><a href="[LINK TO HOME PAGE]"><img src="https://www.ceclients.com/sites/SITEFOLDERNAME/images/logo_emblem.svg" alt="Club logo"></a></div>
<div class="right-menu">[RIGHT SIDE MENU PLUGIN HERE]</div>
</div>
<!-- end navbar-collapse -->
</nav>
<!-- end navbar -->
</header>
<!-- end header -->
```