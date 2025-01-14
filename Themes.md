Card theme variables and functionality index.

* [Theme Variables](#theme-variables)  
  * [Card Footer Area](#theme-variables---card-footer-area)  
  * [Media Browser Sections](#theme-variables---media-browser-sections)  
  * [Player](#theme-variables---player)  

* [Theme Additions](#theme-additions)  
  * [macOS](#theme---macos)


## Theme Variables

The following variables are available for theming the card via Home Assistant theme files.

Some of the variables have an equivalent [Card Configuration Option](./Configuration-Options) that can be specified in the card configuration editor.  For these variables, the equivalent card configuration option name is listed in brackets next to the theming variable name (e.g. `[configurationOptionName]`).  The card configuration option value (if specified) will override the theme file variable value.  

Please refer to the [Card Configuration Options](./Configuration-Options) wiki document for more information about card configuration.


### Theme Variables - Card Footer Area

* `spc-card-footer-background-color`  
  Card footer area background color; default value is vibrant color, which is set based upon cover art colors.

* `spc-card-footer-background-image`  
  Card footer area background image; default value is a gradient, which provides good contrast.

* `spc-card-footer-color`  
  Card footer icon foreground color; default value is `inherit`, which is card foreground color value.

### Theme Variables - Media Browser Sections

* `--spc-media-browser-section-title-font-size` [`mediaBrowserSectionTitleFontSize`]  
  Media Browser section title text font-size (default `1.0rem`).
  
* `--spc-media-browser-section-subtitle-font-size` [`mediaBrowserSectionSubTitleFontSize`]  
  Sub-title text font-size for media browser items (default `0.85rem`).

* `spc-medialist-items-color`  
  Media list item title and sub-title text color; default value is `white`.

* `spc-medialist-items-title-font-size` [`medialistItemsTitleFontSize`]  
  Title text font-size for media browser items (default `0.8rem`).
  
* `spc-medialist-items-subtitle-font-size` [`medialistItemsSubTitleFontSize`]  
  Sub-title text font-size for media browser items (default `0.8rem`).


### Theme Variables - Player

* `spc-player-background-size`  
  Size of the player background image; default value is `100% 100%`.

  This value is overridden by configuration option [`playerBackgroundImageSize`](./Configuration-Options#playerbackgroundimagesize).


## Theme Additions
The following are provided for popular user-defined themes.  Just add the contents to the appropriate theme file in the Home Assistant confguration `themes` folder.

- [macOS](#theme---macos)


### Theme - macOS
```
# Theme based on the macOS light and dark mode UI
# Creator: Juan - @juanmtech
# Website: https://www.juanmtech.com
# YouTube Channel: https://youtube.com/juanmtech

  modes:
    light:
      # -------------------------------------------------------------------------------
      # SpotifyPlus Card theme customizations (light).
      # -------------------------------------------------------------------------------
      # Card Footer:
      # comment out the following to use vibrant auto-generated background color:
      #spc-card-footer-background-color: var(--card-background-color)
      #spc-card-footer-background-image: var(--card-background-color)
      spc-card-footer-color: white
      # Section Browser Headers:
      spc-media-browser-section-title-font-size: 1.0rem
      spc-media-browser-section-subtitle-font-size: 0.85rem
      # Media Browser Items:
      spc-medialist-items-color: white
      spc-medialist-items-title-font-size: 0.8rem
      spc-medialist-items-subtitle-font-size: 0.8rem
#
    dark:
      # -------------------------------------------------------------------------------
      # SpotifyPlus Card theme customizations (dark).
      # -------------------------------------------------------------------------------
      # Card Footer:
      # comment out the following to use vibrant auto-generated background color:
      #spc-card-footer-background-color: var(--card-background-color)
      #spc-card-footer-background-image: var(--card-background-color)
      spc-card-footer-color: var(--primary-text-color)
      # Section Browser Headers:
      spc-media-browser-section-title-font-size: 1.0rem
      spc-media-browser-section-subtitle-font-size: 0.85rem
      # Media Browser Items:
      spc-medialist-items-color: white
      spc-medialist-items-title-font-size: 0.8rem
      spc-medialist-items-subtitle-font-size: 0.8rem
```
