# HB Firefox Transparency Theme

A lightweight macOS Firefox transparency theme based on [GlassFox](https://github.com/Ashley-Cause/GlassFox/). Stripped down to focus purely on transparency — no rounded corners, shadows, or extra styling.

![Screenshot](screenshots/screenshot.png)
> macOS vibrancy — desktop wallpaper visible through the browser

## Features

- **Browser UI transparency** via macOS native vibrancy
- **Website transparency** for popular sites:
  - YouTube, Reddit, Google, GitHub, Discord
  - ChatGPT, Outlook, iCloud, Modrinth
  - Monkeytype, Compass Education, Microsoft Forms
  - All Firefox internal pages (`about:*`)

## Installation

### 1. Set `about:config` preferences

Open `about:config` in Firefox and set the following:

| Preference | Value |
|---|---|
| `toolkit.legacyUserProfileCustomization.stylesheets` | `true` |
| `widget.macos.titlebar-blend-mode.behind-window` | `true` |
| `browser.tabs.allow_transparent_browser` | `true` |

### 2. Copy theme files

1. Open `about:profiles` in Firefox
2. Click **"Show in Finder"** for your active profile's root directory
3. Copy the `chrome/` folder into that profile directory
4. Restart Firefox

## Customization

You can adjust transparency levels by editing the CSS variables in `chrome/userContent.css`:

```css
:root {
    --stacking-bg: rgba(0, 0, 0, .1);   /* lightest layer */
    --content-bg: rgba(0, 0, 0, .2);    /* content areas */
    --card-bg: rgba(0, 0, 0, .3);       /* card elements */
    --card-bg-dark: rgba(0, 0, 0, .4);  /* darkest layer */
}
```

To disable transparency, set `glassfox.transparency.disabled` to `true` in `about:config`.

## Requirements

- macOS (uses native vibrancy — not supported on Windows/Linux)
- Firefox 120+

## Credits

Based on [GlassFox](https://github.com/Ashley-Cause/GlassFox/) by Ashley-Cause.

## License

[MIT](LICENSE)
