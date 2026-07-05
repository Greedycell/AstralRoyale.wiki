# Why do I need to patch the client for battles? (Don't use this wiki page if you're using the official AstralRoyale IPA/APK.)

The client checks the checksum when setting troops, but since we can't recalculate this we have to disable this function.

You need to download [HXD](https://mh-nexus.de/en/downloads.php?product=HxD20) to patch battles inside the libg.so file.

---

# What do I need to patch?

# iOS
## 3.830.6
    Method not known.

---

# Android
## 2.1.8
    For the following steps you need the apk with version 2.1.8.

    Open the "libg.so" file from "armeabi-v7a" in the "lib" folder in any hex editor. (I used HxD)
        At the offset "0x970AC" we patch "D0" -> "D1"
        at "0x16FA42": "90" -> "92"
    After that, delete the "x86" folder and keep the "armeabi-v7a" folder.
    You are done! Good luck in the battles!