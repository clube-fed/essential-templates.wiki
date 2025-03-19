The following goes in the Sitewide Scripts dynamic section (typically the last dynamic section on each masterpage).

```html
<div class="global-scripts minimized scriptA##ADMINLEVEL##" aria-hidden="true" data-nosnippet>
<div class="global-scripts-head">
Site Scripts
<div class="global-scripts-toggle">
<div class="toggle-1"></div>
<div class="toggle-2"></div>
</div>
</div>
<div class="hide-toggle">
Hide Click to Edits:<input type="checkbox" id="toggle-edits" name="toggle-edits" aria-label="toggle scripts" aria-hidden="true">
</div>
<div class="fed-scripts">
<span>FED Scripts</span>&nbsp;
[OBJECT PLUGIN HERE]
</div>
<div class="content-scripts">
<span>CWS &amp; Content Load</span>&nbsp;
[OBJECT PLUGIN HERE]
</div>
</div>
```
