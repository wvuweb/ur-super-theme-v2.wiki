Below are basic instructions to get a site configured, along with creating/configuring a basic home page and back page. It should show you the basic concept of how the Super Theme works. Make sure you have already [requested a site](http://cleanslatecms.wvu.edu/how-to/theme-development/getting-started-guide/request) and let us know you want to use the Super Theme in the comments.

To see all available patterns + configuration options, check out the [demo](https://supertheme.sandbox.wvu.edu) site.

## Configure your site

1. From your Dashboard, go to Settings > Data. Enter the type of masthead and nav you want e.g. ```masthead```, ```nav```. Type in the title you want to appear in your masthead under the Flying WV w/signature in the ```masthead_title``` field. 
2. Give your masthead a color. Leave the ```masthead_color``` field blank to leave it blue, or enter ```gold``` to make it gold.
3. Set the number of levels your navigation drop-down menus should drop down. Set it to 0 to have no dropdowns. In the ```nav_depth``` type in a number corresponding to the number of levels.
4. Set up any default content. These are patterns you want to display at the bottom of your pages _on every page_. Use ```--sitewide``` patterns to do this e.g. ```action-hero--sitewide```. Type the name of the pattern(s) in ```default_content_01``` - ```default_content_03```.
5. Set up your social media links. These will appear in either the ```masthead--social```, ```nav--social```, or ```social-media``` patterns, if you choose to use them. Enter the URL of each respective social media account in the appropriate field e.g. ```facebook_url```.

There are lots of other options. See [here](https://github.com/wvuweb/ur-super-theme-v2/wiki/Site-Wide-Configuration).

## Configure a home page

1. Under Pages, pick your home page e.g. Home and edit the Properties. Click on Custom Data.
2. Insert a pattern in one of the slots. Scroll down to ```slot_01``` and type in the name of a pattern e.g. ```hero```.
3. Repeat step 2 for as many patterns as you want. There are 10 available slots.

## Configure a back page

1. Create a page using the Backpage template.
2. Repeat the same steps outlined above for configuring a home page.
3. Note that ```slot_01``` - ```slot_03``` appear above the main body content, whereas ```slot_04``` - ```slot_10``` will appear below the main body content. If you want to ditch either the back page header or main body content, set ```backpage_header``` and/or ```backpage_main``` to ```false```.

There are lots of other options. See [here](https://github.com/wvuweb/ur-super-theme-v2/wiki/Page-Specific-Configuration).