# FluentFox
> [!NOTE]
> **Also check out [📫FluentBird](https://github.com/Deathbyteacup/fluentbird)**: Fluent Design and Mica / Acrylic for Thunderbird.
<p align="center">
  <picture>
    <source srcset="https://www.dannyking.co.uk/github/fluentfox-logo-dark-2.png?cb=1" media="(prefers-color-scheme: dark)">
    <source srcset="https://www.dannyking.co.uk/github/fluentfox-logo-light-2.png?cb=1" media="(prefers-color-scheme: light)">
    <img src="https://www.dannyking.co.uk/github/fluentfox-logo-light-2.png" alt="FluentFox Logo" style="width:50%;">
  </picture>
</p>

FluentFox is a userChrome.css theme for Mozilla Firefox, that implements Windows 11 Fluent Design and Mica / Acrylic transparency materials, in the style of Microsoft Edge.

Created by Danny King - www.dannyking.co.uk

Released under the MIT License

<p align="center">
  <img src="https://www.dannyking.co.uk/github/fluentfox-preview-2.png?cb=1" alt="FluentFox Screenshot" style="width:90%;">
</p>

---------------------------------------------------------------

Features
--------
- Implements Fluent Design styling in Firefox, in the style of Microsoft Edge
- Supports both dark and light modes (system theme)
- Enhances and highlights Mica transparency on Windows 11 systems
- Follows your Windows accent colour
- Works with any toolbar layout, with a custom.css file for your own tweaks

There may be some bugs and issues, specifically when using operating systems other than Windows 11. 
If reporting an issue, please use the report templates, including the OS and version you're using, the version of Firefox, and any specific settings related to the bug. 
Thanks!

1.2.0 Release Notes
--------
- Fixed a stray line at the top of the profile menu.
- Fixed folder icons not showing properly in dark mode.
- Fixed the Extensions button lighting up when you hovered over the divider next to it.
- Removed the faint outline around the in-private browsing icon.
- Improved the bookmarks menu with neater alignment, more room and a consistent highlight.
- Changed the search suggestions highlight to more closely match Edge's design.
- Changed the bookmark star to use your Windows accent colour.
- Changed "Manage extensions" to use the same icon as the toolbar button.
- Added Windows 11 Acrylic materials in more locations - the bookmarks, downloads, extensions, profile, security and main menus.

1.1.0 Release Notes
--------
- Fixed the invisible "Allow" and misaligned "Block" buttons in permission popups.
- Targeted certain styling to the address-bar search switcher only.
- Removed duplicate and dead search-switcher rules.
- Replaced the address-bar margin hacks with even, consistent spacing rules.
- Added rounded hover backgrounds to address-bar icons.
- Restyled the site protection panel: green is good, red bad.
- Replaced the Defender logo with a white shield that changes with the state of the connection.
- Restyled the "Not Secure" badge as a soft rounded pill and improved color scheme.

<img width="628" height="399" alt="image" src="https://github.com/user-attachments/assets/3bd4dd0e-affb-4e27-a96e-afba43a05e5a" />


Credits
--------
FluentFox uses Fluent Design icons provided by Microsoft, licensed under the MIT License. 
Copyright (c) Microsoft Corporation.

FluentFox is built on WaveFox by QNetITQ (https://github.com/QNetITQ/WaveFox), and uses menu icons from Firefox-UI-Fix (Lepton) by black7375 (https://github.com/black7375/Firefox-UI-Fix).


---------------------------------------------------------------

Setup Instructions
------------------

1. Copy the included files to the `chrome` folder in your Firefox profile directory:
   - Type `about:support` into the address bar and press Enter
   - Scroll down to "Profile Folder" under "Application Basics" and click "Open Folder"
   - Create a new folder named `chrome` inside this folder, if it does not already exist
   - Place the userChrome.css, userContent.css and custom.css files and all folders into the 'chrome' directory
   
2. Enable custom CSS themes
   - Open Firefox  
   - Type `about:config` into the address bar and press Enter
   - Click **Accept the Risk and Continue**
   - Search for `toolkit.legacyUserProfileCustomizations.stylesheets` and set it to `true`
   - Search for `widget.windows.mica` and set it to `true` (Windows 11 ONLY)
   - Search for `widget.windows.mica.popups` and set it to `2` (Windows 11 ONLY)
   - Search for `widget.non-native-theme.use-theme-accent` and set it to `true` (recommended - lets the New Tab page and Settings use your Windows accent colour)

3. Make sure no other theme is selected in Firefox settings.
   *Do not* select Light, Dark, or any theme from the Firefox add-ons store.
   The theme must be set to "System theme — auto" (Settings > Extensions & Themes > Themes).
   
4. Restart Firefox.

---------------------------------------------------------------

Customization
------------------

- Place your own tweaks in custom.css, not userChrome.css, so you can update FluentFox without losing them.
- Use `!important` on your rules. If a rule doesn't take effect, put `:root` in front of the selector (for example `:root #urlbar`).
- Common options such as the accent colour and dark mode toolbar colour are in the **FLUENTFOX SETTINGS** block in userChrome.css.
- FluentFox works with any toolbar layout. Arrange your buttons using right-click > **Customize Toolbar...**

---------------------------------------------------------------

Known Issues
------------
- Untested on Mac and Linux (should work, but without Mica).
- Designed for Firefox 161 and later. Older versions of Firefox may not display correctly.
- Report issues via the GitHub repository.

Also, note that some areas of Firefox are rendered outside of the influence of userChrome.css in a "Shadow DOM" - as such, it is not possible to fully theme all elements of Firefox.

- The window chrome (tabs, toolbars, address bar, menus and panels) is fully themed.
- The New Tab page, Settings and other built-in pages are styled through userContent.css, with colours only.
- Without `widget.non-native-theme.use-theme-accent` set to `true`, the New Tab page and Settings use a standard blue instead of your Windows accent colour.

---------------------------------------------------------------

Questions?  
Check the GitHub repo or open an issue there. Enjoy!
