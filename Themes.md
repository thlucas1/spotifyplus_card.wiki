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
  Media browser section title text font-size (default `1.0rem`).
  
* `--spc-media-browser-section-subtitle-font-size` [`mediaBrowserSectionSubTitleFontSize`]  
  Media browser section sub-title text font-size (default `0.85rem`).

* `spc-media-browser-items-color`  [`mediaBrowserItemsColor`]  
  Media browser items title and sub-title text colors; default value is `white`.

* `spc-media-browser-items-title-font-size` [`mediaBrowserItemsTitleFontSize`]  
  Media browser items title text font-size (default `0.8rem`).
  
* `spc-media-browser-items-subtitle-font-size` [`mediaBrowserItemsSubTitleFontSize`]  
  Media browser items sub-title text font-size (default `0.8rem`).


### Theme Variables - Player

* `spc-player-background-size` [`playerBackgroundImageSize`]  
  Size of the player background image; default value is `100% 100%`.

* `spc-player-header-title1-color` [`playerHeaderTitle1Color`]  
  Player header title 1 text color (default `#ffffff`).

* `spc-player-header-title1-font-size` [`playerHeaderTitle1FontSize`]  
  Player header title 1 text font-size (default `1.0rem`).

* `spc-player-header-title2-color` [`playerHeaderTitle2Color`]  
  Player header title 2 text color (default `#ffffff`).

* `spc-player-header-title2-font-size` [`playerHeaderTitle2FontSize`]  
  Player header title 2 text font-size (default `1.15rem`).

* `spc-player-header-title3-color` [`playerHeaderTitle3Color`]  
  Player header title 3 text color (default `#ffffff`).

* `spc-player-header-title3-font-size` [`playerHeaderTitle3FontSize`]  
  Player header title 3 text font-size (default `1.0rem`).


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
      # Media Browser Sections:
      spc-media-browser-section-title-font-size: 1.0rem
      spc-media-browser-section-subtitle-font-size: 0.85rem
      spc-media-browser-items-color: white
      spc-media-browser-items-title-font-size: 0.8rem
      spc-media-browser-items-subtitle-font-size: 0.8rem
      # Player Section:
      spc-player-header-title1-color: white
      spc-player-header-title1-font-size: 1.0rem
      spc-player-header-title2-color: white
      spc-player-header-title2-font-size: 1.2rem
      spc-player-header-title3-color: white
      spc-player-header-title3-font-size: 1.0rem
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
      # Media Browser Sections:
      spc-media-browser-section-title-font-size: 1.0rem
      spc-media-browser-section-subtitle-font-size: 0.85rem
      spc-media-browser-items-color: white
      spc-media-browser-items-title-font-size: 0.8rem
      spc-media-browser-items-subtitle-font-size: 0.8rem
      # Player Section:
      spc-player-header-title1-color: white
      spc-player-header-title1-font-size: 1.0rem
      spc-player-header-title2-color: white
      spc-player-header-title2-font-size: 1.2rem
      spc-player-header-title3-color: white
      spc-player-header-title3-font-size: 1.0rem
```
