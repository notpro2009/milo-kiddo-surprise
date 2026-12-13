MILO KIDDO surprise - open index.html in Chrome, or upload this folder to an HTTPS host
(Netlify Drop / GitHub Pages) and open the link on the phone.
Keep the assets/ folder next to index.html.

VOLUME CHECK
Browsers cannot read the device's system volume. So after the last "YES, I'M READY" the site
plays a test beep and LISTENS with the mic; it only continues if the beep is loud enough.
Nothing is recorded or sent anywhere. The mic needs HTTPS (or localhost).
If the mic is blocked twice, a "skip" button appears so nobody gets stuck.

TUNING THE CHECK (needs a real phone)
Add ?debug to the link, run the check at 100% volume and again at ~60%, and read the
"peak ... dB" line. Then set CHK.minDb near the top of the script in index.html
to a little below your 100% reading (default -45).
