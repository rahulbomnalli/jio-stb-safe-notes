# Jio STB: supported ADB access and setup notes

This is a safe, model-specific notebook for Android TV boxes in the Jio family. It documents ordinary ADB authorization and what we actually observed. It does not unlock bootloaders, impersonate Jio provisioning/ACS servers, bypass device-owner policy, install a custom ROM, or remove DRM/provider controls.

## Quick start: user-approved ADB over Wi-Fi

1. On the TV, open **Settings → About** and record the exact model and build. Do not assume two Jio boxes have the same board, Android build, or permissions.
2. If the manufacturer exposes **Developer options**, enable **USB debugging** or **Wireless debugging** in Android Settings. Some boxes do not expose these settings; stop if the switch is absent or blocked by policy.
3. For Android Wireless debugging, choose **Pair device with pairing code** on the TV. On the trusted PC run:

   ```powershell
   adb pair TV_IP:PAIRING_PORT
   ```

   Enter the one-time code shown on the TV. Then connect to the separate connection endpoint displayed by the TV:

   ```powershell
   adb connect TV_IP:CONNECT_PORT
   adb devices -l
   ```

4. Accept the RSA authorization prompt on the TV. A device marked `unauthorized` is waiting for that approval. A timeout or missing port means ADB is not exposed/reachable; it does not justify bypassing the firmware.
5. Turn off Wireless debugging when you finish. Keep debugging on only on a trusted private LAN.

If the TV only supports legacy `adb tcpip 5555`, use it only after the TV itself has authorized the PC key. Never use an unknown host's ADB key or a remote management-server impersonation.

## What is known from our household setup

- **JHSC200v3 / STB-JHSC200** and **JMSD200A** are different units. Do not reuse one unit's firmware claims, ADB state, or APK assumptions for the other.
- ADB was authorized and verified on a JMSD200A running Android 11, 32-bit ARM. The earlier JHSC200v3 was not found on ADB during that setup; available Developer options/build details were not established.
- CleanYourTV/Projectivy behavior and app compatibility on one model are not proof of compatibility on the other.
- If a carrier firmware hides or locks debugging, there is no supported script in this repository to override that policy. Ask the device provider for an officially supported debug path or use the box normally.

## About “unlock” toolkits

A separate downloaded toolkit in the working folder contains ACS impersonation/root code, a TLS private key, and captured login traffic. It is deliberately excluded from this repository. Publishing, running, or simplifying that material could compromise provider/device-management credentials or the box's boot/security state. Do not place its keys, captures, certificates, or scripts in a Git repository. This project only documents on-screen, user-approved ADB access.

## Recovery basics

- Keep the stock launcher and provider apps until you have verified a replacement works with the physical remote.
- Avoid disabling system packages or applying firmware images unless the exact model/build and a vendor-supported recovery method are known.
- Before installing an app, verify its source, package name, ABI, and Android TV compatibility. Keep the original APK and a way to navigate back to Settings.
- ADB authorization can be revoked in Developer options. A factory reset is the supported fallback for a box you own when the UI is recoverable; it erases local data and settings.
