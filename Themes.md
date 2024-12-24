Card theme variables and functionality index.

* [Theme Variables](#theme-variables)  
  * [Card Footer Area](#theme-variables---card-footer-area)  
  * [Media List](#theme-variables---media-lists)  
  * [Player](#theme-variables---player)  
* [Theme Additions](#theme-variables)  
  * [macOS](#theme---macos)


## Theme Variables

The following variables are available for theming the card via Home Assistant theme files.

### Theme Variables - Card Footer Area

* `spc-card-footer-background-color`  
  Card footer area background color; default value is vibrant color, which is set based upon cover art colors.

* `spc-card-footer-background-image`  
  Card footer area background image; default value is a gradient, which provides good contrast.

* `spc-card-footer-color`  
  Card footer icon foreground color; default value is `inherit`, which is card foreground color value.

### Theme Variables - Media Lists

* `spc-medialist-items-color`  
  Media list item title and sub-title text color; default value is `white`.

### Theme Variables - Player

* `spc-player-background-size`  
  Size of the player background image; default value is `100% 100%`.

  This value is overridden by configuration option [`playerBackgroundImageSize`](./Configuration-Options#playerbackgroundimagesize)


## Theme Additions
The following are provided for popular user-defined themes.  Just add the contents to the appropriate theme file in the Home Assistant confguration `themes` folder.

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
      # Section Media List Tile Text:
      spc-medialist-items-color: white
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
      # Section Media List Tile Text:
      spc-medialist-items-color: white
```