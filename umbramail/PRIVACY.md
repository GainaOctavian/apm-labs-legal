# UmbraMail Privacy Policy

**Last updated:** December 23, 2026  
**Publisher:** APM Labs

This text describes version 0.5.0 and later. Version 0.4.0 also loads tracking pixels in its preview, and does not have the "Delete saved data" setting.

UmbraMail works inside your browser. APM Labs never receives your emails, your images or any other data from the extension.

## What we collect
Nothing. UmbraMail has no analytics, no telemetry, no user accounts and no server of ours. Previews, `.eml` reading, image checks, image repairs, ZIP files and reports are all made on your computer.

- **Reads a page only when you ask**: UmbraMail puts no scripts into the pages you visit. It reads the current tab, including the email previews inside it, only when you click **Capture** or **Pick**.

## What is loaded from the internet
An email usually links to images and other files on the sender's or email tool's servers. To show and check the email, UmbraMail loads them from there, the same way a browser does.

- **Image check**: each image is downloaded from its own address. If you have cookies for that site in Chrome, they can be sent with the request, so images that need a sign-in can load.
- **Preview and report**: these also load what the email itself links to, such as background images, fonts and style sheets. A report you download and send does the same on the reader's computer.
- **Tracking pixels**: `1x1` images and images from tracking addresses UmbraMail knows are replaced and not loaded. Another kind of tracker, such as a background image or an address UmbraMail does not know, can still load and count as an open.

The servers that hold these files see a normal request, with your IP address.

## What is saved on your computer
UmbraMail uses `chrome.storage.local`, which stays in your Chrome profile. It saves:

- the last email you opened (up to 350,000 characters), its name and the address of its page
- the images you repaired in it (up to about 4 MB)
- the client and the view you chose
- your settings, including saved brand styles and your logo and names for the report, if you use those features

**Settings > Delete saved data** removes the email, the repaired images and your settings, and opens the demo email. Only the chosen client and view stay. Removing the extension deletes everything. Files you download stay where you saved them.

## Why each permission is requested
- `activeTab` & `scripting`: read the email from the tab when you click **Capture** or **Pick**.
- `sidePanel`: shows UmbraMail next to your email editor.
- `storage`: saves the data listed above on your computer.
- `host_permissions` & `optional_host_permissions`: let UmbraMail read emails and download their images for the check on common email tools, image servers and `localhost`. For any other image address, Chrome asks you first, and only after you click **Allow images from this address**.

## Links
**Feedback** and **Rate** open a web page only when you click them. UmbraMail adds no data about you or your email to those links.

## Contact
If you have questions or spot a security issue, open an issue at https://github.com/apmlabsdev/apm-labs-legal/issues.
