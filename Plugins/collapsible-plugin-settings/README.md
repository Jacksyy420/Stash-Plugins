# Collapsable Plugin Settings

A UI plugin for [Stash](https://github.com/stashapp/stash) that makes long plugin lists in the settings easier to handle: **Collapse all / Expand all**, a configurable **default state**, **sorting**, and a **slider** (on by default) instead of the Enable/Disable buttons.

Collapsing a single plugin and filtering the plugin list are built into newer Stash versions. Since version 0.11.0 this plugin no longer replaces them: it builds on Stash's own arrow buttons.

It works in two places:

- **Settings → Plugins**: the settings of the individual plugins
- **Settings → Tasks → Plugin Tasks**: the tasks of the individual plugins

## Features

- **Collapse all / Expand all:** Collapses or expands all plugins of the section that is currently visible. The buttons operate Stash's own arrow buttons, so plugins that have no settings or hooks (and therefore no arrow in Stash) are left alone.
- **Default state:** Decides whether the plugins are collapsed, expanded or in the last state you chose when a tab is opened (see the "Default state" setting). The last state is stored in the browser.
- **Sorting:** Default order (as in Stash), Name (A - Z), Name (Z - A), Enabled first or Disabled first. Within the enabled and the disabled plugins the order is by name (A - Z). The choice is stored. The order updates immediately when you enable or disable a plugin.
- **Delete icon (with the slider):** Left of each slider there is a small, inconspicuous trash icon that uninstalls the plugin after a confirmation. It only appears for plugins that were installed through Stash's plugin sources (Stash's package manager can uninstall those); plugins copied into the plugin folder by hand get no icon. See "Deleting plugins" below.
- **Slider instead of Enable/Disable (on by default, can be switched off):** In *Settings → Plugins* the Enable and Disable buttons of the plugins can be replaced by a slider. Its color can be chosen separately for the enabled and the disabled state (default: gold when enabled, red when disabled). See the slider settings below.

The toolbar with the sorting and the Collapse all / Expand all buttons sits between Stash's filter field and the reload button (both are found by structure and position, not by their text). If Stash shows no filter field and reload button next to the heading, the toolbar is right-aligned at the height of the "Plugins" or "Plugin Tasks" heading instead. It follows the heading when sections above it (for example "Generate") are collapsed or expanded. The toolbar is hidden while its heading is scrolled out of view, so it never covers the navigation bar, the sticky "Current tasks" panel of the Tasks tab or other content.

## Installation

Requires a Stash version in which plugin groups can be collapsed by Stash itself (arrow button). The plugin was tested with Stash v0.32.0 and v0.32.1 (earlier versions up to 0.10.9 with v0.31.1).

The easiest way is to add the plugin source to Stash:

1. In Stash, go to **Settings → Plugins**.
2. Under **Available Plugins**, click **Add Source**.
3. Enter a name (for example `Collapsable Plugin Settings`) and the source URL:

   ```
   https://jacksyy420.github.io/Stash-Plugins/index.yml
   ```

4. Confirm, then tick **Collapsable Plugin Settings** in the list of available plugins and click **Install**.
5. Hard-reload the page (Ctrl+F5) so that the JavaScript and CSS are loaded.

Updates are offered in the **Installed Plugins** section of the same page.

## Manual Installation

1. Put the folder `collapsible-plugin-settings` into the plugin directory of Stash (next to `config.yml`, typically `~/.stash/plugins/`).
2. In Stash, click **Reload plugins** under *Settings → Plugins*.
3. Hard-reload the page (Ctrl+F5) so that the JavaScript and CSS are loaded.

Included files:

| File | Purpose |
| --- | --- |
| `collapsible-plugin-settings.yml` | Plugin description and settings |
| `collapsible-plugin-settings.js` | Logic |
| `collapsible-plugin-settings.css` | Styling |
| `LICENSE` | License (MIT) |

## The "Default state" setting

Found in the settings of this plugin under *Settings → Plugins*. Stash offers no dropdown for plugin settings, so the value is entered as text:

| Value | Effect |
| --- | --- |
| `remember` | The state you chose last, with Stash's arrow or with Collapse all / Expand all (default; also used for an empty or invalid value). A plugin you never changed keeps Stash's own default. |
| `collapsed` | Everything is collapsed when the tab is opened |
| `expanded` | Everything is expanded when the tab is opened |

With `collapsed` and `expanded` you can still collapse and expand plugins by hand. This only lasts until you open the tab again or reload the page; after that the default applies again. Only `remember` stores your state permanently. The setting is read again whenever the tab is opened, so no page reload is needed after changing it.

## Slider settings

Found next to "Default state" in the settings of this plugin under *Settings → Plugins*:

| Setting | Effect |
| --- | --- |
| Use a slider instead of the Enable/Disable buttons | Shows a slider instead of the buttons. On by default; switch it off to get Stash's buttons back. (If you saved this setting while the slider was still off by default, it stays off until you switch it on.) |
| Slider color (plugin enabled) | Any CSS color, for example `#FFD700` or `gold`. Empty = gold. |
| Slider color (plugin disabled) | Any CSS color, for example `#DC3545` or `red`. Empty = red. |

Stash has no color picker for plugin settings, so colors are typed in as text. An invalid value is ignored and the default color is used. Changes to these settings take effect shortly after you leave the field, without reloading the page.

The slider is the original button of Stash, restyled with CSS. Clicking it enables or disables the plugin exactly like the button did, and the button text stays available for screen readers.

## Deleting plugins

The icon uses the same function as Stash's own *Uninstall* (`uninstallPackages`). After you confirm, the plugin files are removed, the plugins are reloaded and the page is reloaded. The icon is part of the slider's styling, so it only exists while the slider is switched on. This also applies to this plugin itself.

The icon is not a separate element, so it cannot be reached with the keyboard; use Stash's own *Uninstall* button for that. If Stash refuses the deletion, a message with the reason is shown and nothing is changed.

## Stored data

Everything is kept in the browser's `localStorage`. No data is sent to Stash or to third parties.

| Key | Content |
| --- | --- |
| `csp-collapsed-groups` | State of the plugins you changed (collapsed or expanded). The ones from "Plugin Tasks" have the prefix `tasks:`, so identical plugin names stay separate in both tabs. |
| `csp-sort-mode` | Selected sorting |

Because the data lives in the browser, it only applies to that browser.

## Customizing the JavaScript

At the top of `collapsible-plugin-settings.js`:

- `SELECTORS`: selectors for the Plugins tab and for a plugin group. Adjust them if the DOM of your Stash version differs.
- `TASKS.pane` and `TASKS.headings`: the tab of the "Plugin Tasks" section and a fallback list of heading texts. The section is normally found by its position in the Tasks tab, which works in every UI language. The heading texts are only used if that fails; add the wording of your UI language (in lower case) if needed.
- `PLUGIN_ID`: the ID of this plugin, i.e. the file name of the YAML without extension. If you rename the file, change this value as well.

## Technical notes

- Stash is a React application. The plugin therefore changes neither classes nor children of elements managed by React; it only sets `data-` attributes, clicks Stash's own buttons and uses CSS. This keeps React unaffected when it redraws, for example when a plugin is enabled or disabled.
- The toolbar is attached to the page itself, not to the plugin list. Its position is calculated from the coordinates of the heading.
- Sorting uses CSS (`order` in a flex container). The elements are not moved in the DOM.
- In both sections the plugin operates Stash's own arrow button instead of building a second collapse mechanism. When a state is restored, Stash's animation is therefore briefly visible. Clicks on the Enable/Disable button or on links in the header do not count as a change of the state.

## Known limitations

- The texts of the toolbar (sorting, buttons) are English in every UI language.
- In very narrow windows, for example on a phone, the toolbar can overlap the heading.
- The slider replaces the Enable/Disable buttons only in the Plugins tab. It moves only after Stash has confirmed the change, so there can be a short delay after a click.
- Sorting applies to both sections together.
- "Enabled first" and "Disabled first" only make a difference in the Plugins tab: Stash lists only enabled plugins under "Plugin Tasks".

## Troubleshooting

- **Nothing happens:** Reload the plugins and hard-reload the page with Ctrl+F5. Check that the plugin is enabled in the plugin list.
- **Groups are not recognized:** Look at the HTML of a plugin entry with the developer tools (right click → *Inspect*) and adjust `SELECTORS`.
- **Toolbar is in the wrong place:** Check the HTML of the heading. The heading is found by the structure of the page, so please report the HTML if it fails.
- **The slider option has no effect:** Open the browser console (F12). If the plugin could not read its settings, it logs a warning starting with `[Collapsable Plugin Settings]`.
- **Reset stored states:** Delete the keys `csp-collapsed-groups` and `csp-sort-mode` from the browser's `localStorage`.

## Uninstall

Delete the folder and click *Reload plugins* in Stash. The stored data stays in the browser and can be removed as described above.

## License

This plugin is released under the [MIT License](LICENSE): you may use, copy, modify and redistribute it freely, as long as the copyright notice and the license text are kept.

## AI disclosure

This plugin was created with the help of AI (Claude by Anthropic). The plugin was tested manually in Stash v0.32.0 and v0.32.1 by the person who published it (versions up to 0.10.9 in v0.31.1). It has not been tested on other Stash versions or setups, so please review it before use and report problems you run into.

## Changelog

- **0.12.7**: README: tested Stash versions (v0.32.0 and v0.32.1) updated.
- **0.12.6**: License added (MIT, file `LICENSE`).
- **0.12.5**: Smaller toolbar (sorting, Collapse all / Expand all) in Stash's mobile layout.
- **0.12.4**: The changes of 0.12.3 (delete icon clipping) are reverted: the icon was not invisible, it is simply only shown for plugins installed through a plugin source.
- **0.12.2**: Fix: the link button of a plugin (for example to its repository) is no longer partly hidden behind the delete icon; it and the slider now keep more space.
- **0.12.1**: The delete icon is larger (about as tall as the slider).
- **0.12.0**: New: a small trash icon left of the slider uninstalls the plugin (after a confirmation). Only for plugins installed through Stash's plugin sources.
- **0.11.4**: README: tested Stash version (v0.32.0) added.
- **0.11.3**: The slider instead of the Enable/Disable buttons is now on by default. It can still be switched off in the plugin settings.
- **0.11.2**: The toolbar (sorting, Collapse all / Expand all) now sits between the filter field and the reload button of Stash. Both are found by structure and position, not by text; without them the toolbar stays right-aligned as before.
- **0.11.1**: Fix: with the slider option, plugins without Stash's arrow (no settings or hooks) now keep the arrow's space free, so all sliders are in one column.
- **0.11.0**: Removed the plugin's own collapse mechanism for single plugins (arrow on the left, click on the header) and the search for plugins, because newer Stash versions provide both. Kept: Collapse all / Expand all (now operating Stash's own arrow buttons), the "Default state" setting, sorting and the slider. The remembered state now also stores plugins you expanded, and a plugin you never changed keeps Stash's default.
- **0.10.9**: Fix for 0.10.8: plugins without settings or hooks are now really recognized (Stash always renders an empty settings container for them, so the container itself cannot be used as a signal). They get no arrow and cannot be collapsed.
- **0.10.8**: Plugins without settings or hooks can no longer be collapsed and no longer show the arrow. "Collapse all" / "Expand all" skip them; search, sorting and the slider still include them.
- **0.10.7**: Fix: the toolbar no longer floats over the sticky "Current tasks" (job queue) panel in the Tasks tab when scrolling.
- **0.10.6**: Fix: the toolbar (search, sorting, buttons) no longer floats over the navigation bar and other content when scrolling. It now follows its heading while scrolling and is hidden while the heading is out of view.
- **0.10.5**: Fix: the page observer no longer waits for a quiet DOM. Other plugins that keep changing the page (own observers, floating buttons, modals) could prevent updates after a re-render, so the toolbar and collapsing silently stopped working. Updates now run at most every 100 ms, one after the other, and errors are logged to the console.
- **0.10.4**: File names, folder name and plugin ID changed back to `collapsible-plugin-settings`. The displayed name stays "Collapsable Plugin Settings". Settings saved under the ID `collapsable-plugin-settings` (0.10.1 - 0.10.3) are not carried over.
- **0.10.3**: Fix: the plugin settings are now read with a plain string URL, so the slider option also works when another plugin wraps `window.fetch` and expects a string (for example Shinobi-Api); read errors are logged to the console instead of being swallowed. The "Plugins" heading and the "Plugin Tasks" section are now found by the structure of the page instead of their English text, so they work in every UI language.
- **0.10.2**: Version number updated.
- **0.10.1**: Renamed from "Collapsible" to "Collapsable" (name, plugin ID, file and folder names). Settings saved under the old plugin ID are not carried over.
- **0.10.0**: Optional slider instead of the Enable/Disable buttons, with separate colors for enabled and disabled (default gold and red).
- **0.9.0**: New sort options "Enabled first" and "Disabled first".
- **0.8.6**: README: installation via plugin source (with source URL) added; "Installation" renamed to "Manual Installation".
- **0.8.5**: Sort options renamed to "Name (A - Z)" and "Name (Z - A)".
- **0.8.4**: README: tested Stash version (v0.31.1) added.
- **0.8.3**: README: test status updated.
- **0.8.2**: README: AI disclosure added.
- **0.8.1**: Wording aligned with Stash's own terminology ("Reload plugins", "Default order", "Name (ascending/descending)", "Search plugins…").
- **0.8.0**: Translated to English (interface, settings, README).
- **0.7.1**: The toolbar follows the "Plugin Tasks" heading when sections above it collapse or expand. README added.
- **0.7.0**: The plugin also works for "Plugin Tasks" in the "Tasks" tab.
- **0.5.0**: Sorting by name.
- **0.4.0**: Search.
- **0.3.x**: Toolbar next to the "Plugins" heading.
- **0.2.x**: "Default state" setting; robustness when enabling and disabling plugins.
- **0.1.0**: Collapsable plugin groups.
