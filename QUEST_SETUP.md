# Crane Ground Operator VR

This project provides a WebXR crane simulator and a manifest for Meta's immersive PWA packaging workflow. The web files are ready to host. No signed APK has been built or installed.

## Host

Upload the contents of this folder to the root of the cranevr2 GitHub repository, preserving the vendor subfolders. Enable GitHub Pages for main / root. The manifest currently points to https://ssakshamg-stack.github.io/cranevr2/ . If you use another address, update start_url and scope in manifest.webmanifest.

Open https://ssakshamg-stack.github.io/cranevr2/manifest.webmanifest and check that it displays JSON. Open the site in Quest Browser and select Enter VR to validate the scene and controllers. Ground operator is selected by default.

## Install as an immersive headset app

Meta's current packaging instructions are at https://developers.meta.com/vr/documentation/web/pwa-packaging/ .

1. Enable Developer Mode on the Quest and install Android Platform Tools on the PC.
2. Install Node.js 18 or newer. In PowerShell run npm install --global @meta-quest/bubblewrap-cli
3. In a new empty directory run bubblewrap init --manifest=https://ssakshamg-stack.github.io/cranevr2/manifest.webmanifest --metaquest
4. Choose immersive app mode, a unique package ID, and no billing. Create or select a signing key. Keep its passwords and keystore secure.
5. Follow Meta's guide to generate the signing certificate SHA256 fingerprint and run bubblewrap fingerprint add followed by the fingerprint.
6. Publish the generated assetlinks.json at https://ssakshamg-stack.github.io/.well-known/assetlinks.json . This is the origin root. A file at /cranevr2/.well-known/assetlinks.json is insufficient. A separate GitHub user site repository named ssakshamg-stack.github.io can host the origin root, or use a custom domain and update the manifest and hosting accordingly. Preserve any existing asset links for other apps.
7. Run bubblewrap build, then connect the headset by USB and run adb install app-release-signed.apk from the build directory.
8. Launch Crane Ground Operator VR from Unknown Sources in the headset app library.

## Controls

Left stick up/down moves the bridge. Left stick left/right moves the selected trolley. Right stick up/down raises/lowers hooks. Right stick left/right moves the ground viewpoint. A toggles the roll rigging. B/X select components when the roll is detached. Y exits VR. Lower the outer hooks to seat them before lifting. Land the roll before detaching.

The simulator is a visual training prototype. Actual headset behavior and operating dynamics require validation on the target device.
