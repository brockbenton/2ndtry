# Shane Morton — Personal Site

A small personal site (Home, Projects, Video/Writing) with a retro "desktop
windows" look. Plain HTML, CSS and JS, with no build step. It's hosted on
GitHub Pages and deploys automatically when `main` changes.

## Files

```
index.html           Home: About, coursework, featured work, skills
projects.html        Engineering projects
video.html           Video embeds and writing samples
writing.html         Old standalone writing page (not linked from the nav)
assets/css/style.css All styling
assets/js/script.js  Mobile menu + writing accordion
assets/img/          Photos and project images
assets/docs/         Resume and portfolio PDFs
```

## Test it locally (Windows)

You can't see changes on shanewmorton.com until they're merged, so run the
site on your own computer first.

**Easiest: open the file**

1. Open the project folder in File Explorer.
2. Double-click `index.html`. It opens in your browser.

**Better: run a local server** (closer to how GitHub Pages behaves)

1. Install [Python](https://www.python.org/downloads/) if you don't have it.
   Tick **"Add python.exe to PATH"** in the installer.
2. Open the project folder in File Explorer, click the address bar, type
   `cmd`, and press Enter.
3. Run:
   ```
   py -m http.server 8000
   ```
4. Open <http://localhost:8000> in your browser.
5. Press `Ctrl+C` in the window to stop it.

Alternative: in VS Code, install the **Live Server** extension, right-click
`index.html`, and choose **Open with Live Server**.

After you edit a file, refresh with `Ctrl+Shift+R` so the browser doesn't show
a cached copy.

### Check it on a phone screen

- **In the browser:** press `F12`, then `Ctrl+Shift+M` for device mode. Try
  375px wide (phone), 768px (tablet) and 1280px (desktop). The nav should
  collapse into a **Menu** button on phones, and nothing should scroll
  sideways.
- **On a real phone:** run the server above, find your PC's IP by running
  `ipconfig` and looking for "IPv4 Address", then open `http://<that-ip>:8000`
  on a phone connected to the same Wi-Fi. If it won't load, allow Python
  through Windows Firewall when prompted.

## Common edits

- **Resume / portfolio:** replace the PDFs in `assets/docs/`, keeping the same
  file names.
- **Photo:** replace `assets/img/profile-headshot.png`.
- **Featured work:** edit the cards in `index.html` (`trifold__card`).
- **Nav links:** the nav is copied at the top of each HTML file, so edit all
  of them.
- **Spacing and sizes:** use the `--space-*` and `--fs-*` variables at the top
  of `style.css`.
- **Colors:** the main palette is in the variables at the top of `style.css`.
