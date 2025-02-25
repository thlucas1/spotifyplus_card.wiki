Welcome to the SpotifyPlus Card custom dashboard for Home Assistant wiki.

Here are a few helpful links to get you started:
* [Installation Instructions](./Installation-Instructions)
* [Card Features](./Card-Features)
* [Configuration Options](./Configuration-Options)
* [Theme Support](./Themes)
* [UI Dashboards](./UI-Dashboards)
* [Troubleshooting Guide](./Troubleshooting-Guide)

Thanks for checking out the wiki - make it a great day!


## Limitations
The following limitations are imposed if you choose to install the SpotifyPlus Card.

* A Spotify Premium level membership is recommended in order to fully control the Spotify Player (e.g. pause, resume, volume changes, etc) as well as retrieve player queue info.

* A Spotify Free level membership comes with limitations when controlling the Spotify Player.  How severe the limitations are depends on if you have configured the SpotifyPlus Integration [Spotify Web Player Authentication Credentials](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki/Device-Configuration-Options#spotify-web-player-authentication-setup).  

  Limitations if the Spotify Web Player Authentication Credentials is configured:
  - The Seek, Previous Track, and Shuffle media controls are disabled.
  - The Repeat media control is limited to context or off values (no single track repeat).
  - Items cannot be added to the Player Queue.
  - Player Queue cannot be displayed.
  - Can start play of tracks / context items (e.g. playlists, albums, artists, etc).

  Limitations if the Spotify Web Player Authentication Credentials is NOT configured:
  - You must basically control play from a Spotify Application (e.g. mobile, desktop, web).
  - All player media controls are disabled: Pause, Resume, Next Track, Previous Track, Shuffle, Repeat, Volume up / down / mute.
  - Items cannot be added to the Player Queue.
  - Player Queue cannot be displayed.
  - Cannot start play of tracks / context items (e.g. playlists, albums, artists, etc).  


## Report a Problem
Are you having a problem with the card?  Submit a [Bug Report](https://github.com/thlucas1/spotifyplus_card/issues/new?assignees=&labels=bug&projects=&template=bug.yml) to bring the issue to my attention.  I receive a notification when a new issue is opened, and will do my best to address it in a prompt and professional manner.


## Request a New Feature
Do you have an idea for a new feature that could be added to the card?  Submit a [Feature Request](https://github.com/thlucas1/spotifyplus_card/issues/new?assignees=&labels=enhancement&projects=&template=feature_request.yml) to get your idea into the queue. I receive a notification when a new request is opened, and will do my best to turn your idea into the latest and greatest feature.
