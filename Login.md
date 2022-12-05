## Overview:

**Jump to:**
|[Login 1](https://github.com/clube-fed/essential-templates-2020/wiki/Login#login-1)|[Login 2](https://github.com/clube-fed/essential-templates-2020/wiki/Login#login-2)|[Login 3](https://github.com/clube-fed/essential-templates-2020/wiki/Login#login-3)|
| ------------- | ------------- | ------------- |
|[![Login v1](https://static.clubessential.com/sites/FED_2020_Essential_Sites/images/githubwiki/v2022/login-1.jpg)](https://github.com/clube-fed/essential-templates-2020/wiki/Login#login-1)|[![Login v2](https://static.clubessential.com/sites/FED_2020_Essential_Sites/images/githubwiki/v2022/login-2.jpg)](https://github.com/clube-fed/essential-templates-2020/wiki/Login#login-2)|[![Login v3](https://static.clubessential.com/sites/FED_2020_Essential_Sites/images/githubwiki/v2022/login-3.jpg)](https://github.com/clube-fed/essential-templates-2020/wiki/Login#login-3)|

***

### Login 1:
![Login v1](https://static.clubessential.com/sites/FED_2020_Essential_Sites/images/githubwiki/v2022/login-1.jpg)

*Version-specific HTML:*
```html
<div id="login-bg" class="login opt1">
<div class="login-bg-img">[MINIPAGE PLUGIN HERE]</div>
<div class="login-wrap">
<div class="login-logo"><a href="HOMEPAGEURL"><img src="https://static.clubessential.com/CEFED/_Axis-Website/Sites/SiteSpecificFolder/images/logo_vert.svg" border="0" alt="Club logo"></a></div>
<div class="login-instruct">[MINIPAGE PLUGIN HERE]</div>
<div class="login-inputs">[LOGIN PLUGIN HERE]</div>
</div>
</div>
```
*Login Plugin - **Login View** HTML:*
```html
<div id="login_error">##ERRORMESSAGE##</div>
<div class="login-inputs_fields" id="username">Username:</div>
<div class="login-inputs_box" id="un_box">##USERNAMETEXTBOX##</div>
<div class="login-inputs_fields" id="password">Password:</div>
<div class="login-inputs_box" id="pw_box">##PASSWORDTEXTBOX##</div>
<div class="login-inputs_link">##LOGINLINK##</div>
<div class="login-inputs_cookie">##COOKIEMSG##</div>
<div class="login-inputs_forgotPassword">##FORGOTPASSWORD##</div>
```
*Login Plugin - **Logged In View** HTML:*
```html
<div class="logged-in">
<div>You are logged in as:</div>
<div><strong>##MEMNAME##</strong><br>
##LOGOUT##</div>
<div class="login-inputs_link">##REENTERSITE##</div>
</div>
```
[Example](https://summitparkclub.com/default.aspx?p=dynamicmodule&pageid=114&ssid=100359&vnf=1)
***
### Login 2:
![Login v2](https://static.clubessential.com/sites/FED_2020_Essential_Sites/images/githubwiki/v2022/login-2.jpg)

*Version-specific HTML:*
```html
<div id="login-bg" class="login opt2">
<div class="login-left">
<div class="login-wrap">
<div class="login-logo"><a href="HOMEPAGEURL"><img src="https://static.clubessential.com/CEFED/_Axis-Website/Sites/SiteSpecificFolder/images/logo_vert.svg" border="0" alt="Club logo"></a></div>
<div class="login-instruct">[MINIPAGE PLUGIN HERE]</div>
<div class="login-inputs">[LOGIN PLUGIN HERE]</div>
</div>
</div>
<div class="login-right">
<div class="login-bg-img">[MINIPAGE PLUGIN HERE]</div>
</div>
</div>
```
*Login Plugin - **Login View** HTML:*
```html
<div id="login_error">##ERRORMESSAGE##</div>
<div class="login-inputs_fields" id="username">Username:</div>
<div class="login-inputs_box" id="un_box">##USERNAMETEXTBOX##</div>
<div class="login-inputs_fields" id="password">Password:</div>
<div class="login-inputs_box" id="pw_box">##PASSWORDTEXTBOX##</div>
<div class="login-inputs_link">##LOGINLINK##</div>
<div class="login-inputs_cookie">##COOKIEMSG##</div>
<div class="login-inputs_forgotPassword">##FORGOTPASSWORD##</div>
```
*Login Plugin - **Logged In View** HTML:*
```html
<div class="logged-in">
<div>You are logged in as:</div>
<div><strong>##MEMNAME##</strong><br>
##LOGOUT##</div>
<div class="login-inputs_link">##REENTERSITE##</div>
</div>
```
[Example](https://summitparkclub.com/default.aspx?p=dynamicmodule&pageid=115&ssid=100360&vnf=1)
***
### Login 3:
![Login v3](https://static.clubessential.com/sites/FED_2020_Essential_Sites/images/githubwiki/v2022/login-3.jpg)

*Version-specific HTML:*

**Note:** To position the login on the **right** side of the page instead of the left, change the `justify-content-lg-start` class to `justify-content-lg-end`.
```html
<div id="login-bg" class="login opt3 justify-content-lg-start">
<div class="login-left">
<div class="login-wrap">
<div class="login-logo"><a href="HOMEPAGEURL"><img src="https://static.clubessential.com/CEFED/_Axis-Website/Sites/SiteSpecificFolder/images/login_logo_white.png" border="0" alt="Club logo"></a></div>
<div class="login-instruct">[MINIPAGE PLUGIN HERE]</div>
<div class="login-inputs">[LOGIN PLUGIN HERE]</div>
</div>
</div>
<div class="login-right">
<div class="login-bg-img">[MINIPAGE PLUGIN HERE]</div>
</div>
</div>
```
*Login Plugin - **Login View** HTML:*
```html
<div id="login_error">##ERRORMESSAGE##</div>
<div class="login-inputs_fields" id="username">Username:</div>
<div class="login-inputs_box" id="un_box">##USERNAMETEXTBOX##</div>
<div class="login-inputs_fields" id="password">Password:</div>
<div class="login-inputs_box" id="pw_box">##PASSWORDTEXTBOX##</div>
<div class="login-inputs_link">##LOGINLINK##</div>
<div class="login-inputs_cookie">##COOKIEMSG##</div>
<div class="login-inputs_forgotPassword">##FORGOTPASSWORD##</div>
```
*Login Plugin - **Logged In View** HTML:*
```html
<div class="logged-in">
<div>You are logged in as:</div>
<div><strong>##MEMNAME##</strong><br>
##LOGOUT##</div>
<div class="login-inputs_link">##REENTERSITE##</div>
</div>
```
[Example](https://summitparkclub.com/default.aspx?p=dynamicmodule&pageid=116&ssid=100361&vnf=1)
***