# Why do I need to patch the client for battles? (Don't use this wiki page if you're using the official AstralRoyale IPA/APK.)

The client checks the checksum when setting troops, but since we can't recalculate this we have to disable this function.

You need to download [HxD](https://mh-nexus.de/en/downloads.php?product=HxD20) to patch battles inside the libg.so file.

---

# What do I need to patch?

# iOS
## 3.830.6
    For the following steps you need the IPA with version 2.1.8.

    Open the "Clash Royale" file from "Clash Royale.app" in the "Payload" folder in any hex editor. (I used HxD)
        At the offset "0x3A7E28" we patch the first "80" -> "81"
        at "0x39CF4C": "01" -> "00"
        at "0x39F82C": "00" -> "20"
    You are done! Good luck in the battles!

---

# Android
## 2.1.8
    For the following steps you need the APK with version 2.1.8.

    Open the "libg.so" file from "armeabi-v7a" in the "lib" folder in any hex editor. (I used HxD)
        At the offset "0x970AC" we patch "D0" -> "D1"
        at "0x16FA42": "90" -> "92"
    After that, delete the "x86" folder and keep the "armeabi-v7a" folder.
    You are done! Good luck in the battles!