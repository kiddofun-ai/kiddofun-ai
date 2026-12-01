KiddoFun.AI TV app (Android TV / Google TV / Fire TV)
=====================================================

What it is: a full-screen WebView that opens your TV website (?tv=1). When you update the website,
the TV app updates too, no new app release needed.

1. Open this folder in Android Studio (free, from developer.android.com/studio). Let it sync (it downloads Gradle).
2. Change the address (when you go live): app/build.gradle.kts, line with START_URL.
3. Try it on your TCL Google TV:
   - TV: Settings > System > About > tap "Android TV OS build" 7 times, then Settings > System > Developer options > turn on
     USB debugging (or "Network debugging" / "Wireless debugging").
   - Computer: connect with adb:   adb connect <TV-IP-address>:5555
   - Android Studio: pick the TV in the device list, press Run (green triangle).
4. Make a store file: Build > Generate Signed App Bundle / APK. Keep the signing key safe.
5. Before the Play Store: replace the banner (app/src/main/res/drawable/banner.png, 320x180) and the icon
   (mipmap-xhdpi/ic_launcher.png) with your real artwork, add a privacy policy and the Families (kids) declarations.

Remote Back button: goes to the website first (closes pop-ups, videos, screens). When nothing is left to close,
press Back twice quickly to leave the app.

Package name: ai.kiddofun.tv (change it in app/build.gradle.kts, the manifest folder name and MainActivity.kt together
if you want something else; it cannot be changed after you publish).
