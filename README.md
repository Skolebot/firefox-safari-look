# Firefox Safari look

Makes Firefox on Windows 11 look and work more like Safari in macOS Golden Gate: glass bar, tab overview, sidebar, start page, and Mac window buttons. It's still your own Firefox: tabs, bookmarks and passwords stay as they are.

![Preview](preview.png)

*(Drawn in a test page, not a real screenshot.)*

## Put it on

You need Windows 11 and Firefox from [firefox.com](https://www.firefox.com), not from the Microsoft Store.

1. Click the green **Code** button above, then **Download ZIP**. Right-click the zip and choose **Extract All**.
2. Close Firefox.
3. Double-click `install.bat`. If Windows warns about it: **More info** > **Run anyway**.
4. Say yes when Windows asks for permission, then open Firefox.

## Take it off

Close Firefox and double-click `remove.bat`.

## The Mac font (optional)

The skin works without it. With Apple's San Francisco font installed, it uses that by itself. The font isn't in here, because it's Apple's.

1. Download **SF Pro** from [developer.apple.com/fonts](https://developer.apple.com/fonts).
2. It's a Mac file (`.dmg`). Open it with [7-Zip](https://www.7-zip.org): right-click it, then **7-Zip** > **Open archive**.
3. Keep double-clicking what's inside (a folder, a `.pkg`, a `Payload`) until you see a list of fonts.
4. Drag all the fonts to a folder. Select them, right-click and choose **Install**.
5. Restart Firefox.

Read Apple's licence on that page first: it only allows the font for designing and making apps for Apple's own systems.

## What it does to your PC

- Puts a `chrome` folder and a `user.js` in your Firefox profile. If you had your own, they're kept, with `before-safari` in their names.
- Changes some Firefox settings, listed in [`user.js`](user.js). Some save memory, one hides the chatbot from the menus.
- Puts two small files in Firefox's program folder. They let Firefox run the scripts in `chrome/goldengate`, **with full access to the browser**. The glass, the sidebar and the overview need that. Everything is plain text, so you can read it first.
- Asks before it turns on Windows' "Transparency effects", if they're off.
- Writes `install-log.txt` and `log.txt` in its own folder, for finding faults. They never say which pages you visit, but `install-log.txt` has your Windows user name in it.

## Good to know

- It looks closest to a Mac with Apple's San Francisco font installed ([how to get it](#the-mac-font-optional)). Without it, Windows' own font is used.
- A big Firefox update can break parts of the look. `remove.bat` always takes it off.

Not made by Mozilla or Apple. Menu icons: [Lucide](https://lucide.dev), see [`icons-licence.txt`](chrome/goldengate/icons-licence.txt).
