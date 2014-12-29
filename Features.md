[Installation](https://github.com/jamesmehorter/device-theme-switcher/#installation) | [Features](https://github.com/jamesmehorter/device-theme-switcher/wiki/Features) | [Screenshots](https://github.com/jamesmehorter/device-theme-switcher/wiki/#Screenshots) | [FAQ](https://github.com/jamesmehorter/device-theme-switcher/wiki/#FAQ) | [Changelog](https://github.com/jamesmehorter/device-theme-switcher/wiki/#Changelog) | [Credits](https://github.com/jamesmehorter/device-theme-switcher/#credits)

#### URL Switching - __NEW__ *in Version 2.0!*

Your device themes can be easily accessed to 'test' and see what other devices see.

    www.mywebsite.com/?theme=handheld
    www.mywebsite.com/?theme=tablet
    www.mywebsite.com/?theme=low_support
    www.mywebsite.com/?theme=active

#### Template Tags, Shortcodes, and Widgets - __NEW__ *in Version 2.0!*

Template Tags, Shortcodes, and Widgets all output a simple HTML anchor tag which links to the mobile/active theme for the website by using URL Switching (See Above).

Template tags can be used in any theme or plugin file.

    //Display a link to 'View Full Website'
    <?php link_to_full_website($link_text = "View Full Website", $css_classes = array(), $echo = true) ?>

    //Display a link to 'Return to Mobile Website'
    <?php link_back_to_device($link_text = "Return to Mobile Website", $css_classes = array(), $echo = true) ?>

Shortcodes can be used in the content of any post, page, or custom-post-type.

    [link_to_full_website link_text="View Full Website" css_classes="blue-text, alignleft"]

    [link_back_to_device link_text="Return to Mobile Website" css_classes="red-text, alignright"]

The anchor tags that output both have a CSS class: 'dts-link'. The 'View Full Website' anchor tag also has a class of 'to-full-website' and the 'Return to the Mobile Website' link has an additional class of 'back-to-mobile'. This CSS can be used anywhere in your theme or style.css file.

Link Styling Example (For Tempalte Tags, Widgets, or Shortcodes):

    <style type="text/css">
        .dts-link {
            font-size: 1.5em ;
        }
            .dts-link.to-full-website {
                color: red ;
            }
            .dts-link.back-to-mobile {
                color: blue ;
            }
    </style>

#### DTS Class - __NEW__ *in Version 2.0!*

The DTS Class contains all the current device theme switcher settings and the current user device. You can access the DTS Class anywhere in themes. This could be helpful if for instance, you want one theme to power all devices and are willing to write your own code logic with conditionals and such.

    <?php
        //Access the device theme switcher object anywhere in your theme or plugin
        global $dts

        //See what's in there..
        print_r($dts) ;

        DTS_Switcher Object
        (
            [handheld_theme] => Array
                (
                    [name] => Responsive
                    [template] => responsive
                    [stylesheet] => responsive
                )
            [tablet_theme] => Array
                (
                    [name] => Twenty Twelve
                    [template] => twentytwelve
                    [stylesheet] => twentytwelve
                )
            [low_support_theme] => Array
                (
                    [name] => WordPress Default
                    [template] => default
                    [stylesheet] => default
                )
            [active_theme] => Array
                (
                    [name] => Responsive
                    [template] => responsive
                    [stylesheet] => responsive
                )
            [device] => active (Possible values: active, handheld, tablet, and low_support)
            [theme_override] => tablet (I was given the active theme [I'm on a computer] and I used a url parameter [site.com?theme=tablet] to view the tablet theme)
        )

        //use it..
        if ($dts->device == 'tablet') do_something() ;
    ?>