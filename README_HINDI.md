# Shahganj Bike Ride — Flutter Android MVP

## इसमें अभी क्या काम करता है
- Customer / Driver / Admin के लिए तीन स्क्रीन
- Pickup और destination दर्ज करना
- किराया अनुमान: ₹20 बेस + ₹10/KM, न्यूनतम ₹30
- Demo ride request बनाना और ड्राइवर टैब में पूरा करना
- ड्राइवर का रोजाना 10% कमीशन Cash या UPI के रूप में दर्ज करना
- Admin स्क्रीन पर जमा कमीशन और अनुमानित बकाया देखना

## जरूरी सीमा
यह **चलने योग्य UI/MVP source project** है, तैयार APK नहीं। इस environment में Flutter SDK/Android build tools उपलब्ध नहीं थे, इसलिए APK compile और device testing नहीं हो सकी। डेटा फिलहाल memory में है; ऐप बंद होने पर मिटेगा। वास्तविक ग्राहक OTP, multi-user backend, live GPS, driver matching, durable database और UPI verification अभी शामिल नहीं हैं। इसे असली यात्रियों के लिए चालू करने से पहले backend, सुरक्षा और field testing जरूरी है।

## APK बनाने का तरीका
Flutter SDK और Android Studio वाले कंप्यूटर पर:
1. ZIP extract करें.
2. टर्मिनल में project folder खोलें.
3. `flutter pub get`
4. `flutter create . --platforms=android`
5. `flutter build apk --release`
6. APK यहाँ मिलेगा: `build/app/outputs/flutter-apk/app-release.apk`

## केवल Android मोबाइल होने पर
इस ZIP को फोन में सुरक्षित रखें। APK बनाने के लिए Flutter-supported cloud build/CI या किसी Flutter-enabled कंप्यूटर की जरूरत होगी। ZIP को सीधे install नहीं किया जा सकता।
