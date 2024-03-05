## Overview:


**Jump to:** [Public Home](https://github.com/clube-fed/essential-templates-2020/wiki/Masterpages#public-home) , [Public Content](https://github.com/clube-fed/essential-templates-2020/wiki/Masterpages#public-content) , [Private Home](https://github.com/clube-fed/essential-templates-2020/wiki/Masterpages#private-home) , [Private Content](https://github.com/clube-fed/essential-templates-2020/wiki/Masterpages#private-content) , [Modules](https://github.com/clube-fed/essential-templates-2020/wiki/Masterpages#modules) , [Member Login](https://github.com/clube-fed/essential-templates-2020/wiki/Masterpages#member-login)
***

If the site is meant for ADA the script below in the object plugin will shift the skip-main to the proper position:
```html
$j('div.skip-main').insertBefore('body > form');
```
### Public Home:

```html
<div role="region" aria-label="Skip to main content" class="skip-main"><a href="#main" class="skip-main" tabindex="1">Skip to main content</a></div>
<div class="sitewrap public home">
PUBLIC_HEADER_DYNAMIC_SECTION_PLUGIN_HERE
CONTENT_AREA_PLUGIN_HERE
PUBLIC_FOOTER_DYNAMIC_SECTION_PLUGIN_HERE
</div>
SCRIPTS_DYNAMIC_SECTION_PLUGIN_HERE
```
***
### Public Content:

```html
<div role="region" aria-label="Skip to main content" class="skip-main"><a href="#main" class="skip-main" tabindex="1">Skip to main content</a></div>
<div class="sitewrap public content">
PUBLIC_HEADER_DYNAMIC_SECTION_PLUGIN_HERE
CONTENT_AREA_PLUGIN_HERE
PUBLIC_FOOTER_DYNAMIC_SECTION_PLUGIN_HERE
</div>
SCRIPTS_DYNAMIC_SECTION_PLUGIN_HERE
```
***
### Private Home:

```html
<div role="region" aria-label="Skip to main content" class="skip-main"><a href="#main" class="skip-main" tabindex="1">Skip to main content</a></div>
<div class="sitewrap private home">
PRIVATE_HEADER_DYNAMIC_SECTION_PLUGIN_HERE
CONTENT_AREA_PLUGIN_HERE
PRIVATE_FOOTER_DYNAMIC_SECTION_PLUGIN_HERE
</div>
SCRIPTS_DYNAMIC_SECTION_PLUGIN_HERE
```
***
### Private Content:

```html
<div role="region" aria-label="Skip to main content" class="skip-main"><a href="#main" class="skip-main" tabindex="1">Skip to main content</a></div>
<div class="sitewrap private content">
PRIVATE_HEADER_DYNAMIC_SECTION_PLUGIN_HERE
CONTENT_AREA_PLUGIN_HERE
PRIVATE_FOOTER_DYNAMIC_SECTION_PLUGIN_HERE
</div>
SCRIPTS_DYNAMIC_SECTION_PLUGIN_HERE
```
***
### Modules:

```html
<div role="region" aria-label="Skip to main content" class="skip-main"><a href="#main" class="skip-main" tabindex="1">Skip to main content</a></div>
<div class="modulewrap private">
PRIVATE_HEADER_DYNAMIC_SECTION_PLUGIN_HERE
<div class="container" id="main">
<div id="content">
CONTENT_AREA_PLUGIN_HERE
</div>
</div>
PRIVATE_FOOTER_DYNAMIC_SECTION_PLUGIN_HERE
</div>
SCRIPTS_DYNAMIC_SECTION_PLUGIN_HERE
```
***
### Member Login:

```html
<div class="sitewrap private login">
CONTENT_AREA_PLUGIN_HERE
</div>
SCRIPTS_DYNAMIC_SECTION_PLUGIN_HERE
```
***