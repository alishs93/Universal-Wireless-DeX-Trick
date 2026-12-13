# Universal Wireless DeX Trick

A community-reported experiment for opening a Samsung DeX-related Settings activity through a home-screen shortcut created with Shortcut Maker.

> **Unofficial experiment:** This project is not affiliated with, endorsed by, or supported by Samsung. The method is not guaranteed to work on every Samsung device or firmware.

## What this does

On some devices, Shortcut Maker may expose a DeX-related activity that can be launched directly. If the device and display support Wireless DeX, this may provide another way to reach the DeX launch screen.

Creating a shortcut does **not** install DeX, unlock unsupported hardware, or add Wireless DeX support to a phone that does not already have it. It is also not the same as ordinary screen mirroring through Smart View.

## Requirements

- A Samsung device running Android 15 or later (the reported setup requirement; compatibility may vary).
- The relevant Samsung DeX components and Wireless DeX capability must already be present and enabled on the device.
- A compatible wireless display / Miracast receiver.
- **Shortcut Maker**, installed from Google Play.

## Steps

1. Install **Shortcut Maker** from Google Play.
2. Open Shortcut Maker and go to **Activities**.
3. Find the **Settings** app and look for an activity named **DeX**.
4. Select the DeX activity.
5. Tap **Create Shortcut** and add it to your home screen.
6. Open the new shortcut.
7. If Wireless DeX is supported, select your compatible wireless display and connect.

Activity names and menu layouts can differ between device models and software versions.

## Reported device tests

The method has been reported to work on these devices:

- Samsung Galaxy A55
- Samsung Galaxy A12 (with a newer/custom ROM)
- Samsung Galaxy A15
- Samsung Galaxy A90
- Samsung Galaxy M35
- Samsung Galaxy A1 (reported with official Android 15)

These are user-reported results, not independently verified compatibility certifications. Results may differ by exact model number, region, firmware, and installed Samsung components.

## Troubleshooting

- **No DeX activity appears:** Your firmware may not include or expose that activity. A shortcut cannot create missing DeX components.
- **The shortcut opens but no display is found:** Check that the display supports a compatible wireless display protocol and that wireless connectivity is enabled on both devices.
- **It opens Smart View or screen mirroring instead:** That is not necessarily Samsung DeX. The result depends on the activity exposed by your firmware.
- **It works on one phone but not another:** Samsung features and exposed activities vary by model and firmware.

## Disclaimer

Use this method at your own discretion. Do not download or redistribute Samsung firmware, proprietary APKs, or other copyrighted components from this repository. Samsung and DeX are trademarks of Samsung Electronics; this project is an independent community experiment and does not claim affiliation with Samsung.
