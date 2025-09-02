# Firefox

## Configuration

### access configuration

URL
```
about:config
```

### script modification

In console
```javascript
const name = "Open Link in New Tab";
Services.prefs.setBoolPref(name, true);
console.log(name, Services.prefs.getBoolPref(name));
```

### Tabs

Open bookmark in new tab: `browser.tabs.loadBookmarksInTabs`

Settings:
-  `Open links in tabs instead of new windows` (works links that specify a target window)


List:
-   open bookmark in new tab: `browser.tabs.loadBookmarksInTabs`
-   open link in new tab: ``

### Links

What to do on file link ? Download or open
[doc](https://support.mozilla.org/en-US/kb/change-firefox-behavior-when-open-file)

### Slider

Increase width (size)
```
widget.non-native-theme.scrollbar.size.override 30
```

### UI

#### Toolbar
`Customize Toolbar` to hide the sidebar

## profile

https://support.mozilla.org/en-US/kb/profiles-where-firefox-stores-user-data

Bookmark and Browsing History: `places.sqlite`
Cookies: `cookies.sqlite`
Site data (DOM): ``


In snap :
- open [troubleshooting](about:support)
- locate `Profile Directory`, it should be `~/snap/firefox/common/.mozilla/firefox/<SOME-ID>`