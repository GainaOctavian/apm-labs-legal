# UmbraMail Privacy Policy

**Last updated:** December 19, 2026  
**Publisher:** APM Labs

UmbraMail runs 100% locally inside your Chrome browser. Your email HTML, images, logos, and QA reports never leave your computer.

## What we collect
Nothing. UmbraMail does not have analytics, telemetry, user accounts, or external servers that receive your email content.

- **Local processing**: dark mode previews, `.eml` parsing, image contrast checks, PNG fixes, ZIP exports, and QA reports all run on your machine.
- **No background scripts on every site**: UmbraMail does not inject content scripts into every tab you browse. It only reads the current tab when you click **Capture** or **Pick Element**.
- **No false open tracking**: `1x1` open-tracking pixels inside emails are skipped automatically so inspecting an email does not fire open events.
- **Local storage**: `chrome.storage.local` is used only to remember your last previewed email and UI settings between sessions.

## Why each permission is requested
- `activeTab` & `scripting`: reads the email HTML (including preview iframes) from the tab you explicitly capture.
- `sidePanel`: shows UmbraMail next to your email editor.
- `storage`: saves your local preferences and last captured template on your device.
- `host_permissions` & `optional_host_permissions`: lets the local service worker fetch email images for contrast checks without hitting browser CORS errors. Unknown image domains are only requested if you click **Grant CDN Access**.

## Contact
If you have questions or spot a security issue, contact APM Labs through the Chrome Web Store developer contact email or open a ticket at https://github.com/GainaOctavian/apm-labs-legal/issues.
