ELECTRICITY MANAGEMENT SYSTEM - ANDROID APP PROJECT

यह Android WebView app आपके दिए हुए Google Apps Script Web App URL को खोलता है।
इंटरनेट जरूरी है। Login, Google Sheet और Admin/User portal आपके मौजूदा Apps Script deployment पर ही रहेंगे।

APK बनाने के लिए (Android Studio वाला PC):
1. ZIP extract करें।
2. Android Studio में ElectricityManagementAndroid folder खोलें।
3. Gradle sync पूरा होने दें। Android SDK Platform 35 install करें।
4. Build > Build Bundle(s) / APK(s) > Build APK(s) चुनें।
5. APK app/build/outputs/apk/debug/app-debug.apk में बनेगा।

GitHub से cloud build:
1. इस project को GitHub repository में upload करें।
2. Actions tab खोलें।
3. Build Android APK workflow चुनकर Run workflow दबाएँ।
4. सफल build के बाद Electricity-Management-APK artifact download करें।

नोट: इस execution environment में Android SDK/Gradle और internet access उपलब्ध नहीं हैं, इसलिए signed/compiled APK यहाँ सीधे बनाना संभव नहीं हुआ। यह पूरा Android Studio project है; इससे APK build हो सकता है। यह debug APK होगा, जिसे Android पर install करते समय unknown-app installation की अनुमति देनी पड़ सकती है।
