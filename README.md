# sloppydraft

sloppydraft is a vibe coded basic typewriter that disables backspace. I'm working on another version where I rebuild it from scratch as a learning exercise. Here's the AI slop readme with some educational content for my future self:


sloppydraft is a browser-based strict rough-draft typewriter. It saves your work in the browser as you type and can autosave to a chosen local text file after a 3-second pause.

Backspace and Delete never erase text. Instead, they wrap the affected word in square brackets, so marked text exports as `[word]`. Repeated deletion attempts do not add extra brackets.

Open Options to set total-document and current-session word goals, switch between light/dark themes, choose a writing font, set the text size to regular, smaller, or larger, open or export a document, and access other controls. The text size setting is saved in your browser. The page follows the bottom of the document as you write. The bottom bar shows total and session word counts by default; each can be hidden independently in Options. A goal of 0 disables that goal. Session count is the net change in the document's word count since the current tab was opened.

On a phone, open the hosted page over HTTPS and choose **Install on this device** in Options. If the browser does not offer an install prompt, use its menu to add the page to your home screen; on iPhone/iPad, use Safari's **Share → Add to Home Screen**. The app shell is cached for offline use after the first online visit.

Click the timer beside the bottom counts to start a 15-minute writing session. Click it again to stop and reset the timer.

Use Focus mode in the footer to hide the menu and header for a distraction-free writing view. The footer stays visible and its button exits Focus mode; the setting is saved in your browser.

The draft is saved in browser storage on every edit. Where supported, use **Export → Choose autosave file** to select a text file in a Dropbox-synced or Google Drive folder. After each pause of more than 3 seconds, the app writes the latest draft to that same file once; typing again starts a new pause. The browser may ask you to select the file again after a reload. Direct file saving is not available in every mobile browser; in those browsers, use **Download .txt** and move or share the download to Files, Dropbox, or Google Drive. Clearing browser storage may erase the in-browser copy.

Use Open to load a `.txt` or `.md` file from your device. Opening a file replaces the current writing after confirmation. Use Export to choose an autosave file, copy the writing, or download a timestamped plain-text `.txt` file.

To erase the current document and its saved work name, press the flame button five times within five seconds. This does not change your appearance preferences.

## Learning guide

The app is intentionally kept in one file: `index.html` contains the page structure, styles, and JavaScript. In that file, the CSS is grouped by theme, toolbar, writing area, dialogs, and responsive layout. The script has section notes to help you find the related behavior.

### Follow the data

1. **Page structure:** Find the toolbar, editor, and the import/export `<dialog>` elements. The IDs on these elements are the connection points used by JavaScript.
2. **Saved state:** On startup, the script reads the draft and preferences from `localStorage`. `saveEditor()` stores the writing, refreshes both word counts, and restarts the 3-second file-autosave timer; the session count compares the current total with the count when the tab opened. The selected file handle is stored in IndexedDB when the browser supports the File System Access API.
3. **Editing:** The editor is a `contenteditable` element. `keydown`, `beforeinput`, and `paste` handlers intercept browser defaults. `markWord()` uses the selection and DOM ranges to mark a word instead of deleting it.
4. **File input/output:** The local-file input reads plain text with `File.text()`. Export creates a `File`; a temporary object URL makes it downloadable without a server. Imports use `textContent` so file contents become text, not executable markup.
The installable app uses `manifest.webmanifest`, `service-worker.js`, and the icons in `icons/`. The service worker caches the app shell for offline startup; web fonts still need an internet connection.

### Try these small changes

- Change the theme color tokens near the top of the stylesheet and test both light and dark modes.
- Add a preference: read it from `localStorage` during startup, update it in a button handler, and save it when it changes.
- Trace a local import from the file input's `change` event through `loadImportedDocument()` to `saveEditor()`.
After changing the app, check a normal edit/reload, opening a local file, cancelling the replace confirmation, downloading a draft, selecting an autosave file, and confirming that edits save once after an idle pause.
