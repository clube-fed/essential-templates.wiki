## Overview:
For the "view all" link, go to the site nav structure in Sitebuilder, then go to Admin > Main Tools > right-click on Articles > View Module. Copy the URL that opens and paste it as your "view all" URL in whichever of the below layouts you use. Then you can add `&tview=2` to the URL if you want it to land on the Archive tab instead of Current Articles.

**Jump to:** [Articles 1](https://github.com/clube-fed/essential-templates-2020/wiki/Articles#articles-1) , [Articles 2](https://github.com/clube-fed/essential-templates-2020/wiki/Articles#articles-2) , [Articles 3](https://github.com/clube-fed/essential-templates-2020/wiki/Articles#articles-3)
***

### Articles 1:
![Articles v1](https://clubessential.s3.us-east-1.amazonaws.com/sites/FED_2020_Essential_Sites/images/githubwiki/articles-1.jpg)

*Version-specific HTML:*
```html
<div class="articles opt1">
<div class="priv-hm-title">Latest News</div>
[ARTICLES PLUGIN HERE]
<a class="view-all-link" href="default.aspx?p=v35ArticleList&ssid=">Archived News</a>
</div>
```
*Articles - **Item HTML**:*
```html
<a href="##ARTICLELINK##" class="article-title">##SUBJECT##</a>
<div class="article-date">Posted ##POSTDATE##</div>
```
[Example](https://www.ceclients.com/sites/FED_2020_Essential_Sites/default.aspx?p=dynamicmodule&pageid=21&ssid=100064&vnf=1)
***

### Articles 2:
![Articles v2](https://clubessential.s3.us-east-1.amazonaws.com/sites/FED_2020_Essential_Sites/images/githubwiki/articles-2.jpg)

*Version-specific HTML:*
```html
<div class="articles opt2">
<div class="priv-hm-title">Latest News &amp; Announcements</div>
<a class="view-all-link" href="default.aspx?p=v35ArticleList&ssid=">News Articles</a>
[ARTICLES PLUGIN HERE]
</div>
```
*Articles - **Item HTML**:*
```html
<a class="article-wrap" href="##ARTICLELINK##">
<div class="article-info">
<div class="article-postdate">Posted ##POSTDATE##</div>
<div class="article-subject">##SUBJECT##</div>
<div class="article-cta"><span class="nc-icon-outline arrows-1_circle-right-37"></span></div>
</div>
</a>
```
[Example](https://www.ceclients.com/sites/FED_2020_Essential_Sites/private-home-option3)
***

### Articles 3:
![Articles v3](https://clubessential.s3.us-east-1.amazonaws.com/sites/FED_2020_Essential_Sites/images/githubwiki/articles-3.jpg)

*Version-specific HTML:*
```html
<div class="articles opt3">
<div class="priv-hm-title">Latest News &amp; Announcements</div>
[ARTICLES PLUGIN HERE]
</div>
```
*Articles - **Item HTML**:*
```html
<a class="article-wrap" href="##ARTICLELINK##">
<div class="article-image">##ARTICLEIMAGE##[INSERT DEFAULT IMAGE HERE]</div>
<div class="article-info">
<div class="article-postdate">Posted ##POSTDATE##</div>
<div class="article-subject">##SUBJECT##</div>
<div class="article-cta"><span class="nc-icon-outline arrows-1_circle-right-37"></span></div>
</div>
</a>
```
[Example](https://www.ceclients.com/sites/FED_2020_Essential_Sites/private-home-option4)
***