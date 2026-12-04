# VATUK NODE style for 24Scope

A userscript by **boris020** that makes [24Scope](https://24scope.zedruc.net) look like the VATSIM UK NODE profile in EuroScope.

**[Install the script](https://github.com/borisaaaa/24scope-vatuk/releases/latest/download/24scope-vatuk.user.js)** (you need Tampermonkey first, see below)

<!-- auto:version -->
<!-- /auto:version -->

## Latest changes

<!-- auto:changelog -->
<!-- /auto:changelog -->

Older versions are listed under [Releases](https://github.com/borisaaaa/24scope-vatuk/releases).

## What this is

It is a userscript: a small file that your browser runs on top of the 24Scope page. It changes how things are shown and how the mouse works on tags. It does not change what 24Scope sends to the server, with one exception that only applies to observers: the preview described under Using it stays on your own screen.

- NODE tags for airborne traffic:

  ```
  SHT3T
  ↓ A60 170      level, requested level (RFL) in orange
  LL G239        destination, ground speed
  A40 H050 22    cleared level (or CA / VA), heading, speed
  ```

- Tag colours: green when you have the aircraft, beige inside your airspace, grey outside it. The tag under the cursor gets a dark blue box
- A filled position symbol and a history trail of short diagonal strokes
- vSMR ground tags: white on blue for departures (type, SID, wake), white on red for arrivals (stand, type), yellow aircraft icons
- The aircraft menu and the value lists in the dark NODE grey, with a white bar on the item under the cursor
- Departure and arrival lists in the VATUK SMR colours
- QDM as in EuroScope: double-click on the map and keep the button down, drag, let go and the line is gone
- A **VATUK NODE** colour theme

The script is made by boris020, not by the 24Scope developers. 24Scope changes often, and a large update can break parts of the script until it is adjusted.

There is also a [Dutch vACC version](https://github.com/borisaaaa/24scope-dutch-vacc) of this script. Use only one of the two at a time: switch the other one off in Tampermonkey. If both are on, only the first one runs.

## What you need

- A desktop browser: Chrome, Edge, Firefox or another browser that supports extensions
- The [Tampermonkey](https://www.tampermonkey.net) extension (free)

## Install

1. Install Tampermonkey from https://www.tampermonkey.net or from the extension store of your browser.
2. Chrome and Edge only: allow Tampermonkey to run scripts. Open the extensions page (`chrome://extensions` or `edge://extensions`), open the details of Tampermonkey and switch on **Allow user scripts**. If you do not see that switch, switch on **Developer mode** at the top of the extensions page instead. Without this step the script is installed but never runs.
3. Click **[Install the script](https://github.com/borisaaaa/24scope-vatuk/releases/latest/download/24scope-vatuk.user.js)**. Tampermonkey opens a page with the script name and version.
4. Click **Install**.
5. Open https://24scope.zedruc.net, or reload the tab if it was already open.

The page loads slightly slower than normal, because the script reloads 24Scope with its changes applied.

## Check that it works

You see these changes straight after the page loads:

- The radar background is dark grey.
- The theme list in the 24Scope settings contains a theme named **VATUK NODE**, and it is selected.

After you connect, aircraft in the air have a filled square as position symbol, and aircraft on the ground have a blue or red tag.

For a full report, press F12, open the **Console** tab and reload. A block that starts with `[VATUK NODE] patch report` lists every change as `ok` or `FAILED`.

## Using it

The script moves several 24Scope actions to the right mouse button, as in EuroScope.

| Action | What it does |
| --- | --- |
| Right-click the callsign | Opens the aircraft menu. Hover **More** for STAR, XFL, ARC, RMK and FPL |
| Right-click level, speed, heading or rate | Opens the list of values (CFL, ASP, AHDG, ARC) |
| Scroll over an assumed tag | Changes the cleared level. Hold the right button and scroll for the speed |
| Double-click on the map and hold | Measures bearing and distance (QDM). Let go and the line is gone. Hold Alt for a line that stays |
| Hold the left button on the heading item | Shows the assigned heading line, or the route when no heading is assigned. Move the mouse to draw a vector |
| Hold Ctrl | Shows the route of the aircraft under the cursor |
| Click CTL or LND in the tag | Toggles cleared to land |
| Hover a tag and press F | Opens the flight plan |

A left-click on a callsign or on a value does nothing.

**Observers.** As observer you cannot assume aircraft. Right-click a callsign in the air and choose **Assume**, or hover the tag and press A or Tab, to show that tag as assumed on your own screen. Choose **Release** or press the key again to undo it. On such a tag the value lists work, and the values you pick stay local. Nothing is sent to the server and other controllers see nothing.

## Using your own font

You can use a different font for the tags, the lists and the menus, for example the font of your own EuroScope installation.

1. Find the font file on your computer (a `.ttf` or `.otf` file). Fonts on Windows are in `C:\Windows\Fonts`; drag the font from there to your desktop to get a copy of the file.
2. Drag that file onto the 24Scope page.
3. A message confirms that the font is used.

The font is kept in your browser only and comes back on every visit. It is never uploaded anywhere and it is not part of this script. To use another font, drag that one onto the page. To go back to the 24Scope font, set `customFont` to `false` in the settings.

## Settings

All settings are at the top of the script, in the block that starts with `const SETTINGS = {`. Each line has a short explanation behind it.

1. Open the Tampermonkey dashboard and click the script name to open the editor.
2. Change a value, for example `true` to `false`.
3. Press Ctrl+S to save, then reload 24Scope.

These tables are generated from the script with every release, so they always match the current version.

The colours and options of the VATUK style are in the `vatuk: {` part of the settings:

<!-- auto:vatuk-settings -->
<!-- /auto:vatuk-settings -->

The general settings, shared with the Dutch vACC version:

<!-- auto:settings -->
<!-- /auto:settings -->

An update replaces the whole file, so settings you changed go back to their defaults. Note your changes before you update.

## Updating and removing

**Update.** Tampermonkey checks this page for a new version by itself. To update at once, open the Tampermonkey dashboard, tick the script and choose **Check for userscript updates**, or click the install link again. Reload 24Scope afterwards.

**Switch off for a moment.** Click the Tampermonkey icon while you are on 24Scope and switch the script off, then reload. Switch it on the same way.

**Remove.** Open the Tampermonkey dashboard and click the bin icon behind the script. To remove the colour theme as well, pick another theme in the 24Scope settings.

## Troubleshooting

| Problem | What to do |
| --- | --- |
| Nothing changes after installing | Chrome and Edge: check step 2 of Install. Check that the script is switched on in Tampermonkey, then reload |
| Nothing changes, and the Dutch vACC script is also installed | Switch the Dutch vACC script off in Tampermonkey and reload. Only one of the two can run |
| White or black page | Wait 15 seconds. The script then loads the normal 24Scope once without its changes. Reload to try again |
| One feature stopped working after a 24Scope update | The script needs an update. Press F12, open the Console and look for lines marked `FAILED` in the patch report |
| The squawks in the lists do not turn green or red | 24Scope does not keep the code the pilot has set, so the squawk keeps the 24Scope colour |

## Found a bug?

Contact **@boris020**. Include what you did, what happened, and the lines from the patch report in the Console if any of them say `FAILED`. A screenshot helps.

## Credits

Made by boris020, built with Claude (Anthropic).
