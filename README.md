<p align="center"><img src="docs/logo.png" width="140" alt="Orbit logo"></p>

# Orbit

**A 360° photo sphere camera for Android.** Turn on the spot, follow the dots, and Orbit stitches a full
sphere you can view, share and upload to Google Maps or any 360 viewer. Built in Kotlin with CameraX and
OpenGL ES 2, with no native code.

## Features

- **360° Sphere, Panorama, Photo and Video** modes, plus Portrait, Slow motion and Time-lapse.
- **Guided capture:** aim at each dot and hold still; the shutter fires by itself. A map of the sphere fills in as you go.
- **Quick preview** that shows missed spots in red, with a one-tap **Shoot missed spots**.
- **Alignment and seam work** on the phone: feature matching, horizon levelling, exposure matching, seam finding and gap filling, so posts stay straight and skies stay smooth.
- **HDR brackets**, Night mode, a timer, and optional location tagging.
- **Ultra-wide lens support** (0.5×) on phones that expose it to third-party apps.
- **Background stitching** with a progress notification, so you can start the next sphere straight away.
- **Built-in 360 viewer** (drag, pinch, or look around by moving the phone) and Google 360 metadata in every file.
- **Troubleshooting zip** for any capture, so a bad stitch can be replayed and fixed.

## Requirements

- Android 10 or newer (API 29).
- A gyroscope and a rear camera. Tested on a Pixel 6 Pro and a Nothing Phone (3).

## Install

Download the latest APK from the [Releases](../../releases) page and open it on your phone
(you may need to allow installs from your browser).

## Using it

1. Pick **360° Sphere** and tap the shutter.
2. Aim the white reticle at the yellow dot and hold still. Turn on the spot and keep the phone close to your body.
3. Check the preview, shoot any missed spots, then tap **Save**.
4. Find the result in `Pictures/Orbit`, or tap the thumbnail to view it.

Turn **Refine alignment** on in Settings. With it off, spheres come out with doubled posts and ghosted objects.

## Build

```
gradle :app:assembleDebug
```

The APK is written to `app/build/outputs/apk/debug/`. You need the Android SDK and JDK 17 or newer.

## More

How the stitcher works, how to read a troubleshooting zip, and the history of fixes are in
[docs/DEVELOPMENT.md](docs/DEVELOPMENT.md).

## License

See [LICENSE](LICENSE).
