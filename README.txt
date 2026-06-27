PILL REMINDERZ - Installable Web App (PWA)
==========================================
A patient-facing medication reminder & adherence prototype.
Reminders use the Universal Medication Schedule (IOM). Doses are confirmed by
touch or voice, by the patient or a linked family member, and adherence can be
shared as a report with a chosen physician.

This folder is a complete, self-contained app. No build step, no install of tools.


WHAT'S IN THIS FOLDER
---------------------
  index.html              The app (all UI + logic in one file)
  manifest.json           Web app manifest (name, icons, standalone display)
  sw.js                   Service worker (lets it open offline once installed)
  icon-192.png            App icon
  icon-512.png            App icon (large)
  icon-512-maskable.png   App icon (Android maskable)
  apple-touch-icon.png    iOS Home Screen icon (180x180)
  README.txt              This file

Keep all files together in the SAME folder. The app references the others by
relative path.


WHY IT NEEDS TO BE HOSTED (HTTPS)
---------------------------------
Microphone (voice confirmation), notifications, the offline service worker, and
"Add to Home Screen" only work in a secure context: an https:// URL (or
localhost). Opening index.html directly from the file system, or over a plain
http:// home-network address, will load the screens but disable those features.
So: put the folder online over HTTPS first (steps below), then open that link.


DEPLOY TO NETLIFY (free, no account required)
---------------------------------------------
  1. Make sure these files are all in one folder named:  pill-reminderz
  2. On a computer, open:  https://app.netlify.com/drop
  3. Drag the WHOLE pill-reminderz FOLDER onto the drop zone.
     (Drag the folder itself - not the individual files, and not a .zip.)
  4. In a few seconds Netlify shows a live HTTPS link, e.g.
        https://your-random-name.netlify.app
     Open it to confirm it loads.
  5. (Optional) Click "Claim this site" / sign up free to keep it and rename it:
        Site settings -> Change site name -> e.g. pill-reminderz-demo
        => https://pill-reminderz-demo.netlify.app

  To update later: drag the folder onto the same site's "Deploys" page again.


INSTALL ON IPHONE (iPhone 17 / iOS)
-----------------------------------
  1. Open the Netlify HTTPS link in SAFARI (must be Safari to install).
  2. Tap Share (box with up-arrow) -> Add to Home Screen -> Add.
  3. Launch it from the new "Pill Reminderz" icon - it opens full screen,
     uses the safe areas (Dynamic Island / home indicator), and runs offline.
  4. On first run, allow Microphone (voice) and Notifications (reminders)
     when prompted.

INSTALL ON ANDROID / DESKTOP CHROME
-----------------------------------
  Open the link in Chrome -> menu -> Install app / Add to Home screen.


TESTING NOTES
-------------
  - Settings (gear, top-right) has:
      * Demo data: switch between ~14 days of "Seeded history" and an
        "Empty day" to test from scratch.
      * View as: switch between Patient and Family (caregiver) mode.
      * Dosing schedule: adjust the four UMS time anchors.
      * Privacy & legal, and a "Reset prototype" button.
  - "Test reminder" / "Confirm by voice" buttons on the Today screen let you
    trigger the alarm and the voice flow on demand.
  - Verification asks "Did you take all your medicines?" - tap Yes to confirm
    the whole time period, or No to pick (by tap or voice) which ones you missed.
  - Voice uses the browser Web Speech API. It works in desktop Chrome/Edge and
    in Safari ON iPhone WHEN OPENED IN THE BROWSER. Apple blocks voice inside an
    installed Home-Screen app, so in-app voice will not run on iPhone - the app
    hides the mic there and touch always works. (Native build enables in-app
    iPhone voice later.) Firefox does not support voice recognition.
  - After deploying a NEW version, fully close the Home-Screen app and reopen
    it so the service worker loads the update (the cache is versioned and
    self-clears).


IMPORTANT - THIS IS A PROTOTYPE
-------------------------------
  - "Connect to your provider" is SIMULATED - it does not contact a real EHR.
    The medication list is sample data.
  - All data stays on the device (local storage). Nothing is uploaded.
  - Reminders fire only while the app is open/active. Reliable background
    alarms require a native build (e.g. Capacitor) - see the implementation plan.
  - The in-app privacy, HIPAA, and disclaimer text is TEMPLATE language for
    demonstration and must be reviewed by qualified counsel before real use.
  - Not medical advice. In an emergency call 911.
