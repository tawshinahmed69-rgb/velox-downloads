# Velox user manual for Mac

For Velox 0.4.2.

## Install

Needs a Mac with an Apple chip (M1 or newer) and macOS 13.3 or later.
To check: Apple menu > About This Mac.

1. Open `Velox_0.4.2_aarch64.dmg` and drag Velox into Applications.
2. Open Velox from Applications. The Mac says it cannot check the app. Choose
   "Done", not "Move to Bin".
3. Open System Settings > Privacy & Security, scroll down to Velox and choose
   "Open Anyway". Enter the Mac password if asked.
4. If the Mac asks to let Velox use the Downloads folder, choose "Allow".

Step 3 is needed only once. It appears because Velox has no paid Apple certificate.
Do it only if you got the file from Riaz or the official download page.

## Download a file

1. Copy the link.
2. Press Command+V in Velox, or choose "Add URL" and paste it there.
3. Choose the folder under "Save in", then choose "Download".

Tick "Always save here" to keep that folder. Pasted file links then start at once.

## Download a video

Paste the link of the video's page. Choose the quality, then choose "Download".
Copy-protected videos and live broadcasts cannot be downloaded.

## Manage downloads

- Use the buttons on each download to pause, resume, retry or cancel it.
- "Pause all" and "Resume all" are at the top.
- A finished download has "Open file" and "Show in folder".
- "Remove from list" takes it off the list.
- Closing the window keeps downloads running. To quit,
  click the Velox icon in the menu bar at the top and
  choose "Quit".
- Unfinished downloads continue the next time Velox starts.

## Browser extension

Works in Chrome, Edge and Brave, not in Safari.

1. Double-click `velox-extension-0.3.3.zip` to unzip it. Keep the
   folder: the browser goes on using it.
2. Open `chrome://extensions` (`edge://extensions` in Edge, `brave://extensions`
   in Brave) and turn on "Developer mode".
3. Choose "Load unpacked" and pick the folder with `manifest.json` in it.
4. In Velox, open Settings, scroll to "Browser extension" and choose
   "Copy pairing code".
5. Click the Velox icon in the browser, paste the code and choose "Connect".

After that, Velox takes over the browser's downloads. If it is closed, it opens by
itself. On a video,
press "Download with Velox". You can also right-click a link or a video.
Turn off other download managers' extensions: only one can take over a download.

## Settings

- "Download folder" and "Sort into folders by file type": where files go.
- "Connections per download" and "Downloads at once": how much runs together.
- "Limit total download speed": leaves some internet speed for other things.
- "Start when I log in, in the menu bar": opens Velox by itself.
- "Background": changes the wallpaper.
- "Schedule": downloads only at the times and on the days you choose.

Choose "Save" when you are done.

## If something does not work

- A video site stopped working: Settings > Video sites > "Update video support".
- A download failed: read the reason under its name, then choose "Retry".
- A link expired: get a new link from the site, choose "New link" on the failed
  download and paste it. Velox continues where it stopped if the site allows it.
- No button on a video: click the Velox icon in the browser and choose
  "Download the video on this page".
- The extension does not connect: make sure Velox is open, then copy the pairing
  code again.

## Uninstall

Quit Velox, then drag it from Applications to the Bin.
Your downloaded files stay.
