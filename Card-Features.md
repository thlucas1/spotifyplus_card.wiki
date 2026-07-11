Card features and functionality index.

* [Card Layout](#card-layout)  
* [Section Content](#section-content)  
  * [Album Favorites](#album-favorites-section)
  * [Artist Favorites](#artist-favorites-section)
  * [Audiobook Favorites](#audiobook-favorites-section)
  * [Devices](#devices-section)
  * [Player](#player-section)  
  * [Playlist Favorites](#playlist-favorites-section)
  * [Recently Played](#recently-played-section)
  * [Search Spotify Media](#search-spotify-media-section)
  * [Show Favorites](#show-favorites-section)
  * [Show Episode Favorites](#show-episode-favorites-section)
  * [Track Favorites](#track-favorites-section)
  * [User Presets](#user-presets-section)


### Card Layout

Card layout is comprised of header, content, and footer areas.  

#### Header Area

This area is used to display a title that represents the card as a whole (e.g. "SpotifyPlus Card UI").  When displayed in the player section, the background color is a gradient that will match the cover art displayed; otherwise, it's just the card background color.

The header will not be shown if the [title option](./Configuration-Options#title) is empty or not configured.

##### How It Looks
<img src="images/ui/card_header.png?v01_20241116">   

#### Content Area

This area is used to display selected section content.  Please refer to the [Section Content](#section-content) topic below for more details about the different sections.

#### Footer Area

This area is used to display section selection icons if multiple sections of the card are enabled.  
The footer will not be shown if only one section is selected.  When displayed in the player section, the background color is a gradient that will match the cover art displayed; otherwise, it's just the card background color.

##### How It Looks
<img src="images/ui/card_footer.png?v01_20241116">   

### Section Content

Sections are enabled / disabled via [Card Configuration](./Configuration-Options#sections) settings.  

Multiple sections can be enabled in the card, but only one section is displayed at a time in the content area.  A section is selected for display by clicking on its icon located in the footer area.  In most cases, the section content is not refreshed automatically when you switch to the section; use the section refresh button to refresh the content.

A single section can be enabled in the card, which will only show content for that section.  This configuration allows you to show the different sections next to each other (in a horizontal stack lets say) by adding multiple instances of the card with different sections enabled.

 By default, all sections of the card are enabled.

 The following are detailed explanations of the individual sections.

  * [Album Favorites](#album-favorites-section)
  * [Artist Favorites](#artist-favorites-section)
  * [Audiobook Favorites](#audiobook-favorites-section)
  * [Devices](#devices-section)
  * [Player](#player-section)  
  * [Playlist Favorites](#playlist-favorites-section)
  * [Recently Played](#recently-played-section)
  * [Search Spotify Media](#search-spotify-media-section)
  * [Show Favorites](#show-favorites-section)
  * [Show Episode Favorites](#show-episode-favorites-section)
  * [Track Favorites](#track-favorites-section)
  * [User Presets](#user-presets-section)


## Player Section

This section will display information about the media content that is currently playing, as well as the ability to control playback, adjust volume, mute, add / remove favorites, and more.

[Configuration options](./Configuration-Options#player-section-options) can be changed to hide / display individual controls, as well as set title and sub-title text with nowPlaying information.

#### How It Looks (Masonry Format)
<img src="images/ui/masonry/player_track.png?v01_20241215">   

The Player section is divided into 4 separate parts:  

  - A header area, used to display nowPlaying media information.  

    <img src="images/ui/player_header.png?v01_20241215">  

  - A body area, used to display action / information details.  

    <img src="images/ui/player_body.png?v01_20241116">  

  - A media controls area, used to display transport control buttons.  

    <img src="images/ui/player_controls.png?v01_20241116">  

  - A volume controls area, used to display volume and power control buttons.  

    <img src="images/ui/player_volume.png?v01_20241116">  

#### How It Works
The following controls are available for controlling playback: play / pause, next track, previous track, shuffle, repeat, and actions / information details.  Seek is also available via the progress bar.  The player controls area can be completely hidden, or individual control buttons can be shown / hidden as desired.

The following volume related controls are available: mute, and a slider control to adjust volume to any amount between 0 - 100 percent.  The volume controls area can be completely hidden, or individual control buttons can be shown / hidden as desired.

A power on / off button is also available to turn the media player on / off as desired.  When power off is selected, the underlying Spotify Player is placed in a paused state.

You can also control the background opacity of the header status area and the controls area.

The actions / information details control will display details about the playing track, audiobook chapter, or podcast show episode.  It will also allow you to add / remove favorites based on the playing media context.

#### Actions / Information Details - Track (Masonry Format)  
<img src="images/ui/masonry/player_track_actions.png?v01_20241215">   

Track information details displayed include the track name, the album name, the artist name, track #, it's duration, when the track was released, etc.  Note that only the first artist name is listed, in the event the track has multiple artists defined.

You can also add / remove track favorite, add / remove album favorite, and add / remove artist favorite.  You can also click the icon image preceding the track / album / artist name, which will open up a web-browser tab to the Spotify content page.

Click any of the actions icons (e.g. `...`) to display more action items for the Track, Album, and Artist.

#### Actions / Information Details - Podcast Episode (Masonry Format)
<img src="images/ui/masonry/player_show_actions.png?v01_20241215">   

Podcast episode details displayed include the podcast episode name, podcast show name, episode release date, duration, etc.  

For podcast episodes, you can add / remove podcast episode favorite, and add / remove podcast show favorite.  You can also click the icon image preceding the podcast episode / podcast show name, which will open up a web-browser tab to the Spotify content page.

Click any of the actions icons (e.g. `...`) to display more action items for the Podcast Show and Episode.

#### Actions / Information Details - Audiobook Chapter (Masonry Format)
<img src="images/ui/masonry/player_audiobook_actions.png?v01_20241215">   

Audiobook chapter details displayed include the audiobook chapter name, audiobook name, chapter release date, duration, authors, the publisher, narrators, etc.  

For audiobook chapters, you can add / remove audiobook favorite, and add / remove audiobook chapter favorite.  You can also click the icon image preceding the audiobook chapter / audiobook name, which will open up a web-browser tab to the Spotify content page.

Click any of the actions icons (e.g. `...`) to display more action items for the Audiobook and Chapter.

#### Player Queue Information - Tracks (Masonry Format)
<img src="images/ui/masonry/player_queue_info_tracks.png?v01_20241030">   

Queue information details include the queue position, title, and artist name.  You can also click the icon image preceding the title, which will play the selected item.  

#### Player Queue Information - Podcasts (Masonry Format)
<img src="images/ui/masonry/player_queue_info_podcasts.png?v01_20241030">   

Queue information details include the queue position, title, and show name.  You can also click the icon image preceding the title, which will play the selected item.  

> [!CAUTION]
> This feature is not available without a Spotify Premium membership.  A `Forbidden` error will be returned if not a premium user.

#### Player Section Custom Images (Masonry Format)
Custom images can be specified for the player background image when the player is in various states.  Please refer to the [`customImageUrls`](./Configuration-Options#customimageurls) configuration options for more details.

- [`customImageUrls - playerBackground`](./Configuration-Options#customimageurls---playerbackground) configuration option specifies the Player section background image to use when the player is powered on.  This will override the entity_picture attribute of the media player; the background image will remain constant, and will not change as track / episodes change.  
  <img src="images/ui/masonry/player_customimages_background_static.png?v01_20241116">   

- [`customImageUrls - playerOffBackground`](./Configuration-Options#customimageurls---playeroffbackground) configuration option specifies the Player section background image to use when the player is powered off.  
  <img src="images/ui/masonry/player_customimages_state_off.png?v01_20241116">   

#### Player Section Minimized On Idle (Masonry Format)
The player can automatically minimize itself when it is turned off (e.g. `state=off`) or when it is not playing anything (e.g. `state=idle`).  

The [`playerMinimizeOnIdle`](./Configuration-Options#playerminimizeonidle) configuration option controls this behavior.  Custom images can be specified for the player background image when the player is minimized as well.  Please refer to the [`customImageUrls`](./Configuration-Options#customimageurls) configuration options for more details.

[Theming options](./Themes#theme-variables---player-section) can also be used to control the font-size and color of the title text, as well as the size of the control icons.  
  <img src="images/ui/masonry/player_minimized_off_idle.png?v01_20250326">   

All of the above backgrounds were downloaded from [pixabay.com](https://pixabay.com).
- [clef-grades-love-heart-music](https://pixabay.com/illustrations/clef-grades-love-heart-music-593912/)
- [background-scrapbooking-paper-music](https://pixabay.com/illustrations/background-scrapbooking-paper-music-1986035/)
- [wave-metallic-abstract-blue](https://pixabay.com/illustrations/wave-metallic-abstract-blue-7875632/)
- [ai-generated-texture-rust-pattern](https://pixabay.com/illustrations/ai-generated-texture-rust-pattern-9124388/)
- [purple-metallic-apple-fruit-smoke](https://pixabay.com/illustrations/purple-metallic-apple-fruit-smoke-9458066/)
- [metal-black-design-background](https://pixabay.com/illustrations/metal-black-design-background-1100746/)
- [scratched-metal-brushed-texture](https://pixabay.com/illustrations/scratched-metal-brushed-texture-934483/)
- [texture-metal-grey-blue-background](https://pixabay.com/illustrations/texture-metal-grey-blue-background-990115/)
- [texture-background-gray](https://pixabay.com/illustrations/texture-background-gray-1306790/)
- [ai-generated-rustic-sign-metal-sign](https://pixabay.com/illustrations/ai-generated-rustic-sign-metal-sign-9150499/)

## Devices Section

This section will display a list of Spotify Connect Zeroconf Devices that have been discovered on the local network.  It also displays devices that are registered with the Spotify Web API "Available Devices" list.

Note that Spotify Web API "Available Devices" list items will intermittently drop into and out of the list as they are not Spotify Connect Zeroconf registered devices.  For example, Google devices use the ChromeCast API to register / unregister their devices.  I believe Amazon Echo devices utilize the something of the same (not ChromeCast of course, but another proprietary service specific to Amazon).

Use the [Devices Card Configuration Editor](./Configuration-Options#devices-section-options) to change the look and feel of the section.

The results are displayed in a media list that supports both icon and list formats based on card configuration settings.  The size of the icons is also responsive, in that they will expand / shrink in size to fill the available space.  The list of results also supports [custom image url's](./Configuration-Options#customimageurls-for-devices) based on the item title, so that you can manually override the image that is displayed for a list item if you like.

You can also hide specified devices from the list by using the SpotifyPlus Integration [Hide Source List Devices](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki/Device-Configuration-Options#hide-source-list-devices) configuration option.  Once specified there, the device(s) will no longer show in the SpotifyPlus Card list, unless the SpotifyPlus Card [`deviceBrowserItemsShowHiddenDevices`](./Configuration-Options#devicebrowseritemsshowhiddendevices) configuration option is specified.

#### How It Looks (Masonry Format)
<img src="images/ui/masonry/devices.png?v01_20250912a">   

#### How It Works
The SpotifyPlus integration [`get_spotify_connect_devices`](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki/Services-Provided#get-spotify-connect-devices) service is called to retrieve the list of available Spotify Connect Zeroconf devices found on the local network.  It gathers detailed information about each device, including Zeroconf details (IP Address, port, cpath, etc) and device details (manufacturer, model, firmware version, etc).

Results are presented to the user in a media browser list format.  You can filter the list (by name) if necessary, as well as refresh the list content.

You can transfer playback to a device by clicking a media list tile image.  Actions / information details can be displayed by click-holding the selected media list tile image; click the back button to return to the media list. 

#### Actions / Information Details - Device (Masonry Format)
<img src="images/ui/masonry/devices_actions.png?v01_20241120">   

Device Actions available:
- click actions icon (e.g. `...`) to display more action items.
  - Connect / Login to this device  
    This will add the device to the Spotify Connect player device list.
  - Disconnect / Logout from this device  
    This will remove the device from the Spotify Connect player device list.

Information details displayed include the following:

- `Device Name` - Spotify Connect device name value (e.g. "Bose-ST10-1").
- `Brand Name` - brand name of the hardware device (e.g. "Bose").
- `Model Name` - model name of the hardware device (e.g. "Soundtouch").
- `Device ID` - Unique device ID used for ZeroConf logins (e.g. "30fbc80e35598f3c242f2120413c943dfd9715fe").
- `Device Name` - Zeroconf discovery device name (e.g. "Bose-ST10-1").
- `Device Type` - Type of the device (e.g. "SPEAKER").
- `Product ID` - an integer enumerating the product for this partner (e.g. 70001).
- `Voice Support` - Indicates if the device supports voice commands (e.g. "YES").
- `IP DNS Alias` - Server name at which the host can be reached (e.g. "Bose-SM2-341513fbeeae.local.").
- `IP Address` - IP address at which the host can be reached (e.g. "192.168.1.81").
- `Zeroconf IP Port` - Port number for the Spotify Connect Zeroconf service on the host (e.g. 8200).
- `Zeroconf CPath` - Spotify Connect Zeroconf CPath property value (e.g. "/zc").
- `Is Dynamic Device?` - True if the device is a dynamic device; otherwise, False.  
    Dynamic devices are Spotify Connect devices that are not found in Zeroconf discovery process, but still exist in the player device list.  These are usually Spotify Connect web or mobile players with temporary device id's.
- `Is in Device List?` - True if the device is found in the Spotify Player device list; otherwise, False.  
    Note that Spotify Player device list is different than the Spotify Connect Zeroconf device list.  The Spotify Player device list contains a list of devices that are active and immediately available for play.  The Spotify Connect Zeroconf device list contains a list of devices that are found on the local network, both active and inactive; you must activate a device before it can be selected for playing content.
- `Auth Token Type` - Authorization Token type provided by the client (e.g. "accesstoken")
- `Cliend ID` - Client id of the application (e.g. "79ebcb219e8e4e123456789000123456").
- `Library Version` - Client library version that processed the Zeroconf action (e.g. "3.88.29-gc4d4bb01").


## Recently Played Section

This section will display a list of Spotify recently played track content.  

Note that Spotify does not return playlists, audiobook, or podcast episodes in this list (tracks only).  Spotify currently limits the maximum number of items returned to 50.

Use the [Recently Played Card Configuration Editor](./Configuration-Options#recently-played-section-options) to change the look and feel of the section.

The results are displayed in a media list that supports both icon and list formats based on card configuration settings.  The size of the icons is also responsive, in that they will expand / shrink in size to fill the available space.  The list of results also supports [custom image url's](./Configuration-Options#customimageurls) based on the item title, so that you can manually override the image that is displayed for a list item if you like.

#### How It Looks (Masonry Format)
<img src="images/ui/masonry/recents.png?v01_20241116">   

#### How It Works
The SpotifyPlus integration [`get_player_recent_tracks`](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki/Services-Provided#get-player-recent-tracks) service is called to retrieve the list of Spotify recently played tracks.

Results are presented to the user in a media browser list format.  You can filter the list (by name) if necessary, as well as refresh the list content.

You can select an item for playing by clicking a media list tile image.  Actions / information details can be displayed by click-holding the selected media list tile image; click the back button to return to the media list.  

#### Actions / Information Details - Recently Played (Masonry Format)
<img src="images/ui/masonry/recents_actions.png?v01_20241116">   

Note - a solid heart following an item indicates the item is currently a Spotify favorite; an outlined heart indicates the item is currently NOT a Spotify favorite.

Track Actions available:
- click icon that preceeds Track name to view Spotify details web-page.
- click heart icon following Track name to add / remove Spotify Track Favorite.
- click actions icon (e.g. `...`) to display more action items.
  - Search Playlists for Track
  - Search for Track Radio
  - Add Track to Play Queue
  - Play All Track Favorites
  - Add Track to User Presets
  - Copy Track Preset Info to Clipboard
  - Copy Track Preset JSON to Clipboard
  - Copy Track URI to Clipboard

Album Actions available:
- click icon that preceeds Album name to view Spotify details web-page.
- click heart icon following Album name to add / remove Spotify Album Favorite.
- click actions icon (e.g. `...`) to display more action items.
  - Play Album
  - Play Favorite Tracks from this Album
  - Show Album Tracks
  - Search for Album Radio
  - Add Album to User Presets
  - Copy Album Preset Info to Clipboard
  - Copy Album Preset JSON to Clipboard
  - Copy Album URI to Clipboard

Artist Actions available:
- click icon that preceeds Artist name to view Spotify details web-page.
- click heart icon following Artist name to add / remove Spotify Artist Favorite.
- click actions icon (e.g. `...`) to display more action items.
  - Play Favorite Tracks from this Artist
  - Search Playlists for Artist
  - Search Tracks for Artist
  - Search for Artist Radio
  - Show Artist Top Tracks
  - Show Artist Albums
  - Show Artist Albums Compilations
  - Show Artist Albums Singles
  - Show Artist Albums AppearsOn
  - Show Artist Related Artists
  - Add Artist to User Presets
  - Copy Artist Preset Info to Clipboard
  - Copy Artist Preset JSON to Clipboard
  - Copy Artist URI to Clipboard

Information details displayed include the following:

- `Track #` - number of the track as listed on the album.
- `Duration` - track length.
- `Released` - date the album was first released.
- `Disc #` - disc number (usually 1 unless the album consists of more than one disc).
- `Explicit?` - whether or not the track has explicit lyrics.
- `Links` - external links.


## User Presets Section

This section will display a list of user-defined presets.  Note that these presets are not part of your Spotify profile, but are part of the SpotifyPlus Card configuration.  They allow you to define frequently used links to Spotify content for quick and easy access.

User-defined presets also support the playing of dynamic content based upon Spotify recommendations for various criteria that is defined in the preset.  Simply put, you define the parameters of what you want to play and Spotify searches its media catalog for tracks that match.  The matching tracks are then added to a play queue and played in random order.  The matching tracks will change over time, as Spotify adds new content to its media catalog.

Use the [User Presets Card Configuration Editor](./Configuration-Options#userpreset-section-options) to change the look and feel of the section.

These presets can be defined directly in the card configuration, or defined in a JSON-formatted file that can be shared among cards.

The results are displayed in a media list that supports both icon and list formats based on card configuration settings.  The size of the icons is also responsive, in that they will expand / shrink in size to fill the available space.  The list of results also supports [custom image url's](./Configuration-Options#customimageurls) based on the item title, so that you can manually override the image that is displayed for a list item if you like.

#### How It Looks (Masonry Format)
<img src="images/ui/masonry/userpresets.png?v01_20241116">   

#### How It Works
The SpotifyPlus Card retrieves the [list of presets](./Configuration-Options#userpresets) from the card configuration, as well as from the specified JSON-formatted file.

Results are presented to the user in a media browser list format.  You can filter the list (by name) if necessary, as well as refresh the list content.

You can select an item for playing by clicking a media list tile image.  Actions / information details can be displayed by click-holding the selected media list tile image; click the back button to return to the media list.  

For [User Preset Track Recommendation](./Configuration-Options#userpresets-track-recommendations) type definitions, the dynamic track list is built when the user clicks on the tile image to select the preset.  The user-defined criteria is fed to the [Spotify Web API Get Recommendations](https://developer.spotify.com/documentation/web-api/reference/get-recommendations) endpoint, and a list of matching track recommendations are returned (50 max).  A dynamic play queue is then built with the returned tracks, which is then subsequently played.

Please refer to the [Spotify Web API Get Recommendations](https://developer.spotify.com/documentation/web-api/reference/get-recommendations) endpoint documentation for more information about the various parameters that are supported, as well as a real-time testing utility (enter your parameters and hit the `Try It` button).  You will also want to check out the [Spotify Web API Get Audio Features](https://developer.spotify.com/documentation/web-api/reference/get-audio-features) real-time testing utility to retrieve the various audio properties assigned to a track.  You can then use these values in your user-preset definitions to retrieve tracks that are similar.

Check out the [userPresets Track Recommendation](./Configuration-Options#userpresets-track-recommendations) page for examples.

#### Actions / Information Details - User Preset (Masonry Format)
<img src="images/ui/masonry/userpresets_actions.png?v01_20241116">   

User Preset Actions available:
- click actions icon (e.g. `...`) to display more action items.
  - Remove User Preset Item

Information details displayed include the following:

- `Name` - Friendly name to display that represents the media item.
- `Sub-Title` - Friendly subtitle to display that represents the media item.
- `Type` - Item type (e.g. "playlist", "album", "artist", "recommendations", etc).
- `URI` - Spotify URI value that uniquely identifies the item (e.g. spotify:album:xxxxxx, etc)
- `Origin` - Origin location of the content item (e.g. `config`, `<JSON file path>`).


## Playlist Favorites Section

This section will display a list of Spotify Playlist Favorites.  

Use the [Playlist Favorites Card Configuration Editor](./Configuration-Options#playlist-favorites-section-options) to change the look and feel of the section.

The results are displayed in a media list that supports both icon and list formats based on card configuration settings.  The size of the icons is also responsive, in that they will expand / shrink in size to fill the available space.  The list of results also supports [custom image url's](./Configuration-Options#customimageurls) based on the item title, so that you can manually override the image that is displayed for a list item if you like.

Spotify Playlist folders cannot be listed, as they are not part of the Spotify Web API specification.

> [!NOTE]
> Spotify Algorithmic playlists will no longer be returned (e.g. “Daily Mix 1-5”, “Discover Weekly”, and other “Made For You” playlists) due to deprecated Spotify functionality.  More information about the deprecated functionality can be found on the [TroubleShooting Guide wiki page](Troubleshooting-Guide#why-is-it-like-this).

#### How It Looks (Masonry Format)
<img src="images/ui/masonry/playlist_favorites.png?v01_20241116">   

#### How It Works
The SpotifyPlus integration [`get_playlist_favorites`](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki/Services-Provided#get-playlist-favorites) service is called to retrieve the list of Spotify Playlist favorites.

Results are presented to the user in a media browser list format.  You can filter the list (by name) if necessary, as well as refresh the list content.

You can select an item for playing by clicking a media list tile image.  Actions / information details can be displayed by click-holding the selected media list tile image; click the back button to return to the media list.  

#### Actions / Information Details - Playlist Favorites (Masonry Format)
<img src="images/ui/masonry/playlist_favorites_actions.png?v01_20241116">   

Note - a solid heart following an item indicates the item is currently a Spotify favorite; an outlined heart indicates the item is currently NOT a Spotify favorite.

Playlist Actions available:
- click icon that preceeds Playlist name to view Spotify details web-page.
- click heart icon following Playlist name to add / remove Spotify Playlist Favorite.
- click actions icon (e.g. `...`) to display more action items.
  - Recover Playlist via Spotify Web UI
  - Add Now Playing Item to Playlist
  - Remove Now Playing Item to Playlist
  - Delete (unfollow) Playlist
  - Add Playlist to User Presets
  - Copy Playlist Preset Info to Clipboard
  - Copy Playlist Preset JSON to Clipboard
  - Copy Playlist URI to Clipboard

Information details displayed include the following:

- `# Tracks` - number of tracks in the list.
- `Collaborative?` - true if the owner allows other users to modify the playlist; otherwise, false.
- `# Followers` - total number of followers.
- `Public?` - playlist's public/private status - true if public; otherwise, False
- `Snapshot ID` - version identifier for the current playlist; can be supplied in other requests to target a specific playlist version.
- `Owned By` - user who owns the playlist; click to view Spotify user details web-page.

The Playlist description is displayed below the details.

A list of tracks contained in the Playlist is also displayed.  Track information includes the track number, title, artist, album, and duration.  You can click an item's play icon to start playing the associated content.


## Album Favorites Section

This section will display a list of Spotify Album Favorites.  

Use the [Album Favorites Card Configuration Editor](./Configuration-Options#album-favorites-section-options) to change the look and feel of the section.

The results are displayed in a media list that supports both icon and list formats based on card configuration settings.  The size of the icons is also responsive, in that they will expand / shrink in size to fill the available space.  The list of results also supports [custom image url's](./Configuration-Options#customimageurls) based on the item title, so that you can manually override the image that is displayed for a list item if you like.

#### How It Looks (Masonry Format)
<img src="images/ui/masonry/album_favorites.png?v01_20241116">   

#### How It Works
The SpotifyPlus integration [`get_album_favorites`](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki/Services-Provided#get-album-favorites) service is called to retrieve the list of Spotify Album favorites.

Results are presented to the user in a media browser list format.  You can filter the list (by name) if necessary, as well as refresh the list content.

You can select an item for playing by clicking a media list tile image.  Actions / information details can be displayed by click-holding the selected media list tile image; click the back button to return to the media list.  

#### Actions / Information Details - Album Favorites (Masonry Format)
<img src="images/ui/masonry/album_favorites_actions.png?v01_20241116">   

Note - a solid heart following an item indicates the item is currently a Spotify favorite; an outlined heart indicates the item is currently NOT a Spotify favorite.

Album Actions available:
- click icon that preceeds Album name to view Spotify details web-page.
- click heart icon following Album name to add / remove Spotify Album Favorite.
- click actions icon (e.g. `...`) to display more action items.
  - Play Album
  - Play Favorite Tracks from this Album
  - Show Album Tracks
  - Search for Album Radio
  - Add Album to User Presets
  - Copy Album Preset Info to Clipboard
  - Copy Album Preset JSON to Clipboard
  - Copy Album URI to Clipboard

Artist Actions available:
- click icon that preceeds Artist name to view Spotify details web-page.
- click heart icon following Artist name to add / remove Spotify Artist Favorite.
- click actions icon (e.g. `...`) to display more action items.
  - Play Favorite Tracks from this Artist
  - Search Playlists for Artist
  - Search Tracks for Artist
  - Search for Artist Radio
  - Show Artist Top Tracks
  - Show Artist Albums
  - Show Artist Albums Compilations
  - Show Artist Albums Singles
  - Show Artist Albums AppearsOn
  - Show Artist Related Artists
  - Add Artist to User Presets
  - Copy Artist Preset Info to Clipboard
  - Copy Artist Preset JSON to Clipboard
  - Copy Artist URI to Clipboard

Information details displayed include the following:

- `Released` - date the album was released.
- `# Tracks` - total number of tracks on the album.
- `Label` - record label that released the album.
- `Copyright` - copyright information.

A list of tracks contained in the Album is also displayed.  Track information includes the track number, title, artist, and duration.  You can click a track's action icon to add it to the the end of the play queue.


## Artist Favorites Section

This section will display a list of Spotify Artist Favorites.  

Use the [Artist Favorites Card Configuration Editor](./Configuration-Options#artist-favorites-section-options) to change the look and feel of the section.

The results are displayed in a media list that supports both icon and list formats based on card configuration settings.  The size of the icons is also responsive, in that they will expand / shrink in size to fill the available space.  The list of results also supports [custom image url's](./Configuration-Options#customimageurls) based on the item title, so that you can manually override the image that is displayed for a list item if you like.

#### How It Looks (Masonry Format)
<img src="images/ui/masonry/artist_favorites.png?v01_20241116">   

#### How It Works
The SpotifyPlus integration [`get_artists_followed`](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki/Services-Provided#get-artists-followed) service is called to retrieve the list of Spotify Artists followed.

Results are presented to the user in a media browser list format.  You can filter the list (by name) if necessary, as well as refresh the list content.

You can select an item for playing by clicking a media list tile image.  Actions / information details can be displayed by click-holding the selected media list tile image; click the back button to return to the media list.  

#### Actions / Information Details - Artist Favorites (Masonry Format)
<img src="images/ui/masonry/artist_favorites_actions.png?v01_20241116">   

Note - a solid heart following an item indicates the item is currently a Spotify favorite; an outlined heart indicates the item is currently NOT a Spotify favorite.

Artist Actions available:
- click icon that preceeds Artist name to view Spotify details web-page.
- click heart icon following Artist name to add / remove Spotify Artist Favorite.
- click actions icon (e.g. `...`) to display more action items.
  - Play Favorite Tracks from this Artist
  - Search Playlists for Artist
  - Search Tracks for Artist
  - Show Artist Top Tracks
  - Show Artist Albums
  - Show Artist Albums Compilations
  - Show Artist Albums Singles
  - Show Artist Albums AppearsOn
  - Show Artist Related Artists
  - Add Artist to User Presets
  - Copy Artist Preset Info to Clipboard
  - Copy Artist Preset JSON to Clipboard
  - Copy Artist URI to Clipboard

Information details displayed include the following:

- `# Followers` - total number of artist followers.
- `Genres` - various genres this artist is known for.

Artist bio information is displayed, as well as any social media icon links that are defined.  Note that the artist bio information is taken from the Spotify artist summary page, as it is currently not available via the Spotify Web API endpoints.


## Track Favorites Section

This section will display a list of Spotify Track Favorites.  

Use the [Track Favorites Card Configuration Editor](./Configuration-Options#track-favorites-section-options) to change the look and feel of the section.

The results are displayed in a media list that supports both icon and list formats based on card configuration settings.  The size of the icons is also responsive, in that they will expand / shrink in size to fill the available space.  The list of results also supports [custom image url's](./Configuration-Options#customimageurls) based on the item title, so that you can manually override the image that is displayed for a list item if you like.

#### How It Looks (Masonry Format)
<img src="images/ui/masonry/track_favorites.png?v01_20241116">   

#### How It Works
The SpotifyPlus integration [`get_track_favorites`](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki/Services-Provided#get-track-favorites) service is called to retrieve the list of Spotify Track favorites.

Results are presented to the user in a media browser list format.  You can filter the list (by name) if necessary, as well as refresh the list content.

You can select an item for playing by clicking a media list tile image.  When an item is selected for playing, it and the next 49 tracks (50 max) are added to the Spotify Play Queue and play begins immediately.  If there are less than 50 items to play, then it will select items to the end of the media list (does not wrap to beginning).

Actions / information details can be displayed by click-holding the selected media list tile image; click the back button to return to the media list.  

#### Actions / Information Details - Track Favorites (Masonry Format)
<img src="images/ui/masonry/track_favorites_actions.png?v01_20241116">   

Note - a solid heart following an item indicates the item is currently a Spotify favorite; an outlined heart indicates the item is currently NOT a Spotify favorite.

Track Actions available:
- click icon that preceeds Track name to view Spotify details web-page.
- click heart icon following Track name to add / remove Spotify Track Favorite.
- click actions icon (e.g. `...`) to display more action items.
  - Search Playlists for Track
  - Search for Track Radio
  - Add Track to Play Queue
  - Add Track to User Presets
  - Copy Track Preset Info to Clipboard
  - Copy Track Preset JSON to Clipboard
  - Copy Track URI to Clipboard

Album Actions available:
- click icon that preceeds Album name to view Spotify details web-page.
- click heart icon following Album name to add / remove Spotify Album Favorite.
- click actions icon (e.g. `...`) to display more action items.
  - Play Album
  - Play Favorite Tracks from this Album
  - Show Album Tracks
  - Search for Album Radio
  - Add Album to User Presets
  - Copy Album Preset JSON to Clipboard
  - Copy Album URI to Clipboard

Artist Actions available:
- click icon that preceeds Artist name to view Spotify details web-page.
- click heart icon following Artist name to add / remove Spotify Artist Favorite.
- click actions icon (e.g. `...`) to display more action items.
  - Play Favorite Tracks from this Artist
  - Search Playlists for Artist
  - Search Tracks for Artist
  - Search for Artist Radio
  - Show Artist Top Tracks
  - Show Artist Albums
  - Show Artist Albums Compilations
  - Show Artist Albums Singles
  - Show Artist Albums AppearsOn
  - Show Artist Related Artists
  - Add Artist to User Presets
  - Copy Artist Preset Info to Clipboard
  - Copy Artist Preset JSON to Clipboard
  - Copy Artist URI to Clipboard

Information details displayed include the following:

- `Track #` - number of the track as listed on the album.
- `Duration` - track length.
- `Released` - date the album was first released.
- `Disc #` - disc number (usually 1 unless the album consists of more than one disc).
- `Explicit?` - whether or not the track has explicit lyrics.
- `Links` - external links.


## Audiobook Favorites Section

This section will display a list of Spotify Audiobook Favorites.  

Use the [Audiobook Favorites Card Configuration Editor](./Configuration-Options#audiobook-favorites-section-options) to change the look and feel of the section.

The results are displayed in a media list that supports both icon and list formats based on card configuration settings.  The size of the icons is also responsive, in that they will expand / shrink in size to fill the available space.  The list of results also supports [custom image url's](./Configuration-Options#customimageurls) based on the item title, so that you can manually override the image that is displayed for a list item if you like.

#### How It Looks (Masonry Format)
<img src="images/ui/masonry/audiobook_favorites.png?v01_20241116">   

#### How It Works
The SpotifyPlus integration [`get_audiobook_favorites`](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki/Services-Provided#get-audiobook-favorites) service is called to retrieve the list of Spotify Audiobook favorites.

Results are presented to the user in a media browser list format.  You can filter the list (by name) if necessary, as well as refresh the list content.

You can select an item for playing by clicking a media list tile image.  Actions / information details can be displayed by click-holding the selected media list tile image; click the back button to return to the media list.  

#### Actions / Information Details - Audiobook Favorites (Masonry Format)
<img src="images/ui/masonry/audiobook_favorites_actions.png?v01_20241116">   

Note - a solid heart following an item indicates the item is currently a Spotify favorite; an outlined heart indicates the item is currently NOT a Spotify favorite.

Audiobook Actions available:
- click icon that preceeds Audiobook name to view Spotify details web-page.
- click heart icon following Audiobook name to add / remove Spotify Audiobook Favorite.
- click actions icon (e.g. `...`) to display more action items.
  - Other Audiobooks by the same Author
  - Other Audiobooks by the same Narrator
  - Add Audiobook to User Presets
  - Copy Audiobook Preset Info to Clipboard
  - Copy Audiobook Preset JSON to Clipboard
  - Copy Audiobook URI to Clipboard

Information details displayed include the following:

- `Authors` - author name(s) for this content.
- `Narrators` - narrator name(s) for this content.
- `Publisher` - publisher of the audiobook.
- `Copyright` - copyright information.
- `Edition` - edition of the audiobook.
- `Released` - date the audiobook was released.

The Audiobook description is displayed below the details, if one exists.

A list of chapters contained in the Audiobook is also displayed.  Chapter information includes the title, status, and duration.  You can click an item's action icon to add the item to the play queue; once the item is started in the player, it will start play from the status resume point.


## Show Favorites Section

This section will display a list of Spotify Show (aka. Podcast) Favorites.  

Use the [Show Favorites Card Configuration Editor](./Configuration-Options#show-favorites-section-options) to change the look and feel of the section.

The results are displayed in a media list that supports both icon and list formats based on card configuration settings.  The size of the icons is also responsive, in that they will expand / shrink in size to fill the available space.  The list of results also supports [custom image url's](./Configuration-Options#customimageurls) based on the item title, so that you can manually override the image that is displayed for a list item if you like.

#### How It Looks (Masonry Format)
<img src="images/ui/masonry/show_favorites.png?v01_20241116">   

#### How It Works
The SpotifyPlus integration [`get_show_favorites`](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki/Services-Provided#get-show-favorites) service is called to retrieve the list of Spotify Show favorites.

Results are presented to the user in a media browser list format.  You can filter the list (by name) if necessary, as well as refresh the list content.

You can select an item for playing by clicking a media list tile image.  Actions / information details can be displayed by click-holding the selected media list tile image; click the back button to return to the media list.  

#### Actions / Information Details - Show Favorites (Masonry Format)
<img src="images/ui/masonry/show_favorites_actions.png?v01_20241116">   

Note - a solid heart following an item indicates the item is currently a Spotify favorite; an outlined heart indicates the item is currently NOT a Spotify favorite.

Show Actions available:
- click icon that preceeds Show name to view Spotify details web-page.
- click heart icon following Show name to add / remove Spotify Show Favorite.
- click actions icon (e.g. `...`) to display more action items.
  - Search for Show Episodes
  - Add Show to User Presets
  - Copy Show Preset Info to Clipboard
  - Copy Show Preset JSON to Clipboard
  - Copy Show URI to Clipboard

Information details displayed include the following:

- `# Episodes` - number of episodes in the show.
- `Explicit?` - whether or not the show has explicit content.
- `Publisher` - publisher of the show.
- `Copyright` - copyright information.

The Show description is displayed below the details, if one exists.

A list of episodes contained in the Show is also displayed.  Episode information includes the title, status, and duration.  You can click an item's action icon to add the item to the play queue; once the item is started in the player, it will start play from the status resume point.


## Show Episode Favorites Section

This section will display a list of Spotify Show (aka. Podcast) Episode Favorites.  

Use the [Episode Favorites Card Configuration Editor](./Configuration-Options#episode-favorites-section-options) to change the look and feel of the section.

The results are displayed in a media list that supports both icon and list formats based on card configuration settings.  The size of the icons is also responsive, in that they will expand / shrink in size to fill the available space.  The list of results also supports [custom image url's](./Configuration-Options#customimageurls) based on the item title, so that you can manually override the image that is displayed for a list item if you like.

#### How It Looks (Masonry Format)
<img src="images/ui/masonry/episode_favorites.png?v01_20241116">   

#### How It Works
The SpotifyPlus integration [`get_episode_favorites`](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki/Services-Provided#get-episode-favorites) service is called to retrieve the list of Spotify Episode favorites.

Results are presented to the user in a media browser list format.  You can filter the list (by name) if necessary, as well as refresh the list content.

You can select an item for playing by clicking a media list tile image.  Actions / information details can be displayed by click-holding the selected media list tile image; click the back button to return to the media list.  

#### Actions / Information Details - Episode Favorites (Masonry Format)
<img src="images/ui/masonry/episode_favorites_actions.png?v01_20241116">   

Note - a solid heart following an item indicates the item is currently a Spotify favorite; an outlined heart indicates the item is currently NOT a Spotify favorite.

Episode Actions available:
- click icon that preceeds Episode name to view Spotify details web-page.
- click heart icon following Episode name to add / remove Spotify Episode Favorite.
- click actions icon (e.g. `...`) to display more action items.
  - Add Episode to User Presets
  - Copy Episode Preset Info to Clipboard
  - Copy Episode Preset JSON to Clipboard
  - Copy Episode URI to Clipboard

Show Actions available:
- click icon that preceeds Show name to view Spotify details web-page.
- click heart icon following Show name to add / remove Spotify Episode Favorite.
- click actions icon (e.g. `...`) to display more action items.
  - Search for Show Episodes
  - Add Show to User Presets
  - Copy Show Preset Info to Clipboard
  - Copy Show Preset JSON to Clipboard
  - Copy Show URI to Clipboard

Information details displayed include the following:

- `Duration` - episode length.
- `Released` - date the episode was released.
- `Explicit?` - whether or not the episode has explicit content.
- `Links` - external links.

The Episode description is displayed below the details.


## Search Spotify Media Section

This section will search Spotify catalog information about the selected type that match a keyword string.  The search type can be any of the following: Albums, Artists, Audiobooks, Episodes, Playlists, Shows, or Tracks.

Use the [Search Card Configuration Editor](./Configuration-Options#search-media-section-options) to change the look and feel of the section.

The results are displayed in a media list that supports both icon and list formats based on card configuration settings.  The size of the icons is also responsive, in that they will expand / shrink in size to fill the available space.  The list of results also supports [custom image url's](./Configuration-Options#customimageurls) based on the item title, so that you can manually override the image that is displayed for a list item if you like.

#### How It Looks (Masonry Format)
This example shows the Playlist search results; other search types are similar.  
<img src="images/ui/masonry/search_playlists.png?v01_20241116">   

#### How It Works
The following SpotifyPlus integration services are called to search Spotify for content:
- [`search_albums`](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki/Services-Provided#search-albums)
- [`search_artists`](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki/Services-Provided#search-artists)
- [`search_audiobooks`](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki/Services-Provided#search-audiobooks)
- [`search_episodes`](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki/Services-Provided#search-episodes)
- [`search_playlists`](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki/Services-Provided#search-playlists)
- [`search_shows`](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki/Services-Provided#search-shows)
- [`search_tracks`](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki/Services-Provided#search-tracks)

Results are presented to the user in a media browser list format.  You can filter the list (by name) if necessary, as well as refresh the list content.

You can select an item for playing by clicking a media list tile image.  Actions / information details can be displayed by click-holding the selected media list tile image; click the back button to return to the media list.  

#### Actions / Information Details - Search Results (Masonry Format)
Actions and information details are the same as displayed by the individual sections.  Please refer to the individual [Section Content](#section-content) types for their respective actions / information details.
