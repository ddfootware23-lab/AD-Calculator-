ADHIRAJ PRICE CALCULATOR — ANDROID APP SOURCE

Included
- Android app project (Java + WebView; no network permission required)
- App launcher icon and theme
- Offline calculator interface
- Remembers last entered values on the device
- MRP, first discount, special discount, final price
- +5% through +12% markup prices
- GST percentage (default 18%) calculated on each markup price
- Share price summary and Reset

CALCULATION LOGIC
After first discount = MRP * (1 - discount/100)
Final price = after first discount * (1 - special discount/100)
For each markup p = 5..12:
  Normal price = final price * (1 + p/100)
  With GST = normal price * (1 + GST/100)

BUILD AN APK
1. On a computer, install Android Studio (stable version).
2. Extract this ZIP file.
3. In Android Studio choose Open and select the AdhirajPriceCalculator folder.
4. Let Android Studio sync Gradle and install Android SDK Platform 35 if requested.
5. Select Build > Build Bundle(s) / APK(s) > Build APK(s).
6. Android Studio will show the APK location, usually app/build/outputs/apk/debug/app-debug.apk.
7. Transfer the APK to your Android phone and install it. You may need to allow installation from that file manager.

PACKAGE ID: in.adhiraj.pricecalculator
VERSION: 1.0 (versionCode 1)
MINIMUM ANDROID: Android 6.0 (API 23)

NOTE
This deliverable is the complete Android Studio source project. An APK binary is not included because Android SDK/Gradle build tools are not installed in the file-generation environment.
