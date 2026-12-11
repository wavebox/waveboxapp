<h3>Version 160.3.50 beta <span class="date">11/12/2026</span></h3>
<ul>
  <li>Update to Chromium 160.0.8195.20</li>
  <li>Fix the save-to-collection prompt vanishing, and losing changes, when closing a tracked shortcuts window</li>
  <li>Fix the main window being lost after cancelling a "Leave site?" prompt while closing another window</li>
  <li>Closing the main window now minimises it when the menubar icon is off, instead of hiding it with no way back</li>
  <li>Ctrl+W (Cmd+W) on the main window's last tab now behaves the same as the window's close button</li>
  <li>Fix Ctrl+W (Cmd+W) in a floating window closing a hidden or minimised main window</li>
  <li>The main window close setting is now kept per machine instead of syncing between computers</li>
</ul>

[Downloads](https://wavebox.io/download/release/160.3.50.3)

---

<h3>Version 159.3.49 beta <span class="date">9/12/2026</span></h3>
<ul>
  <li>Fix a crash when restoring a backup while memory saver is already turned on</li>
  <li>Move Window to Group now works when some of the tabs are already in the destination window</li>
  <li>Link rules can now also match pop-out windows, moving them into your window to follow the rule</li>
  <li>Pages in installed web apps can now open in a floating window and return to their app window afterwards</li>
  <li>Fix the section headings being hard to see in the link rule editor</li>
  <li>Switch between stable and beta from a new Update channel dropdown in Settings &gt; About on macOS and Windows, without re-downloading</li>
  <li>Chat with Settings can now see the dashboard you're viewing and add widgets to it for you</li>
  <li>Search results now show which Space, group and app each result lives in, so same-named tabs are easy to tell apart</li>
  <li>Search now bolds the matched words in each title and shows a result count on every section</li>
  <li>Press Tab and Shift+Tab in search to move between filters</li>
</ul>

[Downloads](https://wavebox.io/download/release/159.3.49.3)

---

<h3>Version 159.3.45 beta <span class="date">4/12/2026</span></h3>
<ul>
  <li>Update to Chromium 159.0.8154.59</li>
  <li>Find your Brainbox chats from the search popup and open them straight in the side panel</li>
  <li>Limit each Local MCP client to selected Spaces or Groups instead of sharing everything in Wavebox</li>
  <li>Fix a macOS crash when the menubar icon is removed while its menu is open</li>
  <li>Fix vertical tabs appearing in the main Wavebox window and webdock windows</li>
</ul>

[Downloads](https://wavebox.io/download/release/159.3.45.3)

---

<h3>Version 159.3.43 beta <span class="date">2/12/2026</span></h3>
<ul>
  <li>Experimental Local MCP support</li>
  <li>The Brainbox skills picker now opens as a popover centred over the window it was opened from</li>
  <li>Fix a crash that could happen when focus returned from the webdock</li>
</ul>

[Downloads](https://wavebox.io/download/release/159.3.43.3)

---

<h3>Version 159.3.39 beta <span class="date">25/11/2026</span></h3>
<ul>
  <li>Update to Chromium 159.0.8154.34</li>
</ul>

[Downloads](https://wavebox.io/download/release/159.3.39.3)

---

<h3>Version 159.3.38 beta <span class="date">20/11/2026</span></h3>
<ul>
  <li>Update to Chromium 159.0.8154.14</li>
  <li>Automatic sleep and tab closing now leave pages with unsaved changes open</li>
  <li>Sleeping apps now retain their page history when Restore last page is enabled</li>
  <li>Webdock windows now resize independently and keep their Space and display settings after restart</li>
  <li>Pinned Group tabs now stay open when Close unused tabs is enabled</li>
</ul>

[Downloads](https://wavebox.io/download/release/159.3.38.3)

---

<h3>Version 158.3.36 beta <span class="date">18/11/2026</span></h3>
<ul>
  <li>Floating pop-out windows using a new Mini Window are available through the tab right-click menus</li>
</ul>

[Downloads](https://wavebox.io/download/release/158.3.36.3)

---

<h3>Version 158.3.35 beta <span class="date">17/11/2026</span></h3>
<ul>
  <li>Update to Chromium 158.0.8127.37</li>
  <li>Experimental: floating windows. Open a tab, or just part of a page, in a small window that stays above your other windows. Try it out in Settings → General → Advanced → Floating windows, then right-click any tab.</li>
  <li>Open tabs or selected page sections in floating windows that stay above your other windows</li>
  <li>Turn on floating windows in Advanced settings to keep tabs or page sections above other windows</li>
  <li>Close unused tabs automatically after a chosen time, then reopen them from Tab Manager</li>
  <li>Move tabs directly into another open window from the tab menu</li>
  <li>Choose whether Ctrl+Tab shows five, ten, fifteen or twenty recent tabs</li>
  <li>Choose how many recent tabs appear when you press Ctrl+Tab</li>
  <li>Bookmarks bar settings now stick and show the bar only on the pages you choose</li>
  <li>Choose when the bookmarks bar appears, including only on the dashboard</li>
  <li>Open a widget’s dashboard directly from its popout menu</li>
  <li>Upgrade screens now explain your current limit and show Basic and Pro allowances</li>
  <li>Focus Mode badges are smaller, and quiet hours clocks can be set per schedule</li>
  <li>Fixed a Mac crash when a former Wavebox window enters fullscreen</li>
  <li>Fixed a macOS crash when certain Wavebox windows enter fullscreen</li>
  <li>On-device AI responds again after the browser engine update</li>
  <li>First-run setup now recovers from network failures and shows a retry option instead of hanging</li>
  <li>Setup now shows every browser profile for import and recovers from temporary connection errors</li>
  <li>Fixed new tabs opening outside their app and unmute actions affecting the wrong app</li>
  <li>Various UI polish and visual fixes</li>
</ul>

[Downloads](https://wavebox.io/download/release/158.3.35.3)

---

<h3>Version 158.3.32 beta <span class="date">10/11/2026</span></h3>
<ul>
  <li>Update to Chromium 158.0.8127.19</li>
  <li>UI tweaks and fixes the desktop web apps library to make it easier to use</li>
  <li>Browser imports on Mac now offer clearer access steps and explain what happened when you return</li>
  <li>Wavebox now installs on RHEL, AlmaLinux and Rocky Linux 9 without extra Qt packages</li>
  <li>Linux screen sharing and shortcuts now use Wavebox's own desktop permissions</li>
  <li>Focus mode settings now fit without scrolling, with clearer space controls and a tidier sounds list</li>
  <li>Damaged widgets no longer block startup or backups, and recoverable data stays in an archive</li>
  <li>Web pages with certain WebSocket links no longer crash their tabs</li>
  <li>Fixes for the Linux, Windows and macOS installers and update flows</li>
  <li>Wavebox now recovers duplicate main windows on Windows and avoids opening more</li>
  <li>Confirmation dialogs now block attempts to delete protected spaces</li>
  <li>Gmail, Outlook, Slack and ClickUp integrations keep updating when a script briefly fails to load</li>
  <li>Sign-in prompts appear promptly when a password manager fails to answer, instead of leaving apps blank</li>
  <li>Temporary browser import errors no longer reselect profiles you previously unticked</li>
</ul>

[Downloads](https://wavebox.io/download/release/158.3.32.3)

---

<h3>Version 157.3.25 beta <span class="date">4/11/2026</span></h3>
<ul>
  <li>Update to Chromium 157.0.8103.39</li>
  <li>Clear browsing data from a chosen Space and time range</li>
  <li>Open an entire collection from search results in a new window as tab groups</li>
  <li>Change group and app colours separately across a Space, with previews before applying them</li>
  <li>Sort link opening rules by column to find and review them more easily</li>
  <li>Focus sounds now have their own tab, animated indicators, and continue playing after closing the panel</li>
  <li>Tabs now stay with moved apps across devices, preserving their order and opening the correct Space</li>
  <li>Moving a tab to another Space now keeps the page open until its replacement is ready</li>
  <li>Fixed crashes when opening Wavebox panels or closing dialogs on macOS</li>
  <li>Your first bookmark edit after joining sync now uploads instead of being replaced</li>
  <li>Repairing app data no longer leaves apps with blank tabs</li>
  <li>Automatic sign-in now works for profiles launched without an open window</li>
  <li>Remember my choice now works for links opened from tabs within apps</li>
  <li>Reopen closed tab now tracks the latest closed tab while its menu remains open</li>
</ul>

[Downloads](https://wavebox.io/download/release/157.3.25.3)

---
[More versions](https://wavebox.io/changelog/beta/)