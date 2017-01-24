* _Version 3.0.2 - Released 01/23/2017_
    * IMPROVEMENT - Add Cloudfront Header Support - [Thanks Dan B!](https://github.com/jamesmehorter/device-theme-switcher/pull/15)

* _Version 3.0.1 - Released 11/27/2015_
    * IMPROVEMENT - Minor improvements to the link-building code
    * Documentation revisions and relocated some items to our Github Wiki
    
* _Version 3.0.0 - Released 10/23/2015_
    * New banner and icon! :) 
    * FIX - Corrected an issue with the plugin update code which caused some user's to not receive the complete update routine
    * FIX - Added rel="nofollow" to the device switcher <a> links which the plugin creates. [Thanks ljmac for this!](https://wordpress.org/support/topic/please-make-theme-switcher-link-no-follow?replies=2)
    * FIX - Corrected a PHP recursion found by [Jonathan McLean](https://github.com/jmclean)
    * FIX - Updated widget classes per WP_Widget deprecated use PHP notice
    * IMPROVEMENT - Rewrote several aspects of the plugin to improve testability, which ultimately improve the codebase architecture and readability 
    * IMPROVEMENT - Updated to the latest [MobileESP version](https://github.com/ahand/mobileesp)
    * IMPROVEMENT - Introduced initial phpunit tests for the plugin
    * IMPROVEMENT - Moved the massive Github readme into sections in a new Github wiki
    * IMPROVEMENT - Implemented Travis on-the-fly testing integration for Github
    * IMPROVEMENT - Implemented Grunt for SASS & JS complilation, and automated *.pot file creation for translators.

* _Version 2.9.2 - Released 12/19/2014_
    * HOTFIX - Completely removed the use of a singleton base class. It just doesn't work for PHP <= 5.2 which we must support.

* _Version 2.9.1 - Released 12/18/2014_
    * HOTFIX - Removed use of Late Static Binding which is a PHP 5.3 feature, though WordPress supports back to PHP 5.2.4. Thank you Craig S. for pointing this out!

* _Version 2.9.0 - Released 12/18/2014_
    * IMPROVRMENT - Rewrites/Modifications throughout the plugin code to improve overall stability, maintainability, and adherence to WordPress Coding Standards.
    * IMPROVEMENT - Rewrote the updating routine to be far more stable, logical, and to allow 3 digit version numbers (ex: 2.9.0).
    * IMPROVEMENT - Added initial .pot for i18n. Users can now provide translations via .po files by using the .pot.
    * FIX - Corrected an issue reported by QStudio (https://wordpress.org/support/topic/small-bug-in-28?replies=2#post-6238900) whereby the plugin update routine would fail and run on each page load. Ouch.

* _Version 2.8 - Released 5/18/2014_
    * FIX - Removed an empty space (whitespace) preceding <?php which caused numerous issues for people by PHP throwing PHP Warning: Cannot modify header information - headers already sent by (output started at /my-home/wp-content/plugins/device-theme-switcher/inc/class.switcher.php:1) in /my-home/wp-content/plugins/device-theme-switcher/inc/class.switcher.php on line 176 -- thanks @jontroth

* _Version 2.7 - Released 05/11/2014_
    * IMPROVEMENT - Ensure the ?theme= GET variables added to each link via DTS_Switcher::build_html_link() preserve the existing GET variables already in place.
    * FIX - An issue where the DTS Widgets would produce a PHP Warning

* _Version 2.6 - Released 05/8/2014_
    * FIX - An issue where the 2.4php update script wouldn't load properly on some setups

* _Version 2.5 - Released 05/7/2014_
    * FIX - An issue where dts_cookie_name would not be set properly on update

* _Version 2.4 - Released 05/7/2014_
    * IMPROVEMENT - Replaced the use of PHP Sessions with Cookies (This is gonna fix a lot of past issues!)
    * IMPROVEMENT - Refactored all plugin code to contain proper Docblock commenting and be more legible
    * FIX - Corrected an issue where X UA Device fallback was handheld, not active. Thanks @Dachande663!
    * FIX - Corrected an issue where DTS_Switcher would not execute during an ajax request to admin_ajax. Thanks Ray @ qStudio!
    * REMOVAL - Removed the Dashboard Right Now DTS Output, it wasn't that cool to begin with..

* _Version 2.3 - Released 09/16/2013_
    * FIX - Corrected an issue which caused a PHP error to be thrown under odd conditions. Thanks Davis Wuolle!

* _Version 2.2 - Released 08/28/2012_
    * FIX - Corrected an issue which caused folks running WordPress Version Pre 3.4 to not see themes in the admin theme select lists. Thanks jstroem for 346b5ec (https://github.com/jstroem/device-theme-switcher/commit/346b5ec1582539b621ef4583153a7dbc6c9423b9)

* _Version 2.1 - Released 08/26/2013_
    * FIX - Corrected an issue (http://wordpress.org/support/topic/version-20-compatibilities-problems-with-jonradio-multiple-themes) where plugins which modify pre_option_template or pre_option_stylesheet would be overridden by Device Theme Switcher. Thanks EmuZone for pointing this out!
    * FIX - Corrected an issue with the Admin Dashboard 'Right Now' to properly display the active device themes.

* _Version 2.0 - Released 08/24/2013_
    * Complete code rewrites to improve overall performance, redundancy, and improve extensibility.
    * NEW - DTS Class access for use in themes; obtain info on the current user's device and saved dts settings. Examples in the FAQ.
    * NEW - URL Switching - Easily check what other devices see. Examples in the FAQ.
    * NEW - Session Timeout, so users who visit the 'Desktop' theme are bumped back to their device theme after 15 minutes
    * NEW - Optional Settings section in the WordPress admin in Appearance > Device Themes Allows users to override the session timeout. Also moved the low-support theme setting to this section. This new section also a
    * NEW - Help & Support section in the WordPress admin in Appearance > Device Themes
    * Included the latest version of MobileESP ~ Thanks Anthony!!

* _Version 1.9_
    * Note: DTS Version 1.9 was not released to the public
    * NEW - Made the Admin UI more presentable and WordPressy
    * FIX - Included a pull request from Tim Broder (https://github.com/broderboy) which adds support for Varnish Device Detect (https://github.com/varnish/varnish-devicedetect). Thanks Tim!!

* _Version 1.8_
    * Updated the Kindle detection for a wider range of support

* _Version 1.7_
    * Updated the plugin to provide backwards compatible support for WordPress < v3.4 (Pre the new Themes API)
    * Added a 3rd theme selection option for older/non-compliant devices, so theme authors can also supply a text-only version to those devices if they like.
    * Revised some language in the plugin readme file

* _Version 1.6_
    * Updated the plugin to use the new Theme API within WordPress 3.4
    * Updated MobileESP Library to the latest verion (April 23, 2012) which adds support for BlackBerry Curve Touch, e-Ink Kindle, and Kindle Fire in Silk mode. And fixed many other bugs.
    * Updated the Device Theme Switcher widgets so they only display to the devices they should, e.g. The 'View Full Website' widget will only display in the handheld theme.
    * Revised readme language and added a WordPress Plugin Repository banner graphic.

* _Version 1.5_
    * Modified the way themes are deliveried so the process is more stable for users with odd WordPress setups, by detecting where their theme folders are located instead of assuming wp-content/themes

* _Version 1.4_
    * Updated to the latest version of the MobileESP library which now detects some newer phones like the BlackBerry Bold Touch (9900 and 9930)

* _Version 1.3_
    * Changed the admin page to submit to admin_url() for those who have changed /wp-admin/
    * Added a warning suppresor to session_start() in case another plugin has already called it
    * Updated language in the WordPress readme file

* _Version 1.2_
	* Added the handheld and tablet theme choices to the WordPress Dashboard Right Now panel
	* Update both GitHub and WordPress readme files to be better styled and versed
	* Added two wigets for users to put in their themes
	* Coding and efficiency improvements
* _Version 1.1_
	* Bug fixes
    * Efficiency improvements
* _Version 1.0_
	* First Public Stable Release
