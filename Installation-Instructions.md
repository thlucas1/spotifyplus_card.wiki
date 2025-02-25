## Requirements
The following requirements must be met prior to installing the SpotifyPlus Card.

* A Spotify Premium account is recommended, but not required; Free accounts will work, but are limited just as they are in the Spotify official apps (see limitations below).
* [SpotifyPlus integration >= v1.0.64](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki) must be installed and configured.
* Home Assistant 2024.10+ release. 


## Limitations
The following limitations are imposed if you choose to install the SpotifyPlus Card.

* A Spotify Premium level membership is required in order to fully control the Spotify Player (e.g. pause, resume, volume changes, etc) as well as retrieve player queue info.  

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

## How To Install
The easiest way to install the card is via the Home Assistant Community Store (or HACS for short).  Check out the [HACS Install Documentation](https://hacs.xyz/docs/use/) page for more information on how to install HACS in your Home Assistant environment.

Don't have HACS, or do not want to use HACS?  No problem!  You can also install the card manually by copying files from the GitHub project.

* [HACS Installation](#hacs-installation-instructions)
* [Manual Installation](#manual-installation)

Both installation types are covered below.


## HACS Installation (recommended)

- On your Home Assistant sidebar menu, go to HACS > Frontend
- Click on the 3-dot overflow menu in the upper right, and select `custom repositories` item.
- Copy / paste `https://github.com/thlucas1/spotifyplus_card` in the Repository textbox and select `Dashboard` for the category entry.
- Click on `Add` to add the custom repository.
- You can then click on the `SpotifyPlus Card` repository entry (you may need to filter your list first to find the new entry).
- Click on `download` to start the download. It will install the card to your `/config/www/community/spotifyplus_card` directory.
- Go back on your dashboard and click on the icon at the right top corner then on Edit dashboard.
- You can now click on Add card in the bottom right corner and search for "Custom: SpotifyPlus Card".


## Manual Installation

- using the tool of choice open the directory (folder) for your HA configuration (where you find `configuration.yaml`).
- change directory to the `www` folder; if you don't have this directory, then create it.
- download the `spotifyplus_card.js` file from the [GitHub repository](https://github.com/thlucas1/spotifyplus_card) into your `<config>/www` folder.
- on your dashboard click on the icon at the right top corner then on Edit dashboard.
- click again on that icon and then on Manage resources.
- click on Add resource.
- copy and paste this: `/local/spotifyplus_card.js?v=1.0.12` (change version number to match what was downloaded).
- click on `JavaScript Module` then Create.
- go back and refresh your page.
- you can now click on Add card in the bottom right corner and search for "Custom: SpotifyPlus Card".
- after any update of the file you will have to edit `/local/spotifyplus_card.js?v=1` and change the version (e.g. `v=1`) to any higher number (e.g. `v=1.2`).
