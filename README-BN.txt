SUPER BAJI 9 — GitHub Pages package

UPLOAD
1. Extract this ZIP.
2. Open the extracted SUPER_BAJI_9_GitHub folder.
3. Upload ALL files in this folder (including every .js file, manifest.json and icon PNGs) to the ROOT of your GitHub repository.
4. Keep the filenames and folder level unchanged.
5. In GitHub Pages settings, publish from the branch/root folder.

FILES
- index.html: original page structure and styles, with scripts linked externally.
- firebase.js: Firebase SDK setup and Firebase functions.
- app-main.js and other .js files: original inline JavaScript blocks separated in their original order/locations.
- game-html-content.js: embedded game HTML/template constant.
- manifest.json and icon PNGs: PWA assets referenced by the page.

IMPORTANT SECURITY LIMITATION
This is a static GitHub Pages website. Anything sent to a visitor's browser (HTML, JavaScript, Firebase web config and database paths) can be inspected or downloaded. Splitting files and obfuscation cannot make them secret. Firebase web apiKey is not a server password; protect data with Firebase Authentication and correctly configured Realtime Database Security Rules. Never put service-account keys, private admin passwords, or privileged server credentials in these files.

The Firebase project configuration was retained from the uploaded HTML; it was not replaced. Database rules were not changed because safe rules depend on your authentication/admin architecture and changing them blindly could break the existing site.
