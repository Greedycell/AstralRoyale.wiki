# Client Setup

## Android

### Requirements

* Client APK: https://github.com/Greedycell/AstralRoyale/releases/Clients/
* [[APK Easy Tool](https://github.com/mkcs121/APK-Easy-Tool/releases/download/v1.60/APK.Easy.Tool.v1.60.Portable.zip)](https://github.com/mkcs121/APK-Easy-Tool/releases/download/v1.60/APK.Easy.Tool.v1.60.Portable.zip)

### Instructions

1. Download the client APK.
2. Download and extract **APK Easy Tool**.
3. Use APK Easy Tool to decompile the APK.
4. Navigate to the APK's `lib` folder and open `libastral.script.so` with a text editor such as **Notepad** or **Notepad++**.
5. Find the following line in the Frida script:

   ```javascript
   const host = '10.0.2.2';
   ```
6. Change the value of `host` to your server's IP address or domain.
7. Save the file.
8. Set "PEPPER_ENALBED" to "FALSE" in `client_globals.csv`. (If your not using the AstralRoyale IPA)
9. Recompile the APK using APK Easy Tool.
10. Install the newly compiled APK on your Android device.

---

## iOS

### Requirements

* Client IPA: https://github.com/Greedycell/AstralRoyale/releases/Clients/
* [[HxD Hex Editor](https://mh-nexus.de/en/downloads.php?product=HxD20)](https://mh-nexus.de/en/downloads.php?product=HxD20)
* Patched [[client_globals.csv](https://github.com/Greedycell/AstralRoyale/releases/download/client_globals.csv/client_globals.csv)](https://github.com/Greedycell/AstralRoyale/releases/download/client_globals.csv/client_globals.csv)
* [[Sideloadly](https://sideloadly.io/)](https://sideloadly.io/) (for non-jailbroken devices)

### Instructions

1. Download the client IPA.
2. Rename the `.ipa` file to `.zip` and extract it.
3. Open the extracted archive, then navigate to:

   ```
   Payload/ClashRoyale.app
   ```
4. Locate the executable named:

   ```
   ClashRoyale
   ```
5. Open the executable in **HxD**.
6. Press **Ctrl + F** and search for:

   ```
   game.clashroyaleapp.com
   ```

   There should be **two** occurrences.
7. Replace both with your server's IP address or domain.

   * The replacement **must not be longer** than the original hostname.
   * If it is shorter, pad the remaining bytes with **null bytes (`00`)**.
8. Save the file.
9. Delete the automatically created `ClashRoyale.bak` file.
10. Set "PEPPER_ENALBED" to "FALSE" in `client_globals.csv`. (If your not using the AstralRoyale IPA)
11. Compress the `Payload` folder into a `.zip` archive.
12. Rename the archive from `.zip` back to `.ipa` (for example, `astralroyale_2.1.8.ipa`).
13. Install the IPA:

    * Use **Sideloadly** for non-jailbroken devices.
    * On jailbroken devices, install it using your preferred sideloading method.