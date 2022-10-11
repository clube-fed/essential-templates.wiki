## Overview:


**Jump to:** [Content 1](https://github.com/clube-fed/essential-templates-2020/wiki/Content-Pages#content-1) , [Content 2](https://github.com/clube-fed/essential-templates-2020/wiki/Content-Pages#content-2)
***

### Content 1:
- Two column layout. 
- Script in globalScripts.js will hide the subnav column and center the content column if no subnav items exist. 
- To reverse the order so that the subnav column is on the right, the simplest way is to add a `flex-lg-row-reverse` class to the row div.
  
![Content v1](https://clubessential.s3.us-east-1.amazonaws.com/sites/FED_2020_Essential_Sites/images/githubwiki/v2022/content1.jpg)

*Version-specific Page HTML:*
```html
<div class="banner">
[MINI PAGE PLUGIN HERE]
</div>
<!-- end banner -->
<div class="two-column container">
<div class="row justify-content-center">
<div class="col-lg-9">
[MINI PAGE PLUGIN HERE]
</div>
<div class="col-lg-3 order-lg-first d-none d-lg-block">
[SUBNAV DYNAMIC SECTION PLUGIN HERE]
</div>
</div>
</div>
<!-- end two-column -->
```

[Example](https://summitparkclub.com/default.aspx?p=dynamicmodule&pageid=112&ssid=100357&vnf=1)
***

### Content 2:
![Content v2](https://clubessential.s3.us-east-1.amazonaws.com/sites/FED_2020_Essential_Sites/images/githubwiki/v2022/content2.jpg)

*Version-specific Page HTML:*
```html
<div class="banner">
[MINI PAGE PLUGIN HERE]
</div>
<!-- end banner -->
[SUBNAV DYNAMIC SECTION PLUGIN HERE]
<div class="one-column container">
<div class="row justify-content-center">
<div class="col col-lg-10">
[MINI PAGE PLUGIN HERE]
</div>
</div>
</div>
<!-- end one-column -->
```

[Example](https://summitparkclub.com/default.aspx?p=dynamicmodule&pageid=113&ssid=100358&vnf=1)