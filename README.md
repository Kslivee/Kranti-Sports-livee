# Kslivee-Cricket-
KRANTI SPORTS LIVE — CRICKET OVERLAY
=====================================

Files
-----
- Kranti_Sports_Live_Overlay.html: single-file overlay studio and transparent overlay.

Preview locally
---------------
1. Download the HTML file.
2. Open it in Chrome or Edge on your computer.
3. Edit the team names, runs, wickets, overs, batter and bowler.
4. Click “Apply Score / Update Overlay”.
5. Click “Open Overlay View” to open the transparent 1920×1080 overlay 
view.

Publish online (GitHub Pages)
-----------------------------
1. Sign in at https://github.com/ and create a new public repository, e.g. kranti-sports-live-overlay.
2. Upload Kranti_Sports_Live_Overlay.html.
3. Rename it to index.html in the repository (or upload a copy named index.html).
4. Open repository Settings → Pages.
5. Under Build and deployment, choose “Deploy from a branch”, select the main branch and /(root), then Save.
6. Wait for GitHub Pages to publish. The URL will look like:
   https://YOUR-USERNAME.github.io/kranti-sports-live-overlay/
   Replace YOUR-USERNAME with your 
GitHub username.

Streamlabs Desktop
------------------
1. Open Streamlabs Desktop and select your cricket scene.
2. In Sources, click + → Browser Source.
3. Paste your published URL with ?mode=overlay at the end.
   Example: https://YOUR-USERNAME.github.io/kranti-sports-live-overlay/?mode=overlay
4. Set Width 1920 and Height 1080.
5. Put this Browser Source above the camera/video source. The page background is transparent.

Important limitation
-------------------
This starter file saves score data in the 
current browser and includes a live preview/control panel. A separately opened controller page and the embedded Streamlabs browser source may use separate storage contexts, so score changes made in Chrome are not guaranteed to reach Streamlabs. For dependable remote control while streaming, connect the overlay and controller to a shared cloud database (for example Firebase Realtime Database). This file does not include cloud database credentials or claim that remote sync is already configured.
