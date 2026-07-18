Most of the configuration of the card can be done via the Card Editor UI, though there are a few options that must be configured manually.  The options documented below will indicate how they can be edited (manual or UI); assume UI editing is available unless otherwise specified.

There are a few assumptions to be made when perusing this document:
- You should be familiar with how to edit (and possibly create) an HA dashboard.
- You should be familiar with how to add a new card using the UI card-picker, or how to configure a dashboard card manually via YAML.
- The [SpotifyPlus integration](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki) is installed, configured, and up to date.

Use the following index to get to where you want to be.

* [Pick a Card](#card-picker)

* [General Options](#general-options)
  * [`cardUniqueId`](#carduniqueid)
  * [`sections`](#sections)
  * [`entity_id`](#entity_id)
  * [`title`](#title)
  * [`width`](#width)
  * [`height`](#height)
  * [`sectionDefault`](#sectiondefault)
  * [`touchSupportDisabled`](#touchsupportdisabled)

* [Player Section Options](#player-section-options)

  * [Player Section General Status Options](#player-section-general-status-options)
    * [`playerMinimizeOnIdle`](#playerminimizeonidle)
    * [`playerBackgroundImageSize`](#playerbackgroundimagesize)

  * [Player Section Header Status Options](#player-section-header-status-options)
    * [`playerHeaderTitle`](#playerheadertitle)
    * [`playerHeaderArtistTrack`](#playerheaderartisttrack)
    * [`playerHeaderAlbum`](#playerheaderalbum)
    * [`playerHeaderNoMediaPlayingText`](#playerheadernomediaplayingtext)
    * [`playerHeaderBackgroundColor`](#playerheaderbackgroundcolor)
    * [`playerHeaderHideProgressBar`](#playerheaderhideprogressbar)
    * [`playerHeaderHide`](#playerheaderhide)

  * [Player Section Media Control Options](#player-section-media-control-options)
    * [`playerControlsIconSize`](#playercontrolsiconsize)
    * [`playerControlsHideFavorites`](#playercontrolshidefavorites)
    * [`playerControlsHideShuffle`](#playercontrolshideshuffle)
    * [`playerControlsHideTrackPrev`](#playercontrolshidetrackprev)
    * [`playerControlsHidePlayPause`](#playercontrolshideplaypause)
    * [`playerControlsHideTrackNext`](#playercontrolshidetracknext)
    * [`playerControlsHideRepeat`](#playercontrolshiderepeat)
    * [`playerControlsHidePlayQueue`](#playercontrolshideplayqueue)
    * [`playerControlsHide`](#playercontrolshide)

  * [Player Section Volume Control Options](#player-section-volume-control-options)
    * [`playerControlsBackgroundColor`](#playercontrolsbackgroundcolor)
    * [`playerVolumeMaxValue`](#playervolumemaxvalue)
    * [`playerVolumeStepValue`](#playerVolumeStepValue)
    * [`playerVolumeControlsHideMute`](#playervolumecontrolshidemute)
    * [`playerVolumeControlsHidePower`](#playervolumecontrolshidepower)
    * [`playerVolumeControlsHideSlider`](#playervolumecontrolshideslider)
    * [`playerVolumeControlsShowPlusMinus`](#playerVolumeControlsShowPlusMinus)
    * [`playerVolumeControlsHideLevels`](#playervolumecontrolshidelevels)

* [Devices Section Options](#devices-section-options)
  * [`deviceBrowserTitle`](#devicebrowsertitle)
  * [`deviceBrowserSubTitle`](#devicebrowsersubtitle)
  * [`deviceDefaultId`](#devicedefaultid)
  * [`deviceBrowserItemsPerRow`](#devicebrowseritemsperrow)
  * [`deviceBrowserItemsHideTitle`](#devicebrowseritemshidetitle)
  * [`deviceBrowserItemsHideSubTitle`](#devicebrowseritemshidesubtitle)
  * [`deviceBrowserItemsShowHiddenDevices`](#devicebrowseritemsshowhiddendevices)
  * [`deviceControlByName`](#devicecontrolbyname)

* [UserPreset Section Options](#userpreset-section-options)
  * [`userPresetBrowserTitle`](#userpresetbrowsertitle)
  * [`userPresetBrowserSubTitle`](#userpresetbrowsersubtitle)
  * [`userPresetsFile`](#userpresetsfile)
  * [`userPresetBrowserItemsPerRow`](#userpresetbrowseritemsperrow)
  * [`userPresetBrowserItemsHideTitle`](#userpresetbrowseritemshidetitle)
  * [`userPresetBrowserItemsHideSubTitle`](#userpresetbrowseritemshidesubtitle)
  * [`userPresets`](#userpresets)
  * [`userPresets` Image URL Caching](#userpresets-image-url-caching)
  * [`userPresets` (Filter Section Media)](#userpresets-filter-section-media)
  * [`userPresets` (Track Favorites)](#userpresets-track-favorites)
  * [`userPresets` (Track Favorites, Large Library)](#userpresets-track-favorites-large-library)
  * [`userPresets` (Track Recommendations)](#userpresets-track-recommendations)
  * [`userPresets` (Category Shortcut)](#userpresets-category-shortcut)

* [Recently Played Section Options](#recently-played-section-options)
  * [`recentBrowserTitle`](#recentbrowsertitle)
  * [`recentBrowserSubTitle`](#recentbrowsersubtitle)
  * [`recentBrowserItemsPerRow`](#recentbrowseritemsperrow)
  * [`recentBrowserItemsHideTitle`](#recentbrowseritemshidetitle)
  * [`recentBrowserItemsHideSubTitle`](#recentbrowseritemshidesubtitle)
  * [`recentBrowserItemsRefreshOnEntry`](#recentbrowseritemsrefreshonentry)

* [Playlist Favorites Section Options](#playlist-favorites-section-options)
  * [`playlistFavBrowserTitle`](#playlistfavbrowsertitle)
  * [`playlistFavBrowserSubTitle`](#playlistfavbrowsersubtitle)
  * [`playlistFavBrowserItemsLimit`](#playlistfavbrowseritemslimit)
  * [`playlistFavBrowserItemsPerRow`](#playlistfavbrowseritemsperrow)
  * [`playlistFavBrowserItemsHideTitle`](#playlistfavbrowseritemshidetitle)
  * [`playlistFavBrowserItemsHideSubTitle`](#playlistfavbrowseritemshidesubtitle)
  * [`playlistFavBrowserItemsRefreshOnEntry`](#playlistfavbrowseritemsrefreshonentry)
  * [`playlistFavBrowserItemsSortTitle`](#playlistfavbrowseritemssorttitle)
  * [`playlistFavBrowserShuffleOnPlay`](#playlistfavbrowsershuffleonplay)

* [Album Favorites Section Options](#album-favorites-section-options)
  * [`albumFavBrowserTitle`](#albumfavbrowsertitle)
  * [`albumFavBrowserSubTitle`](#albumfavbrowsersubtitle)
  * [`albumFavBrowserItemsLimit`](#albumfavbrowseritemslimit)
  * [`albumFavBrowserItemsPerRow`](#albumfavbrowseritemsperrow)
  * [`albumFavBrowserItemsHideTitle`](#albumfavbrowseritemshidetitle)
  * [`albumFavBrowserItemsHideSubTitle`](#albumfavbrowseritemshidesubtitle)
  * [`albumFavBrowserItemsRefreshOnEntry`](#albumfavbrowseritemsrefreshonentry)
  * [`albumFavBrowserItemsSortTitle`](#albumfavbrowseritemssorttitle)
  * [`albumFavBrowserShuffleOnPlay`](#albumfavbrowsershuffleonplay)

* [Artist Favorites Section Options](#artist-favorites-section-options)
  * [`artistFavBrowserTitle`](#artistfavbrowsertitle)
  * [`artistFavBrowserSubTitle`](#artistfavbrowsersubtitle)
  * [`artistFavBrowserItemsLimit`](#artistfavbrowseritemslimit)
  * [`artistFavBrowserItemsPerRow`](#artistfavbrowseritemsperrow)
  * [`artistFavBrowserItemsHideTitle`](#artistfavbrowseritemshidetitle)
  * [`artistFavBrowserItemsHideSubTitle`](#artistfavbrowseritemshidesubtitle)
  * [`artistFavBrowserItemsRefreshOnEntry`](#artistfavbrowseritemsrefreshonentry)
  * [`artistFavBrowserItemsSortTitle`](#artistfavbrowseritemssorttitle)
  * [`artistFavBrowserShuffleOnPlay`](#artistfavbrowsershuffleonplay)

* [Track Favorites Section Options](#track-favorites-section-options)
  * [`trackFavBrowserTitle`](#trackfavbrowsertitle)
  * [`trackFavBrowserSubTitle`](#trackfavbrowsersubtitle)
  * [`trackFavBrowserItemsLimit`](#trackfavbrowseritemslimit)
  * [`trackFavBrowserItemsPerRow`](#trackfavbrowseritemsperrow)
  * [`trackFavBrowserItemsHideTitle`](#trackfavbrowseritemshidetitle)
  * [`trackFavBrowserItemsHideSubTitle`](#trackfavbrowseritemshidesubtitle)
  * [`trackFavBrowserItemsRefreshOnEntry`](#trackfavbrowseritemsrefreshonentry)
  * [`trackFavBrowserItemsSortTitle`](#trackfavbrowseritemssorttitle)

* [Audiobook Favorites Section Options](#audiobook-favorites-section-options)
  * [`audiobookFavBrowserTitle`](#audiobookfavbrowsertitle)
  * [`audiobookFavBrowserSubTitle`](#audiobookfavbrowsersubtitle)
  * [`audiobookFavBrowserItemsLimit`](#audiobookfavbrowseritemslimit)
  * [`audiobookFavBrowserItemsPerRow`](#audiobookfavbrowseritemsperrow)
  * [`audiobookFavBrowserItemsHideTitle`](#audiobookfavbrowseritemshidetitle)
  * [`audiobookFavBrowserItemsHideSubTitle`](#audiobookfavbrowseritemshidesubtitle)
  * [`audiobookFavBrowserItemsRefreshOnEntry`](#audiobookfavbrowseritemsrefreshonentry)
  * [`audiobookFavBrowserItemsSortTitle`](#audiobookfavbrowseritemssorttitle)

* [Episode Favorites Section Options](#episode-favorites-section-options)
  * [`episodeFavBrowserTitle`](#episodefavbrowsertitle)
  * [`episodeFavBrowserSubTitle`](#episodefavbrowsersubtitle)
  * [`episodeFavBrowserItemsLimit`](#episodefavbrowseritemslimit)
  * [`episodeFavBrowserItemsPerRow`](#episodefavbrowseritemsperrow)
  * [`episodeFavBrowserItemsHideTitle`](#episodefavbrowseritemshidetitle)
  * [`episodeFavBrowserItemsHideSubTitle`](#episodefavbrowseritemshidesubtitle)
  * [`episodeFavBrowserItemsRefreshOnEntry`](#episodefavbrowseritemsrefreshonentry)
  * [`episodeFavBrowserItemsSortTitle`](#episodefavbrowseritemssorttitle)

* [Show Favorites Section Options](#show-favorites-section-options)
  * [`showFavBrowserTitle`](#showfavbrowsertitle)
  * [`showFavBrowserSubTitle`](#showfavbrowsersubtitle)
  * [`showFavBrowserItemsLimit`](#showfavbrowseritemslimit)
  * [`showFavBrowserItemsPerRow`](#showfavbrowseritemsperrow)
  * [`showFavBrowserItemsHideTitle`](#showfavbrowseritemshidetitle)
  * [`showFavBrowserItemsHideSubTitle`](#showfavbrowseritemshidesubtitle)
  * [`showFavBrowserItemsRefreshOnEntry`](#showfavbrowseritemsrefreshonentry)
  * [`showFavBrowserItemsSortTitle`](#showfavbrowseritemssorttitle)

* [Search Media Section Options](#search-media-section-options)
  * [`searchMediaBrowserTitle`](#searchmediabrowsertitle)
  * [`searchMediaBrowserSubTitle`](#searchmediabrowsersubtitle)
  * [`searchMediaBrowserSearchLimit`](#searchmediabrowsersearchlimit)
  * [`searchMediaBrowserUseDisplaySettings`](#searchmediabrowserusedisplaysettings)
  * [`searchMediaBrowserItemsPerRow`](#searchmediabrowseritemsperrow)
  * [`searchMediaBrowserItemsHideTitle`](#searchmediabrowseritemshidetitle)
  * [`searchMediaBrowserItemsHideSubTitle`](#searchmediabrowseritemshidesubtitle)
  * [`searchMediaBrowserItemsSortTitle`](#searchmediabrowseritemssorttitle)
  * [`searchMediaBrowserQueueSelection`](#searchmediabrowserqueueselection)

* [Manual Configuration Options](#manual-configuration-options)
  * [`customImageUrls`](#customimageurls)
    * [`default`](#customimageurls---default)
    * [`playerBackground`](#customimageurls---playerbackground)
    * [`playerIdleBackground`](#customimageurls---playeridlebackground)
    * [`playerOffBackground`](#customimageurls---playeroffbackground)
    * [`customImageUrls` for Devices](#customimageurls-for-devices)

* [Theming Card Configuration Options](#theming-card-configuration-options)

* [Title Formatter Options](#title-formatter-options)

* [Debug Support](#debug-support)


## Card Picker

Use the standard Home Assistant card picker to add the card to the dashboard.  If you are new to HA dashboards, then you will want to check out the HA docs on [How to Create a New Dashboard](https://www.home-assistant.io/dashboards/dashboards#creating-a-new-dashboard), as well as [How to Edit a New Dashboard](https://www.home-assistant.io/dashboards/dashboards#editing-a-new-dashboard).

Once the card picker is displayed, click on the "By Card" search option to narrow the list of cards; you can use  `SpotifyPlus` in the search cards entry field to quickly narrow the choices.

The card picker tile will look like this:  

<img src="images/config/cardpicker.png?v01_20241021">

Click on the `Custom: SpotifyPlus Card` entry to add the card to your dashboard, and enter the configuration editor to start configuring the card.  By default, all card sections will be enabled.  

Start by selecting the [Media Player Entity Id](#entity_id) of the SpotifyPlus media player that is configured.  If the media player list is empty, then it denotes there is no SpotifyPlus Media Player(s) configured, OR that none is active / enabled.  Please refer to the [SpotifyPlus integration](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki) wiki for instructions on how to install and configure the SpotifyPlus media player(s).


## General Options

These options control the overall look and feel of the card.

### How it Looks

<img src="images/config/editor_general.png?v01_20250430">

### `cardUniqueId`
Contains the unique ID of the card; this value is used to find the specific card entry in a lovelace storage file, so that it can be updated programatically (no editor) if need be.  

As of v1.0.44, any new card instances created via the card picker will generate a UUID value for this option; card instances created prior to v1.0.44 must have a value manually assigned.  The value can be any type of string (a UUID format is suggested), but it HAS to be unique!

> [!CAUTION]
> You must ensure that no two values are alike amongst card instances that are defined on the same dashboard!  Failure to do so will result in cards being overlaid during editor-less configuration option changes.

- type: string
- required: true
- default: `<uuid value>`

_YAML Example_  
```
cardUniqueId: 1de2a826-b92b-4528-9b37-a5654ab5abe8
```

### `sections`
Controls which sections of the card will be visible.  Values are case-sensitive.

- type: string array
- required: false
- default: `[player]`

The following values are allowed:
- `player` Media Player controls and information.
- `albumfavorites` Album Favorites section will be displayed.
- `artistfavorites` Artist Favorites section will be displayed.
- `audiobookfavorites` Audiobook Favorites section will be displayed.
- `devices` Spotify Connect Devices section will be displayed.
- `episodefavorites` Episode Favorites section will be displayed.
- `playlistfavorites` Playlist Favorites section will be displayed.
- `recents` Recently Played section will be displayed.
- `searchmedia` Search Media section will be displayed.
- `showfavorites` Show Favorites section will be displayed.
- `trackfavorites` Track Favorites section will be displayed.
- `userpresets` User Presets section will be displayed.

The `player` section will be enabled if no section(s) is specified.

_YAML Example - All Sections_  
This will enable all sections of the card.
```
sections:
  - player
  - albumfavorites
  - artistfavorites
  - audiobookfavorites
  - devices
  - episodefavorites
  - playlistfavorites
  - recents
  - searchmedia
  - showfavorites
  - trackfavorites
  - userpresets
```  

_YAML Example - Media Player Section_  
This will enable only the Media Player section of the card.
```
sections:
  - player
```  

### `entity_id`
SpotifyPlus media player entity id that will be used to retrieve data from Spotify, as well as control the Spotify Player.

- type: string
- required: true
- default: none

This must be a [SpotifyPlus integration](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki) media player, as it knows how to communicate with the Spotify Web API (other media players do not).

The Card Editor Preview area will display a `Start by configuring a media player entity` welcome message until this option is set with a valid value.  No other sections of the card can be configured until this option is set.

_YAML Example_  
```
entity: media_player.spotifyplus_myusername
```  

### `title`
Title that is displayed at the top of the card, above the section area.  

- type: string
- required: false
- default: none

Omit this parameter to hide the display area.  

This value supports [Title Formatter Options](#title-formatter-options).

_YAML Example_  
Display the specified text along with the Spotify user account display name.  
Renders the following:  `SpotifyPlus Card "Your Name"`
```
title: SpotifyPlus Card - "{player.sp_user_display_name}"
```  

### `width`
Width of the card, as expressed in 'rem' units.  

- type: number | string
- required: false
- default: 35.15

The numeric (rem units) format is good for Masonry dashboard types, where the card must be positioned alongside other cards in the space.

A value of "fill" can also be used to utilize 100% of the available horizontal space.  This is good for Panel dashboard types, where you want the whole space filled up with the card contents.

_YAML Example_  
Renders the card with a width of 40.5rem units.
```
width: 40.5
```  
Renders the card with a width of 100%.
```
width: fill
```  

### `height`
Height of the card, as expressed in 'rem' units.  

- type: number | string
- required: false
- default: 35.15

The numeric (rem units) format is good for Masonry dashboard types, where the card must be positioned alongside other cards in the space.  

A value of "fill" can also be used to utilize 100% of the available vertical space.  This is good for Panel dashboard types, where you want the whole space filled up with the card contents.

The card will always maintain a minimum height value of at least 15rem, so that header / footer areas are displayed.

_YAML Example_  
Renders the card with a height of 40.5rem units.
```
height: 40.5
```  
Renders the card with a height of 100%.
```
height: fill
```  

### `sectionDefault`
Section of the card to display by default; the specified section value must be a valid section identifier name, and the section must be enabled via the `sections` list.

Value is case-sensitive.

- type: string
- required: false
- default: `player`

Refer to the [`sections`](#sections) option for available section values.

The `player` section will be used if no section value is specified.

_YAML Example - User Presets Sections_  
This will display the User Presets section by default.
```
sectionDefault: userpresets
```  

### `touchSupportDisabled`
True to disable touch events for media browser content tile items; othersie, False to enable touch events if touch screen support is detected programatically.

- type: boolean
- required: false
- default: false

This will disable the addition of `@touchstart` and `@touchend` even handlers, even if touchscreen events are supported.  It will force the addition of `@click`, `@mousedown`, and `@mouseup` event handlers to be added instead.  These events are utilized to enable the "click and hold" / "tap and hold" / "long-press" functionality of media browser content tile items.

You should set this option to `true` if you have issues while trying to click on a media browser content tile and nothing happens.

_YAML Example_  
Will disable touch support events for media browser items
```
touchSupportDisabled: true
```  


## Player Section Options

These options control the look and feel of the Player section of the card.  This section is divided into 4 subsections: general status, header status, media controls, and volume controls.

### Player Section General Status Options

The following document the options for the General Status area of the Player section.  

### How it Looks
<img src="images/config/editor_player_general.png?v01_20250313">

### `playerBackgroundImageSize`
Size of the player background image.

- type: string
- required: false
- default: 100% 100%

This option value can contain any valid value for the CSS `background-size` property.

Suggested values for this option are:
* `100% 100%` - image size is 100%, stretching to fill available space.
* `contain` - image is contained in the boundaries without stretching.
* `cover` - image covers the entire background, stretching to fill available space.

_YAML Example_  
Image covers the entire background, stretching to fill available space.
```
playerBackgroundImageSize: cover
```  

### `playerMinimizeOnIdle`
True to minimize player card height when player state goes to idle (or off) AND card height is not set to `fill`; otherwise, False to use specified card `height` value.

- type: boolean
- required: false
- default: false

_YAML Example_  
```
playerMinimizeOnIdle: true
```  


### Player Section Header Status Options

The following document the options for the Header Status area of the Player section.  This area contains the progress bar, the section title text, and 2 lines of sub-title text.  All text fields can be customized using [Title Formatter Options](#title-formatter-options).

### How it Looks
<img src="images/config/editor_player_header.png?v01_20241025">

### `playerHeaderTitle`
Title displayed in the header area of the Player section form.

- type: string
- required: false
- default: none

Omit this parameter to hide the display area.  

This value supports [Title Formatter Options](#title-formatter-options).

_YAML Example_  
Display the specified text along with the name of the media player.  
Renders the following:  `"Bose-ST10-1" Player`
```
playerHeaderTitle: '"{player.name}" Player'
```  

### `playerHeaderArtistTrack`
Artist and Track info displayed in the header area of the Player section form.

- type: string
- required: false
- default: none

Omit this parameter to hide the display area.  

This value supports [Title Formatter Options](#title-formatter-options).

_YAML Example_  
Display the currently playing artist and media track title.  
Renders the following:  `Resurrection Band - Lovespeak`
```
playerHeaderArtistTrack: '{player.media_artist} - {player.media_title}'
```  

### `playerHeaderAlbum`
Album info displayed in the header area of the Player section form.

- type: string
- required: false
- default: none

Omit this parameter to hide the display area.  

This value supports [Title Formatter Options](#title-formatter-options).

_YAML Example_  
Display the currently playing media album name.  
Renders the following:  `Ampendectomy`
```
playerHeaderAlbum: '{player.media_album_name}'
```  

### `playerHeaderNoMediaPlayingText`
Text to display in the header area of the Player section form when no media is currently playing.

- type: string
- required: false
- default: none

Omit this parameter to display the default 'No Media Playing' value.

This value supports [Title Formatter Options](#title-formatter-options).

_YAML Example_  
Display the specified text if no media is currently playing.  
```
playerHeaderNoMediaPlayingText: 'No Media is Currently Playing'
```  

### `playerHeaderBackgroundColor`
Color value for the Player header area background gradient, in #HHRRGGBB format.  
Specify 'transparent' to remove the background gradient effect.  

- type: string
- required: false
- default: '#000000bb'

_YAML Example_  
```
playerHeaderBackgroundColor: transparent
```  

### `playerHeaderHideProgressBar`
Hide progress bar in the header area of the Player section form.

- type: boolean
- required: false
- default: false

_YAML Example_  
```
playerHeaderHideProgressBar: false
```  

### `playerHeaderHide`
Hide header area of the Player section form.

- type: boolean
- required: false
- default: false

_YAML Example_  
```
playerHeaderHide: false
```  


### Player Section Media Control Options

The following document the options for the Media Controls area of the Player section.

### How it Looks

<img src="images/config/editor_player_controls.png?v01_20241030">

### `playerControlsIconSize`
Size of the icons in the Player controls area.  This also includes the volume mute and power on / off icons.

- type: string
- required: false
- default: '1.75rem'

_YAML Example_  
```
playerControlsIconSize: '3.0rem'
```  

### `playerControlsHideShuffle`
Hide shuffle button in the controls area of the Player section form.

- type: boolean
- required: false
- default: false

_YAML Example_  
```
playerControlsHideShuffle: false
```  

### `playerControlsHideTrackPrev`
Hide previous track button in the controls area of the Player section form.

- type: boolean
- required: false
- default: false

_YAML Example_  
```
playerControlsHideTrackPrev: false
```  

### `playerControlsHidePlayPause`
Hide play / pause button in the controls area of the Player section form.

- type: boolean
- required: false
- default: false

_YAML Example_  
```
playerControlsHidePlayPause: false
```  

### `playerControlsHideTrackNext`
Hide next track button in the controls area of the Player section form.

- type: boolean
- required: false
- default: false

_YAML Example_  
```
playerControlsHideTrackNext: false
```  

### `playerControlsHideRepeat`
Hide repeat button in the controls area of the Player section form.

- type: boolean
- required: false
- default: false

_YAML Example_  
```
playerControlsHideRepeat: false
```  

### `playerControlsHideFavorites`
Hide favorite actions control button in the controls area.

- type: boolean
- required: false
- default: false

_YAML Example_  
```
playerControlsHideFavorites: false
```  

### `playerControlsHidePlayQueue`
Hide play queue control button in the controls area.

- type: boolean
- required: false
- default: false

_YAML Example_  
```
playerControlsHidePlayQueue: false
```  

### `playerControlsHide`
Hide media controls area of the Player section form.  This hides all media controls, as well as the volume slider, mute button, and power button.

- type: boolean
- required: false
- default: false

_YAML Example_  
```
playerControlsHide: false
```  

### Player Section Volume Control Options

The following document the options for the Volume Controls area of the Player section.

### How it Looks

<img src="images/config/editor_player_volume.jpg?v01_20250715">

### `playerControlsBackgroundColor`
Color value for the Player controls area background gradient, in #HHRRGGBB format.  
Specify 'transparent' to hide the background area.  

- type: string
- required: false
- default: '#000000bb'

_YAML Example_  
```
playerControlsBackgroundColor: transparent
```  

### `playerVolumeMaxValue`
Maximum volume value allowed to be set via the card user-interface.  This value does not apply if adjusting the volume via services or other media player UI's.

- type: integer
- required: false
- default: 100
- range: 10 - 100

Limit max volume to 75 percent.
_YAML Example_  
```
playerVolumeMaxValue: 75
```  

### `playerVolumeStepValue`
Amount used to adjust volume when step buttons are used.  This value does not apply if adjusting the volume via the slider.

- type: integer
- required: false
- default: 10
- range: 1 - 30

Set volume step level to 55 percent.
_YAML Example_  
```
playerVolumeStepValue: 5
```  

### `playerVolumeControlsHideMute`
Hide mute button in the volume controls area of the Player section form.

- type: boolean
- required: false
- default: false

_YAML Example_  
```
playerVolumeControlsHideMute: false
```  

### `playerVolumeControlsHidePower`
Hide power button in the volume controls area of the Player section form.

- type: boolean
- required: false
- default: false

_YAML Example_  
```
playerVolumeControlsHidePower: false
```  

### `playerVolumeControlsHideSlider`
Hide volume slider control in the volume controls area of the Player section form.

- type: boolean
- required: false
- default: false

_YAML Example_  
```
playerVolumeControlsHideSlider: false
```  

### `playerVolumeControlsShowPlusMinus`
Show volume plus / minus buttons in the volume controls area of the Player section form.

- type: boolean
- required: false
- default: false

_YAML Example_  
```
playerVolumeControlsShowPlusMinus: true
playerVolumeControlsHideSlider: true
```  

### `playerVolumeControlsHideLevels`
Hide volume level numbers and percentages in the volume controls area of the Player section form.  Volume slider control is not affected by this setting.

- type: boolean
- required: false
- default: false

_YAML Example_  
```
playerVolumeControlsHideLevels: false
```  


## Devices Section Options

These options control the look and feel of the Devices section of the card.

### How it Looks

<img src="images/config/editor_devices.png?v01_20250912">

### `deviceBrowserTitle`
Title displayed at the top of the section.

- type: string
- required: false
- default: none

Omit this parameter to hide the title display area.  

This value supports [Title Formatter Options](#title-formatter-options).

_YAML Example_  
Display the specified text along with the number of Spotify Connect Zeroconf devices found.  
Renders the following:  `Spotify Connect Devices (5 items)`
```
deviceBrowserTitle: Spotify Connect Devices ({medialist.filteritemcount} items)
```  

### `deviceBrowserSubTitle`
Sub-title displayed at the top of the section.

- type: string
- required: false
- default: none

Omit this parameter to hide the sub-title display area.  

This value supports [Title Formatter Options](#title-formatter-options).

_YAML Example_  
Display the specified text.  
Renders the following:  `click an item to select the device; click-hold for device info`
```
deviceBrowserSubTitle: click an item to select the device; click-hold for device info
```  

### `deviceDefaultId`
Device Name (or Id) to use for all SpotifyPlus service calls that require a deviceId argument.  
This allows you to hide the Devices section, and utilize the specific device for all service requests that require a deviceId.  Note that other devices can still be selected by the Devices section, if it remains enabled.

Note that a device Name works best with this parameter, as Device ID's can be temporary for some manufacturers / dynamic devices (e.g. Spotify Web Player, mobile player, etc).

A Spotify Premium account is required to use this feature, as it utilizes the transfer playback service to transfer player control to the specified device.

- type: string
- required: false
- default: none

_YAML Example_  
```
deviceDefaultId: "Office Speaker"
deviceDefaultId: "30fbc80e35598f3c242f2120413c943dfd9715fe"
```  

### `deviceBrowserItemsPerRow`
Number of items to display in a single row of the section browser list.

- type: integer
- required: false
- default: 4
- range: 1 - 6

Use a value of 1 to display the items as a vertical list.  
Use a value of more than 1 to display the items in a horizontal list.

_YAML Example_  
```
deviceBrowserItemsPerRow: 4
```  

### `deviceBrowserItemsHideTitle`
Hide title displayed for the section browser list items.

- type: boolean
- required: false
- default: false

If the Title is hidden, then the sub-title is also hidden.

_YAML Example_  
```
deviceBrowserItemsHideTitle: false
```  

### `deviceBrowserItemsHideSubTitle`
Hide sub-title displayed for the section browser list items.

- type: boolean
- required: false
- default: false

_YAML Example_  
```
deviceBrowserItemsHideSubTitle: true
```  

### `deviceBrowserItemsShowHiddenDevices`
Show SpotifyPlus configured hidden devices in Device browser.

If true, the SpotifyPlus configuration option to hide specified device names and id's in the media source list is ignored and ALL known devices are listed.

- type: boolean
- required: false
- default: false

_YAML Example_  
```
deviceBrowserItemsShowHiddenDevices: true
```  

### `deviceControlByName`
Determines how devices will be resolved by the underlying SpotifyPlus service.

If False (default), the device ID (e.g. `30fbc80e35598f3c242f2120413c943dfd9715fe`) will be passed to the service;
If True, the device name (e.g. `Office Speaker`) will be passed to the service.

Set this option to true if one or more of your devices register a different device id when awakening from sleep / idle state.

- type: boolean
- required: false
- default: false

_YAML Example_  
```
deviceControlByName: true
```  


## UserPreset Section Options

These options control the look and feel of the UserPreset section of the card.

### How it Looks

<img src="images/config/editor_userpresets.png?v01_20241024">

### `userPresetBrowserTitle`
Title displayed at the top of the section.

- type: string
- required: false
- default: none

Omit this parameter to hide the title display area.  

This value supports [Title Formatter Options](#title-formatter-options).

_YAML Example_  
Display the specified text along with the number of userpresets found.  
Renders the following:  `User Presets for Todd L (26 items)`
```
userPresetBrowserTitle: User Presets for {player.sp_user_display_name} ({medialist.filteritemcount} items)
```  

### `userPresetBrowserSubTitle`
Sub-Title displayed at the top of the section.

- type: string
- required: false
- default: none

Omit this parameter to hide the sub-title display area.  

This value supports [Title Formatter Options](#title-formatter-options).

_YAML Example_  
Display the specified text.  
Renders the following:  `click an item to select the device; click-hold for device info`
```
userPresetBrowserSubTitle: click an item to select the device; click-hold for device info
```  

### `userPresetBrowserItemsPerRow`
Number of items to display in a single row of the section browser list.

- type: integer
- required: false
- default: 4
- range: 1 - 6

Use a value of 1 to display the items as a vertical list.  
Use a value of more than 1 to display the items in a horizontal list.

_YAML Example_  
```
userPresetBrowserItemsPerRow: 4
```  

### `userPresetBrowserItemsHideTitle`
Hide title displayed for the section browser list items.

- type: boolean
- required: false
- default: false

If the Title is hidden, then the sub-title is also hidden.

_YAML Example_  
```
userPresetBrowserItemsHideTitle: false
```  

### `userPresetBrowserItemsHideSubTitle`
Hide sub-title displayed for the section browser list items.

- type: boolean
- required: false
- default: false

_YAML Example_  
```
userPresetBrowserItemsHideSubTitle: true
```  

### `userPresetsFile`
The path to a file stored on the local HA file system that contains UserPresetItem entries that represent the content to play.  The data in this file is stored in JSON file format.  

- type: string, relative url
- required: false
- default: none

Omit this parameter to not define any user presets in a file.

Use this option if you wish to share your presets among multiple card definitions.

I suggest that you place this file in your HA configration directory (e.g. where configuration.yaml resides) `www` folder (e.g. `/config/www/spotifyplus/userpresets.json`).  Note that you can create the `www` folder if it does not exist.  Also note that you must use the `/local/` prefix in lieu of the `/config/www/` prefix.  It's weird I know, but it's the way HA looks for things in the local file system under the `www` folder.

_YAML Example_  
Loads user presets from the `/config/www/spotifyplus/userpresets.json` location.  Note the prefix use of `/local/` instead of `/config/www/`.
```
userPresetsFile: /local/spotifyplus/userpresets.json
```
_JSON File Example_  
The following tries to document the various Spotify media types that are available to play content from: playlist, artist, album, track, show (podcast), show episode, audiobook, and audiobook episode (chapter).  It also documents the [Track Recommendations](#userpresets-track-recommendations) type as well, which can be used for playing random content based on user specifications.
```
[
  {
    "name": "Spotify DJ",
    "subtitle": "Various Artists",
    "image_url": "https://lexicon-assets.spotifycdn.com/miscellaneous/2024/DJ-CoverArt-300.jpg",
    "uri": "spotify:playlist:37i9dQZF1EYkqdzj48dyYq",
    "type": "playlist"
  },
  {
    "name": "Daily Mix 1 (Playlist)",
    "subtitle": "Various Artists",
    "image_url": "https://dailymix-images.scdn.co/v2/img/ab6761610000e5ebcd3f796bd7ea49ed7615a550/1/en/default",
    "uri": "spotify:playlist:37i9dQZF1E39vTG3GurFPW",
    "type": "playlist"
  },
  {
    "name": "Mercy Me (Artist)",
    "subtitle": "Artist",
    "image_url": "https://i.scdn.co/image/ab67616d0000b27316c019c87a927829804caf0b",
    "uri": "spotify:artist:6APm8EjxOHSYM5B4i3vT3q",
    "type": "artist"
  },
  {
    "name": "Unseen: The Lion and the Lamb (Album)",
    "subtitle": "Seventh Day Slumber",
    "image_url": "https://i.scdn.co/image/ab67616d0000b2734bfd0e91bf806bc73d736cfd",
    "uri": "spotify:album:0LhYYU14RU6IPQ9vVMu3Yk",
    "type": "album"
  },
  {
    "name": "I Still Believe (Track)",
    "subtitle": "Building 429",
    "image_url": "https://i.scdn.co/image/ab67616d0000b27391efaaa4c9b4b311ddc428b0",
    "uri": "spotify:track:3EtOah8NqZ1FqpQR837v0z",
    "type": "track"
  },
  {
    "name": "The Ramsey Show (Podcast)",
    "subtitle": "Podcast",
    "image_url": "https://i.scdn.co/image/ab6765630000ba8a2ace5767b603de7ee32657de",
    "uri": "spotify:show:5exfRPDNCBHmntEkJrlLmX",
    "type": "show"
  },
  {
    "name": "Don't Let Others Try To Define Your Success (Podcast Episode)",
    "subtitle": "The Ramsey Show",
    "image_url": "https://i.scdn.co/image/ab6765630000ba8a2ace5767b603de7ee32657de",
    "uri": "spotify:episode:1sVbvs5emEiMYiNgZKu9UT",
    "type": "episode"
  },
  {
    "name": "Elfstones of Shannara (Audiobook)",
    "subtitle": "Terry Brooks",
    "image_url": "https://i.scdn.co/image/ab676663000022a8d0264ae7ad91341a2859b281",
    "uri": "spotify:show:74aydHJKgYz3AIq3jjBSv1",
    "type": "show"
  },
  {
    "name": "Chapter 2 (Audiobook Episode)",
    "subtitle": "Elfstones of Shannara",
    "image_url": "https://i.scdn.co/image/ab676663000022a8d0264ae7ad91341a2859b281",
    "uri": "spotify:episode:7sVra5uQv7ce9KFXY7lCzJ",
    "type": "episode"
  },
  {
    "name": "My Track Favorites",
    "subtitle": "Not Shuffled",
    "image_url": "https://t.scdn.co/images/728ed47fc1674feb95f7ac20236eb6d7.jpeg",
    "type": "trackfavorites",
    "shuffle": false
  },
  {
    "name": "My Track Favorites",
    "subtitle": "Shuffled",
    "image_url": "https://t.scdn.co/images/728ed47fc1674feb95f7ac20236eb6d7.jpeg",
    "uri": "spotify:collection:tracks",
    "type": "playlist",
    "shuffle": true
  },
  {
    "name": "Section Filter",
    "subtitle": "Playlist Favorites",
    "image_url": "https://t.scdn.co/media/original/genre-images-square-274x274_5e50d72b846a198fcd2ca9b3aef5f0c8_274x274.jpg",
    "filter_section": "playlistfavorites",
    "filter_criteria": "my updated",
    "type": "filtersection"
  },
  {
    "name": "I Wanna Rock!",
    "subtitle": "Recommended",
    "image_url": "https://t.scdn.co/images/728ed47fc1674feb95f7ac20236eb6d7.jpeg",
    "type": "recommendations",
    "recommendations": {
      "seed_genres": "rock,hard-rock,rock-n-roll",
      "min_loudness": -9.201,
      "min_time_signature": 4,
      "min_energy": 0.975
    }
  },
  {
    "name": "Wind Down Piano",
    "subtitle": "Recommended",
    "image_url": "https://t.scdn.co/images/728ed47fc1674feb95f7ac20236eb6d7.jpeg",
    "type": "recommendations",
    "recommendations": {
      "seed_artists": "3jdODvx7rIdq0UGU7BOVR3",
      "seed_genres": "piano",
      "min_energy": 0.175
    }
  }
]
```

### `userPresets`
UserPresetItem entries that represent the content to play.

- type: array of IUserPresetItem objects
- required: false
- default: none

Omit this parameter to not define any user presets in the card configuration.

Specify the following parameters for basic User Preset Items:

* `name` (string)  
  Title that will be displayed in the media browser tile (e.g. "Preset Name").

* `subtitle` (string)  
  Subtitle that will be displayed in the media browser tile (e.g. "Preset Sub-Title").

* `image_url` (string)  
  The url of the image to display for the media browser tile.  

* `uri` (string)  
  The uri of the context to play (e.g. `spotify:playlist:37i9dQZF1E39vTG3GurFPW`).  This should align with the specified `type` parameter; if type is `playlist`, then the uri should point to a playlist context (e.g. `spotify:playlist:x`).  
  
* `type` (string)  
  The type of the preset item; must be one of the following:
  - `artist` - Spotify Artist preset.
  - `album` - Spotify Album preset.
  - `episode` - Spotify Episode preset.
  - `playlist` - Spotify Playlist preset.
  - `show` - Spotify Show (e.g. podcast) or Audiobook preset.
  - `track` - Spotify Track preset.  
  The following are special type values for user presets that execute advanced functions:
  - `category` [Category Shortcut](#userpresets-category-shortcut)
  - `filtersection` [Filter Section Media](#userpresets-filter-section-media)
  - `trackfavorites` [Track Favorites](#userpresets-track-favorites)
  - `userPresets` [Track Recommendations](#userpresets-track-recommendations)
  
* `shuffle` (boolean)  
  The shuffle mode to be set prior to playing the context (True, False, or undefined).  
  If `true`, tracks will be played in random order.  
  If `false`, tracks will be played in the order that they were added to the context.  
  If not specified, then existing shuffle setting is maintained.

_YAML Example_  
The following tries to document the various Spotify media types that are available to play content from: playlist, artist, album, track, show (podcast), show episode, audiobook, and audiobook episode (chapter).  
```
userPresets:
  - name: "Daily Mix 1 (Playlist)"
    subtitle: "Various Artists"
    image_url: "https://dailymix-images.scdn.co/v2/img/ab6761610000e5ebcd3f796bd7ea49ed7615a550/1/en/default"
    uri: "spotify:playlist:37i9dQZF1E39vTG3GurFPW"
    type: "playlist"
  - name: "Mercy Me (Artist)"
    subtitle: "Artist"
    image_url: "https://i.scdn.co/image/ab67616d0000b27316c019c87a927829804caf0b"
    uri: "spotify:artist:6APm8EjxOHSYM5B4i3vT3q"
    type: "artist"
  - name: "Unseen: The Lion and the Lamb (Album)"
    subtitle: "Seventh Day Slumber"
    image_url: "https://i.scdn.co/image/ab67616d0000b2734bfd0e91bf806bc73d736cfd"
    uri: "spotify:album:0LhYYU14RU6IPQ9vVMu3Yk"
    type: "album"
  - name: "I Still Believe (Track)"
    subtitle: "Building 429"
    image_url: "https://i.scdn.co/image/ab67616d0000b27391efaaa4c9b4b311ddc428b0"
    uri: "spotify:track:3EtOah8NqZ1FqpQR837v0z"
    type: "track"
  - name: "The Ramsey Show (Podcast)"
    subtitle: "Podcast"
    image_url: "https://i.scdn.co/image/ab6765630000ba8a2ace5767b603de7ee32657de"
    uri: "spotify:show:5exfRPDNCBHmntEkJrlLmX"
    type: "show"
  - name: "Don't Let Others Try To Define Your Success (Podcast Episode)"
    subtitle: "The Ramsey Show"
    image_url: "https://i.scdn.co/image/ab6765630000ba8a2ace5767b603de7ee32657de"
    uri: "spotify:episode:1sVbvs5emEiMYiNgZKu9UT"
    type: "episode"
  - name: "Elfstones of Shannara (Audiobook)"
    subtitle: "Terry Brooks"
    image_url: "https://i.scdn.co/image/ab676663000022a8d0264ae7ad91341a2859b281"
    uri: "spotify:show:74aydHJKgYz3AIq3jjBSv1"
    type: "show"
  - name: "Chapter 2 (Audiobook Episode)"
    subtitle: "Elfstones of Shannara"
    image_url: "https://i.scdn.co/image/ab676663000022a8d0264ae7ad91341a2859b281"
    uri: "spotify:episode:7sVra5uQv7ce9KFXY7lCzJ"
    type: "episode"
  - name: "My Track Favorites"
    subtitle: "Shuffled"
    image_url: "https://t.scdn.co/images/728ed47fc1674feb95f7ac20236eb6d7.jpeg"
    uri: "spotify:collection:tracks"
    type: "playlist"
    shuffle: true
```  

#### `userPresets` Image URL Caching

The `image_url` value is a url link that points to an image, whether it be on your local HA instance (e.g. in the `www` folder) or on a remote server (e.g. a Spotify CDN provider). 

Sometimes the actual image that a url value refers to will be refreshed by an external source or process, while the url value remains the same.  This can cause issues in HA, as it heavily caches image content in the interest of speedy response times.  In other words, the image content that is found in the browser cache may be old while the image on the server that the url points to contains the most recent image.  This is a common occurance for the Spotify Algorithmic playlists, specifically the "Daily Mix n" images that constantly change as they are updated by the Spotify AI engine.

This "caching issue" can be overcome by utilizing the `{nocache}` url querystring parameter in your `image_url` values.  This will replace the `{nocache}` keyword with a `nocache=n` value, where the `n` value is the current epoch timestamp.  This will result in a unique image url value, and will force the browser to retrieve the most recent version of the image from the server.

It is only recommended that you do this for image content that is changed externally, as the whole point of caching is to speed things up by using the cached copy of the image.  In other words, don't add the `{nocache}` url querystring parameter for images that are static and do not change.

Example:
```
    image_url: "/local/userpreset_images/daily_mix_01.jpg?{nocache}"
    image_url: "/local/userpreset_images/daily_mix_02.jpg?parm1=value1&{nocache}"
```

#### `userPresets` Category Shortcut
> [!WARNING]
> This functionality has been deprecated by Spotify; a `SAM1010E` exception will be raised if this functionality is used.  More information about the exception and the deprecated functionality can be found on the [TroubleShooting Guide wiki page](Troubleshooting-Guide#issue---sam1010e-deprecated-error-messages).

To invoke the category shortcut functionality for a preset, specify the following parameters:

* `name` (string)  
  The category list name; the value must match the name of an existing category list entry.
  Example: `Made For You`

* `subtitle` (string)  
  The category playlist name filter criteria; this value is used to limit the list of category playlists that are presented for the given category name.
  Example: `Daily Mix` - would display all category playlists that start with `Daily Mix`.

* `image_url` (string)  
  The url of the image to display for the category shortcut preset.  

* `type` (string)  
  The type of the preset item; must be `category`.

* `uri` (string)  
  The category uri that will be displayed in the category browser.  
  Example: `spotify:category:0JQ5DAt0tbjZptfcdMSKl3`.  
  This value can be found by calling the `get_browse_categorys_list` in the developer tools, and searching through the returned list for the `name` and `uri` values.
  ```
  action: spotifyplus.get_browse_categorys_list
    data:
      entity_id: media_player.spotifyplus_myusername
  ```

_YAML Example_  
The following tries to document some examples of user presets that utilize the category shortcut functionality.  
```
userPresets:
  - name: Made For You
    subtitle: Daily Mix
    image_url: https://t.scdn.co/images/728ed47fc1674feb95f7ac20236eb6d7.jpeg
    uri: spotify:category:0JQ5DAt0tbjZptfcdMSKl3
    type: category
  - name: Made For You
    subtitle: Discover Weekly
    image_url: >-
      https://newjams-images.scdn.co/image/ab676477000033ad/dt/v3/discover-weekly/3ywPiXQ3kieD0ZU8qxiTyYQ_Nm2CCDZIEr8r1z-S1C_pqI-FSMysCCr92mPlW6rfoiBkFwI7muo7sms7j85XU7CoXZa5XEdSAyEX62J4x2s=/OTE6MTA6MDJUODAtMjEtNA==
    uri: spotify:category:0JQ5DAt0tbjZptfcdMSKl3
    type: category
```

#### `userPresets` Filter Section Media
This can be used to quickly display a section with the specified filter criteria.  For example, if you create a bunch of playlists that contain "Shannara" in the name you can quickly jump to and filter the Playlist Favorites section for those matching titles.

To invoke the filter section functionality for a preset, specify the following parameters:

* `name` (string)  
  Title that will be displayed in the media browser tile (e.g. "Section Filter").

* `subtitle` (string)  
  Subtitle that will be displayed in the media browser tile (e.g. "Shannara Playlists").

* `image_url` (string)  
  The url of the image to display for the media browser tile.  

* `type` (string)  
  The type of the preset item; must be `filtersection`.

* `filter_section` (string)  
  Must be one of the following (case-sensitive) values:
  - `albumfavorites` - Album Favorites section
  - `artistfavorites` - Artist Favorites section
  - `audiobookfavorites` - Audiobook Favorites section
  - `devices` - Devices section
  - `episodefavorites` - Episode Favorites section
  - `playlistfavorites` - Playlist Favorites section
  - `recents` - Recently Played section
  - `showfavorites` - Show Favorites section
  - `trackfavorites` - Track Favorites section

* `filter_criteria` (string)  
  Filter criteria to place in the filter text field of the specified filter section.

_YAML Example_  
The following documents an example of a user preset that utilizes the filter section functionality.  It will display the Playlist Favorites section, and apply filter criteria of "Shannara" to the list of defined playlists.
```
userPresets:
  - name: Section Filter
    subtitle: Shannara Playlists
    image_url: https://t.scdn.co/media/original/genre-images-square-274x274_5e50d72b846a198fcd2ca9b3aef5f0c8_274x274.jpg
    filter_section: playlistfavorites
    filter_criteria: Shannara
    type: filtersection
```

#### `userPresets` Track Favorites
This can be used to play tracks contained in your Track Favorites library if it contains less than 750 tracks.  Please refer to the [`userPresets` (Track Favorites, Large Library)](#userpresets-track-favorites-large-library) if your library contains more than 750 items.

To invoke the track favorites functionality for a preset, specify the following parameters:

* `name` (string)  
  Title that will be displayed in the media browser tile (e.g. "My Track Favorites").

* `subtitle` (string)  
  Subtitle that will be displayed in the media browser tile (e.g. "Various Artists").

* `image_url` (string)  
  The url of the image to display for the media browser tile.  

* `type` (string)  
  The type of the preset item; must be `trackfavorites`.

* `shuffle` (boolean)  
  The shuffle mode to be set prior to playing the tracks (True or False).  
  If `true`, tracks will be played in random order.  
  If `false`, tracks will be played in the order that they appear in the Spotify `Liked Songs` folder.  

_YAML Example_  
The following documents some examples of user presets that utilize the track favorites functionality.  
```
userPresets:
  - name: My Track Favorites
    subtitle: Not Shuffled
    image_url: https://t.scdn.co/images/728ed47fc1674feb95f7ac20236eb6d7.jpeg
    type: trackfavorites
    shuffle: false
  - name: My Track Favorites
    subtitle: Shuffled
    image_url: https://t.scdn.co/images/728ed47fc1674feb95f7ac20236eb6d7.jpeg
    type: trackfavorites
    shuffle: true
  - name: My Track Favorites
    subtitle: Shuffle Not Changed
    image_url: https://t.scdn.co/images/728ed47fc1674feb95f7ac20236eb6d7.jpeg
    type: trackfavorites
```

#### `userPresets` Track Favorites (Large Library)
This can be used to play tracks contained in your Track Favorites library, if the library contains more than 750 items.

For large Track Favorites libraries, the [standard `userPreset` entry](#userpresets) with the special (undocumented by Spotify) "Collection" uri values (e.g. `spotify:collection:tracks` or `spotify:user:<your_login_id>:collection`) can be used to play the context.  This gets around the Spotify Web API request limit of 750 entries when playing contexts with a large number of items.  While there is no limitation documented in the Spotify Web API for the `PlayerMediaPlayTracks` method, it has been found that requests fail if more than 750 entries are specified.  I believe this is due to a limitation on the web request size itself, rather than a limitation on the underlying Spotify Web API. 

> [!WARNING]
> The `spotify:collection:tracks` and `spotify:user:<your_login_id>:collection` syntax is not part of Spotify's official Web API documentation. It works today, but since it's undocumented, Spotify could change or remove it at any time.  This syntax is NOT supported by Sonos devices.

_YAML Example_  
The following documents some examples of user presets that utilize the track favorites functionality for larger libraries.  
```
userPresets:
  - name: "My Large Track Favorites"
    subtitle: "Not Shuffled"
    image_url: "https://t.scdn.co/images/728ed47fc1674feb95f7ac20236eb6d7.jpeg"
    uri: "spotify:collection:tracks"
    type: "playlist"
    shuffle: false
  - name: "My Large Track Favorites"
    subtitle: "Shuffled"
    image_url: "https://t.scdn.co/images/728ed47fc1674feb95f7ac20236eb6d7.jpeg"
    uri: "spotify:collection:tracks"
    type: "playlist"
    shuffle: true
  - name: "My Large Track Favorites"
    subtitle: "Shuffle Not Changed"
    image_url: "https://t.scdn.co/images/728ed47fc1674feb95f7ac20236eb6d7.jpeg"
    uri: "spotify:collection:tracks"
    type: "playlist"
```

#### `userPresets` Track Recommendations
> [!WARNING]
> This functionality has been deprecated by Spotify; a `SAM1010E` exception will be raised if this functionality is used.  More information about the exception and the deprecated functionality can be found on the [TroubleShooting Guide wiki page](Troubleshooting-Guide#issue---sam1010e-deprecated-error-messages).

To invoke the track recommendations functionality for a preset, the `type` parameter must be set to `recommendations` with sub-parameters defined that contain the criteria to search for.

The following sub-parameters are allowed for the `recommendations` parameter:

* `seed_artists` (string)  
  A comma separated list of Spotify IDs for seed artists.   
  Up to 5 seed values may be provided in any combination of seedArtists, seedTracks and seedGenres.  
  Note: only required if seedGenres and seedTracks are not set.  
  Example: `4NHQUGzhtTLFvgF5SZesLK`

* `seed_genres` (string)  
  A comma separated list of any genres in the set of available genre seeds.  
  Up to 5 seed values may be provided in any combination of seedArtists, seedTracks and seedGenres.  
  Note: only required if seedArtists and seedTracks are not set.  
  Example: `classical,country`

* `seed_tracks` (string)  
  A comma separated list of Spotify IDs for a seed track.  
  Up to 5 seed values may be provided in any combination of seedArtists, seedTracks and seedGenres.  
  Note: only required if seedArtists and seedGenres are not set.  
  Example: `0c6xIDDpzE81m2q797ordA`  

* `min_acousticness` | `max_acousticness` | `target_acousticness` (number)  
  Restrict results to only those tracks whose acousticness level is greater than | less than | equal to the specified value.  
  Range: `0` - `1`

* `min_danceability` | `max_danceability` | `target_danceability` (number)  
  Restrict results to only those tracks whose danceability level is greater than | less than | equal to the specified value.  
  Range: `0` - `1` 

* `min_duration_ms` | `max_duration_ms` | `target_duration_ms` (number)  
  Restrict results to only those tracks whose duration is greater than | less than | equal to the specified value in milliseconds.  

* `min_energy` | `max_energy` | `target_energy` (number)  
  Restrict results to only those tracks whose energy level is greater than | less than | equal to the specified value.  
  Range: `0` - `1`  

* `min_instrumentalness` | `max_instrumentalness` | `target_instrumentalness` (number)  
  Restrict results to only those tracks whose instrumentalness level is greater than | less than | equal to the specified value.  
  Range: `0` - `1`  

* `min_key` | `max_key` | `target_key` (number)  
  Restrict results to only those tracks whose key level is greater than | less than | equal to the specified value.  
  Range: `0` - `11`  

* `min_liveness` | `max_liveness` | `target_liveness` (number)  
  Restrict results to only those tracks whose liveness level is greater than | less than | equal to the specified value.  
  Range: `0` - `1`  

* `min_loudness` | `max_loudness` | `target_loudness` (number)  
  Restrict results to only those tracks whose loudness level is greater than | less than | equal to the specified value.  

* `min_mode` | `max_mode` | `target_mode` (number)  
  Restrict results to only those tracks whose mode level is greater than | less than | equal to the specified value.  
  Range: `0` - `1`  

* `min_popularity` | `max_popularity` | `target_popularity` (number)  
  Restrict results to only those tracks whose popularity level is greater than | less than | equal to the specified value.  
  Range: `0` - `100`  

* `min_speechiness` | `max_speechiness` | `target_speechiness` (number)  
  Restrict results to only those tracks whose speechiness level is greater than | less than | equal to the specified value.  
  Range: `0` - `1`  

* `min_tempo` | `max_tempo` | `target_tempo` (number)  
  Restrict results to only those tracks with a tempo greater than | less than | equal to the specified number of beats per minute.  

* `min_time_signature` | `max_time_signature` | `target_time_signature` (number)  
  Restrict results to only those tracks whose time signature is greater than | less than | equal to the specified value.  
  Maximum value: 11

* `min_valence` | `max_valence` | `target_valence` (number)  
  Restrict results to only those tracks whose valence level is greater than | less than | equal to the specified value.  
  Range: `0` - `1`  

_YAML Example_  
The following tries to document some examples of user presets that utilize the track recommendations functionality.  
```
userPresets:

  - name: I Wanna Rock!
    subtitle: Rocking Recommendations
    image_url: https://t.scdn.co/images/728ed47fc1674feb95f7ac20236eb6d7.jpeg
    type: recommendations
    recommendations:
      seed_genres: rock,hard-rock,rock-n-roll
      min_loudness: -9.201
      min_time_signature: 4
      min_energy: 0.975

  - name: I Wanna Wind Down
    subtitle: Piano
    image_url: https://t.scdn.co/images/728ed47fc1674feb95f7ac20236eb6d7.jpeg
    type: recommendations
    recommendations:
      seed_artists: 3jdODvx7rIdq0UGU7BOVR3
      seed_genres: piano
      min_energy: 0.175

  - name: I Wanna Wind Down
    subtitle: Acoustic Guitar
    image_url: https://t.scdn.co/images/728ed47fc1674feb95f7ac20236eb6d7.jpeg
    type: recommendations
    recommendations:
      seed_artists: 3jdODvx7rIdq0UGU7BOVR3
      seed_genres: guitar
      max_acousticness: 0.15
      max_energy: 0.175

  - name: I Wanna Wind Down
    subtitle: Country Acoustic
    image_url: https://t.scdn.co/images/728ed47fc1674feb95f7ac20236eb6d7.jpeg
    type: recommendations
    recommendations:
      seed_genres: country
      max_speechiness: 0.225
      max_energy: 0.325
```

## Recently Played Section Options

These options control the look and feel of the Recently Played section of the card.

### How it Looks

<img src="images/config/editor_recents.png?v01_20241024">

### `recentBrowserTitle`
Title displayed at the top of the section.

- type: string
- required: false
- default: none

Omit this parameter to hide the title display area.  

This value supports [Title Formatter Options](#title-formatter-options).

_YAML Example_  
Display the specified text along with the number of media list items found.  
Renders the following:  `Recently Played by Todd L (25 items)`
```
recentBrowserTitle: Recently Played by {player.sp_user_display_name} ({medialist.filteritemcount} items)
```  

### `recentBrowserSubTitle`
Sub-title displayed at the top of the section.

- type: string
- required: false
- default: none

Omit this parameter to hide the sub-title display area.  

This value supports [Title Formatter Options](#title-formatter-options).

_YAML Example_  
Display the specified text.  
Renders the following:  `click a tile item to play the content; click-hold for actions`
```
recentBrowserSubTitle: click a tile item to play the content; click-hold for actions
```  

### `recentBrowserItemsPerRow`
Number of items to display in a single row of the section browser media list.

- type: integer
- required: false
- default: 4
- range: 1 - 6

Use a value of 1 to display the items as a vertical list.  
Use a value of more than 1 to display the items in a horizontal list.

_YAML Example_  
```
recentBrowserItemsPerRow: 4
```  

### `recentBrowserItemsHideTitle`
Hide title displayed for the section browser media list items.

- type: boolean
- required: false
- default: false

If the Title is hidden, then the sub-title is also hidden.

_YAML Example_  
```
recentBrowserItemsHideTitle: false
```  

### `recentBrowserItemsHideSubTitle`
Hide sub-title displayed for the section browser media list items.

- type: boolean
- required: false
- default: false

_YAML Example_  
```
recentBrowserItemsHideSubTitle: true
```  

### `recentBrowserItemsRefreshOnEntry`
Enables / disables automatic refresh for the section browser media list items.  If disabled, the previously queried media list information is retrieved from the browser cache.

- type: boolean
- required: false
- default: false

_YAML Example_  
```
recentBrowserItemsRefreshOnEntry: true
```  


## Playlist Favorites Section Options

These options control the look and feel of the Playlist Favorites section of the card.

### How it Looks

<img src="images/config/editor_playlists.png?v01_20250313">

### `playlistFavBrowserTitle`
Title displayed at the top of the section.

- type: string
- required: false
- default: none

Omit this parameter to hide the title display area.  

This value supports [Title Formatter Options](#title-formatter-options).

_YAML Example_  
Display the specified text along with the number of media list items found.  
Renders the following:  `Playlist Favorites for Todd L (35 items)`
```
playlistFavBrowserTitle: Playlist Favorites for {player.sp_user_display_name} ({medialist.filteritemcount} items)
```  

### `playlistFavBrowserSubTitle`
Sub-title displayed at the top of the section.

- type: string
- required: false
- default: none

Omit this parameter to hide the sub-title display area.  

This value supports [Title Formatter Options](#title-formatter-options).

_YAML Example_  
Display the specified text.  
Renders the following:  `click a tile item to play the content; click-hold for actions`
```
playlistFavBrowserSubTitle: click a tile item to play the content; click-hold for actions
```  

### `playlistFavBrowserItemsLimit`
Maximum number of items to be returned by the Playlist Favorites media browser.
A larger value will yield a slower response; a smaller value will yield a faster response.

- type: integer
- required: false
- default: 200
- range: 1 - 1000

_YAML Example_  
```
playlistFavBrowserItemsLimit: 100
```  

### `playlistFavBrowserItemsPerRow`
Number of items to display in a single row of the section browser media list.

- type: integer
- required: false
- default: 4
- range: 1 - 6

Use a value of 1 to display the items as a vertical list.  
Use a value of more than 1 to display the items in a horizontal list.

_YAML Example_  
```
playlistFavBrowserItemsPerRow: 4
```  

### `playlistFavBrowserItemsHideTitle`
Hide title displayed for the section browser media list items.

- type: boolean
- required: false
- default: false

If the Title is hidden, then the sub-title is also hidden.

_YAML Example_  
```
playlistFavBrowserItemsHideTitle: false
```  

### `playlistFavBrowserItemsHideSubTitle`
Hide sub-title displayed for the section browser media list items.

- type: boolean
- required: false
- default: false

_YAML Example_  
```
playlistFavBrowserItemsHideSubTitle: true
```  

### `playlistFavBrowserItemsRefreshOnEntry`
Enables / disables automatic refresh for the section browser media list items.  If disabled, the previously queried media list information is retrieved from the browser cache.

- type: boolean
- required: false
- default: false

_YAML Example_  
```
playlistFavBrowserItemsRefreshOnEntry: true
```  

### `playlistFavBrowserItemsSortTitle`
True to sort displayed media browser item titles by name; otherwise, False to display them in the order returned from the Spotify Web API. 

- type: boolean
- required: false
- default: false

_YAML Example_  
```
playlistFavBrowserItemsSortTitle: true
```  

### `playlistFavBrowserShuffleOnPlay`
True to enable shuffle prior to starting play of the context; otherwise, False to start the context with the current shuffle mode.  

Note that if False, this will NOT disable shuffle mode prior to start of play - it will simply use the current shuffle mode setting.

- type: boolean
- required: false
- default: false

_YAML Example_  
```
playlistFavBrowserShuffleOnPlay: true
```  


## Album Favorites Section Options

These options control the look and feel of the Album Favorites section of the card.

### How it Looks

<img src="images/config/editor_albums.png?v01_20250313">

### `albumFavBrowserTitle`
Title displayed at the top of the section.

- type: string
- required: false
- default: none

Omit this parameter to hide the title display area.  

This value supports [Title Formatter Options](#title-formatter-options).

_YAML Example_  
Display the specified text along with the number of media list items found.  
Renders the following:  `Album Favorites for Todd L (35 items)`
```
albumFavBrowserTitle: Album Favorites for {player.sp_user_display_name} ({medialist.filteritemcount} items)
```  

### `albumFavBrowserSubTitle`
Sub-title displayed at the top of the section.

- type: string
- required: false
- default: none

Omit this parameter to hide the sub-title display area.  

This value supports [Title Formatter Options](#title-formatter-options).

_YAML Example_  
Display the specified text.  
Renders the following:  `click a tile item to play the content; click-hold for actions`
```
albumFavBrowserSubTitle: click a tile item to play the content; click-hold for actions
```  

### `albumFavBrowserItemsLimit`
Maximum number of items to be returned by the Album Favorites media browser.
A larger value will yield a slower response; a smaller value will yield a faster response.

- type: integer
- required: false
- default: 200
- range: 1 - 1000

_YAML Example_  
```
albumFavBrowserItemsLimit: 100
```  

### `albumFavBrowserItemsPerRow`
Number of items to display in a single row of the section browser media list.

- type: integer
- required: false
- default: 4
- range: 1 - 6

Use a value of 1 to display the items as a vertical list.  
Use a value of more than 1 to display the items in a horizontal list.

_YAML Example_  
```
albumFavBrowserItemsPerRow: 4
```  

### `albumFavBrowserItemsHideTitle`
Hide title displayed for the section browser media list items.

- type: boolean
- required: false
- default: false

If the Title is hidden, then the sub-title is also hidden.

_YAML Example_  
```
albumFavBrowserItemsHideTitle: false
```  

### `albumFavBrowserItemsHideSubTitle`
Hide sub-title displayed for the section browser media list items.

- type: boolean
- required: false
- default: false

_YAML Example_  
```
albumFavBrowserItemsHideSubTitle: true
```  

### `albumFavBrowserItemsRefreshOnEntry`
Enables / disables automatic refresh for the section browser media list items.  If disabled, the previously queried media list information is retrieved from the browser cache.

- type: boolean
- required: false
- default: false

_YAML Example_  
```
albumFavBrowserItemsRefreshOnEntry: true
```  

### `albumFavBrowserItemsSortTitle`
True to sort displayed media browser item titles by name; otherwise, False to display them in the order returned from the Spotify Web API. 

- type: boolean
- required: false
- default: false

_YAML Example_  
```
albumFavBrowserItemsSortTitle: true
```  

### `albumFavBrowserShuffleOnPlay`
True to enable shuffle prior to starting play of the context; otherwise, False to start the context with the current shuffle mode.  

Note that if False, this will NOT disable shuffle mode prior to start of play - it will simply use the current shuffle mode setting.

- type: boolean
- required: false
- default: false

_YAML Example_  
```
albumFavBrowserShuffleOnPlay: true
```  


## Artist Favorites Section Options

These options control the look and feel of the Artist Favorites section of the card.

### How it Looks

<img src="images/config/editor_artists.png?v01_20250313">

### `artistFavBrowserTitle`
Title displayed at the top of the section.

- type: string
- required: false
- default: none

Omit this parameter to hide the title display area.  

This value supports [Title Formatter Options](#title-formatter-options).

_YAML Example_  
Display the specified text along with the number of media list items found.  
Renders the following:  `Artist Favorites for Todd L (35 items)`
```
artistFavBrowserTitle: Artist Favorites for {player.sp_user_display_name} ({medialist.filteritemcount} items)
```  

### `artistFavBrowserSubTitle`
Sub-title displayed at the top of the section.

- type: string
- required: false
- default: none

Omit this parameter to hide the sub-title display area.  

This value supports [Title Formatter Options](#title-formatter-options).

_YAML Example_  
Display the specified text.  
Renders the following:  `click a tile item to play the content; click-hold for actions`
```
artistFavBrowserSubTitle: click a tile item to play the content; click-hold for actions
```  

### `artistFavBrowserItemsLimit`
Maximum number of items to be returned by the Artist Favorites media browser.
A larger value will yield a slower response; a smaller value will yield a faster response.

- type: integer
- required: false
- default: 200
- range: 1 - 1000

_YAML Example_  
```
artistFavBrowserItemsLimit: 100
```  

### `artistFavBrowserItemsPerRow`
Number of items to display in a single row of the section browser media list.

- type: integer
- required: false
- default: 4
- range: 1 - 6

Use a value of 1 to display the items as a vertical list.  
Use a value of more than 1 to display the items in a horizontal list.

_YAML Example_  
```
artistFavBrowserItemsPerRow: 4
```  

### `artistFavBrowserItemsHideTitle`
Hide title displayed for the section browser media list items.

- type: boolean
- required: false
- default: false

If the Title is hidden, then the sub-title is also hidden.

_YAML Example_  
```
artistFavBrowserItemsHideTitle: false
```  

### `artistFavBrowserItemsHideSubTitle`
Hide sub-title displayed for the section browser media list items.

- type: boolean
- required: false
- default: false

_YAML Example_  
```
artistFavBrowserItemsHideSubTitle: true
```  

### `artistFavBrowserItemsRefreshOnEntry`
Enables / disables automatic refresh for the section browser media list items.  If disabled, the previously queried media list information is retrieved from the browser cache.

- type: boolean
- required: false
- default: false

_YAML Example_  
```
artistFavBrowserItemsRefreshOnEntry: true
```  

### `artistFavBrowserItemsSortTitle`
True to sort displayed media browser item titles by name; otherwise, False to display them in the order returned from the Spotify Web API. 

- type: boolean
- required: false
- default: false

_YAML Example_  
```
artistFavBrowserItemsSortTitle: true
```  

### `artistFavBrowserShuffleOnPlay`
True to enable shuffle prior to starting play of the context; otherwise, False to start the context with the current shuffle mode.  

Note that if False, this will NOT disable shuffle mode prior to start of play - it will simply use the current shuffle mode setting.

- type: boolean
- required: false
- default: false

_YAML Example_  
```
artistFavBrowserShuffleOnPlay: true
```  


## Track Favorites Section Options

These options control the look and feel of the Track Favorites section of the card.

### How it Looks

<img src="images/config/editor_tracks.png?v01_20241210">

### `trackFavBrowserTitle`
Title displayed at the top of the section.

- type: string
- required: false
- default: none

Omit this parameter to hide the title display area.  

This value supports [Title Formatter Options](#title-formatter-options).

_YAML Example_  
Display the specified text along with the number of media list items found.  
Renders the following:  `Track Favorites for Todd L (35 items)`
```
trackFavBrowserTitle: Track Favorites for {player.sp_user_display_name} ({medialist.filteritemcount} items)
```  

### `trackFavBrowserSubTitle`
Sub-title displayed at the top of the section.

- type: string
- required: false
- default: none

Omit this parameter to hide the sub-title display area.  

This value supports [Title Formatter Options](#title-formatter-options).

_YAML Example_  
Display the specified text.  
Renders the following:  `click a tile item to play the content; click-hold for actions`
```
trackFavBrowserSubTitle: click a tile item to play the content; click-hold for actions
```  

### `trackFavBrowserItemsLimit`
Maximum number of items to be returned by the Track Favorites media browser.
A larger value will yield a slower response; a smaller value will yield a faster response.

- type: integer
- required: false
- default: 200
- range: 1 - 1000

_YAML Example_  
```
trackFavBrowserItemsLimit: 100
```  

### `trackFavBrowserItemsPerRow`
Number of items to display in a single row of the section browser media list.

- type: integer
- required: false
- default: 4
- range: 1 - 6

Use a value of 1 to display the items as a vertical list.  
Use a value of more than 1 to display the items in a horizontal list.

_YAML Example_  
```
trackFavBrowserItemsPerRow: 4
```  

### `trackFavBrowserItemsHideTitle`
Hide title displayed for the section browser media list items.

- type: boolean
- required: false
- default: false

If the Title is hidden, then the sub-title is also hidden.

_YAML Example_  
```
trackFavBrowserItemsHideTitle: false
```  

### `trackFavBrowserItemsHideSubTitle`
Hide sub-title displayed for the section browser media list items.

- type: boolean
- required: false
- default: false

_YAML Example_  
```
trackFavBrowserItemsHideSubTitle: true
```  

### `trackFavBrowserItemsRefreshOnEntry`
Enables / disables automatic refresh for the section browser media list items.  If disabled, the previously queried media list information is retrieved from the browser cache.

- type: boolean
- required: false
- default: false

_YAML Example_  
```
trackFavBrowserItemsRefreshOnEntry: true
```  

### `trackFavBrowserItemsSortTitle`
True to sort displayed media browser item titles by name; otherwise, False to display them in the order returned from the Spotify Web API. 

- type: boolean
- required: false
- default: false

_YAML Example_  
```
trackFavBrowserItemsSortTitle: true
```  

### `trackFavBrowserShuffleOnPlay`
True to enable shuffle prior to starting play of track favorites; otherwise, False to start the context with the current shuffle mode.  

Note that if False, this will NOT disable shuffle mode prior to start of play - it will simply use the current shuffle mode setting.

- type: boolean
- required: false
- default: false

_YAML Example_  
```
trackFavBrowserShuffleOnPlay: true
```  


## Audiobook Favorites Section Options

These options control the look and feel of the Audiobook Favorites section of the card.

### How it Looks

<img src="images/config/editor_audiobooks.png?v01_20241210">

### `audiobookFavBrowserTitle`
Title displayed at the top of the section.

- type: string
- required: false
- default: none

Omit this parameter to hide the title display area.  

This value supports [Title Formatter Options](#title-formatter-options).

_YAML Example_  
Display the specified text along with the number of media list items found.  
Renders the following:  `Audiobook Favorites for Todd L (35 items)`
```
audiobookFavBrowserTitle: Audiobook Favorites for {player.sp_user_display_name} ({medialist.filteritemcount} items)
```  

### `audiobookFavBrowserSubTitle`
Sub-title displayed at the top of the section.

- type: string
- required: false
- default: none

Omit this parameter to hide the sub-title display area.  

This value supports [Title Formatter Options](#title-formatter-options).

_YAML Example_  
Display the specified text.  
Renders the following:  `click a tile item to play the content; click-hold for actions`
```
audiobookFavBrowserSubTitle: click a tile item to play the content; click-hold for actions
```  

### `audiobookFavBrowserItemsLimit`
Maximum number of items to be returned by the Audiobook Favorites media browser.
A larger value will yield a slower response; a smaller value will yield a faster response.

- type: integer
- required: false
- default: 200
- range: 1 - 1000

_YAML Example_  
```
audiobookFavBrowserItemsLimit: 100
```  

### `audiobookFavBrowserItemsPerRow`
Number of items to display in a single row of the section browser media list.

- type: integer
- required: false
- default: 4
- range: 1 - 6

Use a value of 1 to display the items as a vertical list.  
Use a value of more than 1 to display the items in a horizontal list.

_YAML Example_  
```
audiobookFavBrowserItemsPerRow: 4
```  

### `audiobookFavBrowserItemsHideTitle`
Hide title displayed for the section browser media list items.

- type: boolean
- required: false
- default: false

If the Title is hidden, then the sub-title is also hidden.

_YAML Example_  
```
audiobookFavBrowserItemsHideTitle: false
```  

### `audiobookFavBrowserItemsHideSubTitle`
Hide sub-title displayed for the section browser media list items.

- type: boolean
- required: false
- default: false

_YAML Example_  
```
audiobookFavBrowserItemsHideSubTitle: true
```  

### `audiobookFavBrowserItemsRefreshOnEntry`
Enables / disables automatic refresh for the section browser media list items.  If disabled, the previously queried media list information is retrieved from the browser cache.

- type: boolean
- required: false
- default: false

_YAML Example_  
```
audiobookFavBrowserItemsRefreshOnEntry: true
```  

### `audiobookFavBrowserItemsSortTitle`
True to sort displayed media browser item titles by name; otherwise, False to display them in the order returned from the Spotify Web API. 

- type: boolean
- required: false
- default: false

_YAML Example_  
```
audiobookFavBrowserItemsSortTitle: true
```  


## Episode Favorites Section Options

These options control the look and feel of the Episode Favorites section of the card.

### How it Looks

<img src="images/config/editor_episodes.png?v01_20241210">

### `episodeFavBrowserTitle`
Title displayed at the top of the section.

- type: string
- required: false
- default: none

Omit this parameter to hide the title display area.  

This value supports [Title Formatter Options](#title-formatter-options).

_YAML Example_  
Display the specified text along with the number of media list items found.  
Renders the following:  `Episode Favorites for Todd L (35 items)`
```
episodeFavBrowserTitle: Episode Favorites for {player.sp_user_display_name} ({medialist.filteritemcount} items)
```  

### `episodeFavBrowserSubTitle`
Sub-title displayed at the top of the section.

- type: string
- required: false
- default: none

Omit this parameter to hide the sub-title display area.  

This value supports [Title Formatter Options](#title-formatter-options).

_YAML Example_  
Display the specified text.  
Renders the following:  `click a tile item to play the content; click-hold for actions`
```
episodeFavBrowserSubTitle: click a tile item to play the content; click-hold for actions
```  

### `episodeFavBrowserItemsLimit`
Maximum number of items to be returned by the Episode Favorites media browser.
A larger value will yield a slower response; a smaller value will yield a faster response.

- type: integer
- required: false
- default: 200
- range: 1 - 1000

_YAML Example_  
```
episodeFavBrowserItemsLimit: 100
```  

### `episodeFavBrowserItemsPerRow`
Number of items to display in a single row of the section browser media list.

- type: integer
- required: false
- default: 4
- range: 1 - 6

Use a value of 1 to display the items as a vertical list.  
Use a value of more than 1 to display the items in a horizontal list.

_YAML Example_  
```
episodeFavBrowserItemsPerRow: 4
```  

### `episodeFavBrowserItemsHideTitle`
Hide title displayed for the section browser media list items.

- type: boolean
- required: false
- default: false

If the Title is hidden, then the sub-title is also hidden.

_YAML Example_  
```
episodeFavBrowserItemsHideTitle: false
```  

### `episodeFavBrowserItemsHideSubTitle`
Hide sub-title displayed for the section browser media list items.

- type: boolean
- required: false
- default: false

_YAML Example_  
```
episodeFavBrowserItemsHideSubTitle: true
```  

### `episodeFavBrowserItemsRefreshOnEntry`
Enables / disables automatic refresh for the section browser media list items.  If disabled, the previously queried media list information is retrieved from the browser cache.

- type: boolean
- required: false
- default: false

_YAML Example_  
```
episodeFavBrowserItemsRefreshOnEntry: true
```  

### `episodeFavBrowserItemsSortTitle`
True to sort displayed media browser item titles by name; otherwise, False to display them in the order returned from the Spotify Web API. 

- type: boolean
- required: false
- default: false

_YAML Example_  
```
episodeFavBrowserItemsSortTitle: true
```  


## Show Favorites Section Options

These options control the look and feel of the Show Favorites section of the card.

### How it Looks

<img src="images/config/editor_shows.png?v01_20241210">

### `showFavBrowserTitle`
Title displayed at the top of the section.

- type: string
- required: false
- default: none

Omit this parameter to hide the title display area.  

This value supports [Title Formatter Options](#title-formatter-options).

_YAML Example_  
Display the specified text along with the number of media list items found.  
Renders the following:  `Show Favorites for Todd L (35 items)`
```
showFavBrowserTitle: Show Favorites for {player.sp_user_display_name} ({medialist.filteritemcount} items)
```  

### `showFavBrowserSubTitle`
Sub-title displayed at the top of the section.

- type: string
- required: false
- default: none

Omit this parameter to hide the sub-title display area.  

This value supports [Title Formatter Options](#title-formatter-options).

_YAML Example_  
Display the specified text.  
Renders the following:  `click a tile item to play the content; click-hold for actions`
```
showFavBrowserSubTitle: click a tile item to play the content; click-hold for actions
```  

### `showFavBrowserItemsLimit`
Maximum number of items to be returned by the Show Favorites media browser.
A larger value will yield a slower response; a smaller value will yield a faster response.

- type: integer
- required: false
- default: 200
- range: 1 - 1000

_YAML Example_  
```
showFavBrowserItemsLimit: 100
```  

### `showFavBrowserItemsPerRow`
Number of items to display in a single row of the section browser media list.

- type: integer
- required: false
- default: 4
- range: 1 - 6

Use a value of 1 to display the items as a vertical list.  
Use a value of more than 1 to display the items in a horizontal list.

_YAML Example_  
```
showFavBrowserItemsPerRow: 4
```  

### `showFavBrowserItemsHideTitle`
Hide title displayed for the section browser media list items.

- type: boolean
- required: false
- default: false

If the Title is hidden, then the sub-title is also hidden.

_YAML Example_  
```
showFavBrowserItemsHideTitle: false
```  

### `showFavBrowserItemsHideSubTitle`
Hide sub-title displayed for the section browser media list items.

- type: boolean
- required: false
- default: false

_YAML Example_  
```
showFavBrowserItemsHideSubTitle: true
```  

### `showFavBrowserItemsRefreshOnEntry`
Enables / disables automatic refresh for the section browser media list items.  If disabled, the previously queried media list information is retrieved from the browser cache.

- type: boolean
- required: false
- default: false

_YAML Example_  
```
showFavBrowserItemsRefreshOnEntry: true
```  

### `showFavBrowserItemsSortTitle`
True to sort displayed media browser item titles by name; otherwise, False to display them in the order returned from the Spotify Web API. 

- type: boolean
- required: false
- default: false

_YAML Example_  
```
showFavBrowserItemsSortTitle: true
```  


## Search Media Section Options

These options control the look and feel of the Search Favorites section of the card.

### How it Looks

<img src="images/config/editor_search.png?v01_20250313">

### `searchMediaBrowserTitle`
Title displayed at the top of the section.

- type: string
- required: false
- default: none

Omit this parameter to hide the title display area.  

This value supports [Title Formatter Options](#title-formatter-options).

_YAML Example_  
Display the specified text along with the number of media list items found.  
Renders the following:  `Search Favorites for Todd L (35 items)`
```
searchMediaBrowserTitle: Search Favorites for {player.sp_user_display_name} ({medialist.filteritemcount} items)
```  

### `searchMediaBrowserSubTitle`
Sub-title displayed at the top of the section.

- type: string
- required: false
- default: none

Omit this parameter to hide the sub-title display area.  

This value supports [Title Formatter Options](#title-formatter-options).

_YAML Example_  
Display the specified text.  
Renders the following:  `click a tile item to play the content; click-hold for actions`
```
searchMediaBrowserSubTitle: click a tile item to play the content; click-hold for actions
```  

### `searchMediaBrowserSearchTypes`
Search media types to enable; unchecked items will not be shown in the "Search for ..." dropdown list.  Values are case-sensitive.

- type: string array
- required: false
- default: `[]`  (all sections enabled)

The following values are allowed:
- `Albums` Album searching enabled.
- `Artists` Artist searching enabled.
- `AudioBooks` AudioBook searching enabled.
- `Episodes` Episode searching enabled.
- `Playlists` Playlist searching enabled.
- `Shows` Show searching enabled.
- `Tracks` Track searching enabled.

All types are enabled if no item values are checkedd.

_YAML Example - All Search Types_  
This will enable all search types.
```
searchMediaBrowserSearchTypes:
  - Albums
  - Artists
  - AudioBooks
  - Episodes
  - Playlists
  - Shows
  - Tracks
```  

### `searchMediaBrowserSearchLimit`
Maximum number of items to be returned by the search via the Search media browser section form.

- type: integer
- required: false
- default: 50
- range: 1 - 1000

Note that Spotify Web API automatically limits you to 1,000 max entries per type that can
be returned with a search.

_YAML Example_  
```
searchMediaBrowserSearchLimit: 150
```  

### `searchMediaBrowserUseDisplaySettings`
Use search display settings when displaying results.  
If true, the search type values will be used for the ItemsPerRow, HideTitle, and HideSubTitle values.  
If false, the media type values will be used for the ItemsPerRow, HideTitle, and HideSubTitle values.  

- type: boolean
- required: false
- default: false

_YAML Example_  
```
searchMediaBrowserUseDisplaySettings: false
```  

### `searchMediaBrowserItemsPerRow`
Number of items to display in a single row of the section browser media list.

- type: integer
- required: false
- default: 4
- range: 1 - 6

Use a value of 1 to display the items as a vertical list.  
Use a value of more than 1 to display the items in a horizontal list.

_YAML Example_  
```
searchMediaBrowserItemsPerRow: 4
```  

### `searchMediaBrowserItemsHideTitle`
Hide title displayed for the section browser media list items.

- type: boolean
- required: false
- default: false

If the Title is hidden, then the sub-title is also hidden.

_YAML Example_  
```
searchMediaBrowserItemsHideTitle: false
```  

### `searchMediaBrowserItemsHideSubTitle`
Hide sub-title displayed for the section browser media list items.

- type: boolean
- required: false
- default: false

_YAML Example_  
```
searchMediaBrowserItemsHideSubTitle: true
```  

### `searchMediaBrowserItemsSortTitle`
True to sort displayed media browser item titles by name; otherwise, False to display them in the order returned from the Spotify Web API. 

- type: boolean
- required: false
- default: false

_YAML Example_  
```
searchMediaBrowserItemsSortTitle: true
```  

### `searchMediaBrowserQueueSelection`
True to add track / episode to play queue when search result is clicked; Otherwise, false to play the track / episode immediately when track search result is clicked.

This option only affects track and episode search results - all other search result types (e.g. playlist, albums, artists, etc) cannot be added to the player queue, and will play immediately when the search result is clicked.

- type: boolean
- required: false
- default: false

_YAML Example_  
```
searchMediaBrowserQueueSelection: true
```  


## Manual Configuration Options

These options are configured manually by clicking on the `Show Code Editor` button on the card editor form.

### `customImageUrls`
Collection of custom imageUrl's that can be displayed in various media browser displays.  This allows the user to override the image that is supplied by the media player service, as well as provide imageUrl's for items that do not contain an image. 

- type: array[title: imageurl]
- required: false
- default: none

Some things to keep in mind when adding entries:
- imageUrl titles are CaSe-SeNsItIvE.
- imageUrl titles can contain special characters, but they are removed under the covers for the comparison process.
- you can use "local" references for the imageUrl; any spaces in the filename are replaced with "%20".
- you can use home assistant brands for the imageUrl; "logo.png" reference is replaced with "icon.png".
- the "default" imageUrl title is used to supply an imageUrl for items that do not have an image.
- I would suggest creating a special directory under the HA configuration directory `www` folder for these custom images - e.g. `<config>/www/spotifyplus/customimages`.  The images in this location can then be easily referenced using the `/local/spotifyplus/customimages/filename.jpg` syntax in the configuration editor.

The value array is comprised of `title:value` sub-items:
- `title` is the media title to match on, or one of the special title values (see below).  Any special characters in the title are removed before comparison.  For example, if the media title is `LiGhT rAiLs *ੈ✩‧₊˚` you would specify `LiGhT rAiLs` for the title value.  

- `imageurl` is the url path to the cover art image.  This can reside in the `config\www\` folder, can be a Home Assistant Brands icon, or a direct url to an image hosted on the web.  For images found in the `/config/www/...`, just use a prefix of `/local/...` (see example below).

_YAML Example_  
Provide custom images for the following media titles:
- "My Private Playlist" - image in the Home Assistant config www folder location (e.g. `/config/www/spotifyplus/customimages/my_private_playlist.png`).
- "Daily Mix 1" - uses Home Assistant Brands repository image for SpotifyPlus (e.g. Spotify logo).
- "Daily Mix 2" - uses an external CDN url to the image (e.g. `https://i.scdn.co/image/ab67616d0000b2734bfd0e91bf806bc73d736cfd`).

```
customImageUrls:
  My Private Playlist: /local/spotifyplus/customimages/logo_spotify.png
  Daily Mix 1: https://brands.home-assistant.io/spotifyplus/icon.png
  Daily Mix 2: https://i.scdn.co/image/ab67616d0000b2734bfd0e91bf806bc73d736cfd
```  

The following special `customImageUrls` titles are also available:

- #### `customImageUrls - default`
  Specifies the media browser image to display when no image could be resolved.  This will apply to all sections, including the Player background image if one could not be resolved.  If a default custom image url is not specified, then a blank image is rendered.

  _YAML Example_  
  ```
  customImageUrls:
    default: /local/spotifyplus/customimages/default.png
  ```  
  _How it Looks_  
  <img src="images/ui/masonry/medialist_image_default.png?v01_20241025">   

- #### `customImageUrls - playerBackground`
  Specifies the Player section background image to use when the player is powered on.  This will override the entity_picture attribute of the media player; the background image will remain constant, and will not change as track / episodes change.

  _YAML Example_  
  ```
  customImageUrls:
    playerBackground: /local/spotifyplus/customimages/playerBackground.jpg
  ```  
  _How it Looks_  
  <img src="images/ui/masonry/player_customimages_background_static.png?v01_20241024">   

- #### `customImageUrls - playerIdleBackground`
  Specifies the Player section background image to use when the player state is idle.  
  
  You can also specify a value of `none` to display no image.  By default (if url is not supplied), the Spotify logo is displayed when the player is idle (or off).

  _YAML Example_  
  ```
  customImageUrls:
    playerIdleBackground: /local/spotifyplus/customimages/playerOffBackground.jpg
  ```  
  ```
  customImageUrls:
    playerIdleBackground: none
  ```  

- #### `customImageUrls - playerOffBackground`
  Specifies the Player section background image to use when the player is powered off.

  _YAML Example_  
  ```
  customImageUrls:
    playerOffBackground: /local/spotifyplus/customimages/playerIdleBackground.jpg
  ```  
  _How it Looks_  
  <img src="images/ui/masonry/player_customimages_state_off.png?v01_20241024">   

- #### `customImageUrls` for Devices
  You can also customize the images used for devices; just specify the device name in the list

  _YAML Example_  
  ```
  customImageUrls:
    Bose-ST10-1: /local/spotifyplus/customimages/device_bose_soundtouch_10.png
    Bose-ST10-2: /local/spotifyplus/customimages/device_bose_soundtouch_10.png
    Bose-ST10-3: /local/spotifyplus/customimages/device_bose_soundtouch_10.png
    Bose-ST10-4: /local/spotifyplus/customimages/device_bose_soundtouch_10.png
    Bose-ST300: /local/spotifyplus/customimages/device_bose_soundtouch_300.png
    Echo Dot 01: /local/spotifyplus/customimages/device_amazon_echo_dot.png
    GoLibrespot: /local/spotifyplus/customimages/device_librespot.png
    HAVM-SpotifyConnect: /local/spotifyplus/customimages/device_raspberrypi_04.png
    Nest Audio 01: /local/spotifyplus/customimages/device_google_nest.png
    Nest Group 01: /local/spotifyplus/customimages/device_google_nest_group.png
    Google Home 01: /local/spotifyplus/customimages/device_google_home_mini_gen1.png
    Google Group 01: /local/spotifyplus/customimages/device_google_home_mini_gen1_group.png
    Sonos 01: /local/spotifyplus/customimages/device_sonos_symfonisk.png?v1
    THLUCASI9: /local/spotifyplus/customimages/device_windows_logo.png
    iPhone: /local/spotifyplus/customimages/device_apple_iphone_16promax.png
  ```  
  _How it Looks_  
  <img src="images/ui/masonry/devices.png">   


## Theming Card Configuration Options

Theming options are documented in the [Theme Card Configuration Options](./Themes#card-configuration-options) wiki document.  


## Title Formatter Options

The following keywords can be specified in various title fields, and are replaced with equivalent values from various sources.

- Keywords related to playing media:
  - `{player.name}` media player name (e.g. "LivingRoom Soundbar").
  - `{player.friendly_name}` media player friendly name (e.g. "LivingRoom Soundbar").
  - `{player.media_album_name}` currently playing media content album name (e.g. "It Is Well").
  - `{player.media_artist}` currently playing media content artist (e.g. "Kutless").
  - `{player.media_title}` currently playing media content title (e.g. "What Faith Can Do").
  - `{player.media_track}` currently playing media content track (e.g. "What Faith Can Do").
  - `{player.state}` media player current state (e.g. "playing", "off", etc).
  - `{player.sp_context_uri}` Spotify uri for the currently playing context (e.g. "spotify:album:5ovMagVMhha9qq0OYDzXFm").  
  - `{player.sp_playlist_name}` Playlist name being played, if the current context is a playlist (e.g. "DJ").
  - `{player.sp_playlist_name_title}` Playlist name being played along with surrounding parenthesis (e.g. "(My Playlist Name)"), if the current context is a playlist.  If the playlist name is not known, then the keyword is replaced with an empty string (no parenthesis either).
  - `{player.sp_playlist_uri}` Playlist uri being played, if the current context is a playlist (e.g. "spotify:playlist:37i9dQZF1EYkqdzj48dyYq").
  - `{player.sp_item_type}`  Denotes the type of item being played: `track`, `podcast`, or `audiobook`.
  - `{player.sp_playing_type}`  The object type of the currently playing item, or null if nothing is playing.  If not null, it can be one of `track`, `episode`, `ad` or `unknown`.  
  - `{sp_track_is_explicit}`  True if the track / episode has explicit content; otherwise, false.

- Keywords related to active device:
  - `{player.source}` media player source name (e.g. "LivingRoom Soundbar").  This is also the Spotify Connect RemoteName of the selected source device.
  - `{player.source_noaccount}` same as `{player.source}` value.
  - `{player.sp_device_id}` Spotify device identifier that is currently active (e.g. "5d4931f9d0684b625d702eaa24137b2c1d99539c").
  - `{player.sp_device_name}` Spotify device name that is currently active (e.g. "Bose-ST10-2").

- Keywords related to active Spotify user account:
  - `{player.sp_user_country}` Country code for the active Spotify user account (e.g. "US").
  - `{player.sp_user_display_name}` Display name for the active Spotify user account (e.g. "Todd L").
  - `{player.sp_user_email}` Email address for the active Spotify user account (e.g. "youremail@gmail.com").
  - `{player.sp_user_has_web_player_credentials}` True if user has Spotify Web player Credentials configured for their Spotify user account; otherwise, false.
  - `{player.sp_user_id}` User-id for the active Spotify user account (e.g. "31l77fh76whjfr7987fhebpfhqke").
  - `{player.sp_user_product}` Product code for the active Spotify user account (e.g. "premium").
  - `{player.sp_user_uri}` Uri for the active Spotify user account (e.g. "spotify:user:31l77fh76whjfr7987fhebpfhqke").

- Keywords related to media list results:
  - `{medialist.lastupdatedon}` Date and Time the media list was last refreshed.
  - `{medialist.itemcount}` Number of items in the media list.
  - `{medialist.filteritemcount}` Number of filtered items in the media list.

For date field replacements, the JavaScript `toLocaleString()` method is used to return the formatted date using the current locale.

_YAML Example_  
Display the specified text along with the formatted date time of when the recently played media list was last updated on the device.  
Renders the following:  `last updated on 5/10/2024, 10:43:20 AM`
```
recentBrowserSubTitle: last updated on {medialist.lastupdatedon}
```  


## Debug Support
Use the following instructions to enable / disable debugging support.  If you are having problems with the card, the developers may ask you to enable debugging and capture the output.  

All debug messages are written to the browser console.

### Enable Debugging - Chrome
Use the following instructions to turn on debugging support for the card.

- Open the developer tools; press F12 or right-click on the page and select "Inspect".
- Open the console tab; in the developer tools, navigate to the "Console" tab.
- Ensure the `Verbose` option in `All Levels` settings is checked.
- Set the DEBUG environment variable: In the console, type the following command and press ENTER:  
  `localStorage.setItem('debug', 'spotifyplus-card:*');`
- Refresh the page to see the debug messages appear in the console.

### Disable Debugging - Chrome
Use the following instructions to turn off debugging support for the card.

- Open the developer tools; press F12 or right-click on the page and select "Inspect".
- Open the console tab; in the developer tools, navigate to the "Console" tab.
- Reset the DEBUG environment variable; in the console, type the following command and press ENTER:  
  `localStorage.setItem('debug', '');`
- Refresh the page to ensure no debug messages are logged.
