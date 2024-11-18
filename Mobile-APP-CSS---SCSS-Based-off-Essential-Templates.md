The generic version of the CSS or the pre-generated version of the mobile app CSS include the following elements:
- Body Wrapping - Includes 20px of padding for injectContent. Defaults to font-size 10px so that REMs from the Desktop and Mobile versions can be consistent.
- Image width set to 100% max to prevent content breaking.
- Headings 1 through 6. 1 - 3 set to serif, 4 - 6 set to sans-serif. Colors set to #000
- Paragraph, Unordered List, Ordered List, and wrapping for when Headings are nested.
- Buttons and Table Buttons (Primary and Secondary) set to Clubessential Green by default with sans-serif font.
- Accordion set to Clubessential Green with White Text. Has sans-serif font. Content area is #f9f8f8
- Tabstrip set to Clubessential Green with White Text then Offwhite as Selected Background and Green Text. Has sans-serif font. Content area is #f9f8f8.
- Generic Bootstrap Tables (.table, .table-striped)
- Generic Bootstrap Wrappers (.container, .row, .justify-content-start center end, and col 1 through 12)

## Generic App CSS (Clubessential Green Color Scheme)

The Generic App CSS is meant to be used out of the gate and is on the Farm as generic-app.css. Changes to it will be posted directly to the Farm. You can make a modified version of it using the direct link stored on the S3 here:
https://clubessential.s3.us-east-1.amazonaws.com/css/generic-app.css

Otherwise in order to use the generic app styles you will want to go the site in question in sitebuilder and navigate to the Mobile Web tab. Once there in the Site Stylesheet Name you will want to insert generic-app.css. See screen cap below for an example:

![](https://static.clubessential.com/CEFED/_Axis-Website/Templates/screencap.jpg)

You then want to save and reinitialize the site afterwards.

## Custom / Site Specific Styles

For site specific styles we want to do a few things. First make a copy of the SCSS available here:
https://static.clubessential.com/CEFED/_Axis-Website/Templates/site-app.scss

It contains all of the elements of the generic stylesheet but is setup to use the colors and fonts of the essential templates folder layout. You want to put it in the root of your project like below in the example:

![](https://static.clubessential.com/CEFED/_Axis-Website/Templates/screencap2.jpg)

Once in place you will want to rename the file to a specific name tied to your site since its going into a folder with other project files. From the example above something like: nauka-app-2024 would work fine.

You want to process the file through your preprocessor and it should have an output that theoretically should be good to just upload onto the Farm, make sure you check the CSS file itself, however, to confirm the colors and fonts it has pulled work for what you had in mind. Heres an example of the output file:
https://static.clubessential.com/CEFED/_Axis-Website/Templates/ccoflincolin-app-2024.css

No changes were made in the raw .scss file to get the output, it pulled all needed information from the other files associated with the essential templates (variables, typography). 

Once you have the compiled css file you will either want to upload it to the farm under the three mobile folders (a_master/mobile/ -> css, css_Android, css_IOS, -> sites) or to the s3. Recommendation is for the Farm and 3 mobile folders as that seems to be DEVs intended spot for them and the Head portions of the mobile tab have been altered several times to work or not work on the APP.

Example of FTP Folders:

![](https://static.clubessential.com/CEFED/_Axis-Website/Templates/screencap3.jpg)

After you have the styles updated you will want to mimic the Generic Version above and add the styles to the Mobile Web tab either in the Site Stylesheet if you uploaded to the farm or in the head section if you used the S3.

Finally you should just need to confirm the styles. You will want to give it 15 minutes up to an hour depending on when the cycle last ran to push updates to all of the site servers. You can test via setAsMobileIOS=true in the browser on a page intended for the App, but confirming in the App itself will produce better results.