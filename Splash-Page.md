QUESTIONS:
1. Offering a favicon?
2. Allowing them to use a specific font if they bring it up?
3. Should client have access to edit splash page content? If so:
3a. They will be able to use headings. What should we use for heading styles?
4. Confirm: They will be able to provide us with two colors: 1) a color to be used for buttons and form field input text, and 2) a color to be used for form section headings and footer background.
5. Confirm: We should NOT define a site theme stylesheet in admin console. This way when the full site is built, the FED can define one without worrying about affecting the splash page.



## Overview:


### Admin console setup
The only thing to do in Admin Console is to fill in the following fields in Mobile Web and Other tabs.
### Mobile Web tab
Append in `<head>` above scripts:
```
<!--[FAVICON HTML HERE]-->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Figtree:ital,wght@0,300..900;1,300..900&display=swap" rel="stylesheet">
<link rel="stylesheet" type="text/css" href="https://static.clubessential.com/libs/bs4/css/bootstrap.min.css"/>
<link href="https://clubessential.s3.amazonaws.com/CEFED/_Axis-Website/Sites/SITEFOLDERNAME/css/splashpage.css" rel="stylesheet" type="text/css">
```


Append in `</head>` above scripts:
```
<script src="https://static.clubessential.com/libs/bs4/js/bootstrap.min.js"></script>
```
Append directly above `</body>`:
```
<script src="https://clubessential.s3.amazonaws.com/CEFED/_Axis-Website/Sites/SITEFOLDERNAME/js/splashScripts.js"></script>
```

### Other tab

Head Tag Top:
```
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Figtree:ital,wght@0,300..900;1,300..900&display=swap" rel="stylesheet">
```
Head Tag Bottom:
```
<!--[FAVICON HTML HERE]-->
<script src="https://static.clubessential.com/libs/bs4/js/bootstrap.min.js"></script>
<script>$j('link[href*="_axisGlobal/global.css"]').before('<link rel="stylesheet" type="text/css" href="https://static.clubessential.com/libs/bs4/css/bootstrap.min.css"/>');</script>
<link href="https://clubessential.s3.amazonaws.com/CEFED/_Axis-Website/Sites/SITEFOLDERNAME/css/splashpage.css" rel="stylesheet" type="text/css">
```
Body Tag Bottom:
```
<script src="https://clubessential.s3.amazonaws.com/CEFED/_Axis-Website/Sites/SITEFOLDERNAME/js/splashScripts.js"></script>
```

## SASS Setup
1. Download repository package to your local.
2. Edit `splashpage.scss` file and comment/un-comment the appropriate imports (via `//`) based on the selected components in the design (designer should include this info in the handoff).
3. Set up site folder in Amazon S3 sites directory, and create three subfolders for `css`, `js`, and `images` (probably best to use the images folder just for logos so we can relatively reference background image logos in the css).

## Create Masterpage 
```html
<div class="sitewrap splash-page">
HEADER_DYNAMIC_SECTION_PLUGIN_HERE
CONTENT_AREA_PLUGIN_HERE
FOOTER_DYNAMIC_SECTION_PLUGIN_HERE
</div>

```
