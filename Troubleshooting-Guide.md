Having a problem configuring the card?  Or maybe something doesn't look right, or behave in the way you expected?

This page tries to document common issues (and their solutions) that you might encounter while configuring or using the card.

Use the following index to get to where you want to be:  

- [Search Media Type Icons Weird, No Search Text Field](#issue---search-media-type-icons-weird-no-search-text-field)


## Issue - Search Media Type Icons Weird, No Search Text Field

On the Search Media section form, the search type icons are displayed weirdly and there is no search criteria text entry field.

__How it Looks__  

<img src="images/issues/issue_search_media_icons_ha2024_09_release.png?v01_20241024">   

__Why is it like this?__  
The card search functionality uses the HA `<ha-md-button-menu>` control to display the search type dropdown list.  For the HA 2024.10.0 release, this control was renamed from `<ha-button-menu-new>` (HA 2024.09.x and prior) to `<ha-md-button-menu>` (HA 2024.10 and forward).  Refer to [PR #22016](https://github.com/home-assistant/frontend/commit/d2194d55f9f6de15cdede6ebee95e2a959fe57fc) for more details of the change.

If you are running the HA 2024.09.x release (or lower), the search media section will render incorrectly since the `<ha-md-button-menu>` control element does not exist.  

Unfortunately, this is out of my control as the HA developers just decided to make the change with the 2024.10.0 release.  I have to make changes to the card to accomodate the changes made by HA developers.

__How do I fix it?__  
- Upgrade to the latest HA 2024.10 (or greater) release.
- Ensure SpotifyPlus v1.0.6 or greater is installed.
- In your browser, be sure to do a "forced refresh" of the page to ensure any cached pages are not displayed.
