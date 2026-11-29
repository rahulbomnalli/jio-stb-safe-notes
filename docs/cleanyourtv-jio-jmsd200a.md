# CleanYourTV / Projectivy notes: JMSD200A

These are observations from one Jio JMSD200A. They are not a general Jio STB unlock recipe.

- Observed software: Android 11, 32-bit `armeabi-v7a`, build `JioSTB-JMSD200A-24.2.33`.
- The user approved ADB access on this specific box. A separate JHSC200v3 behaved differently and was not established as ADB-accessible.
- Projectivy could be opened and set as Home. Jio's high-priority launcher still intercepted the physical Home button; disabling the Jio launcher failed with a shell `SecurityException`.
- Enabling Projectivy's documented override/accessibility setting made Home from TV Bro open Projectivy. A physical remote press was not independently confirmed, so treat this as an observed workaround, not a guaranteed fix.
- The CleanYourTV troubleshooting page has general model-specific caveats. Read the upstream project before applying any cleanup: https://github.com/Gathin23/cleanyourtv
- App installation does not establish account sign-in, camera playback, streaming playback, or provider approval. Verify each one on the target device.

No private IPs, MAC addresses, router credentials, ADB keys, certificates, or toolkit files are included in this notes repository.
