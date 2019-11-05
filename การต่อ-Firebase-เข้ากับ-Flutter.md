1. สมัคร [Firebase](https://firebase.google.com) และสร้าง project จากนั้นกด Add app

**Android app**
![1](https://github.com/FlutterInThai/Flutter-zero-to-hero-workshop/blob/master/wiki/firebase/1.jpg)

* ดาวน์โหลดไฟล์ `google-services.json`
![2](https://github.com/FlutterInThai/Flutter-zero-to-hero-workshop/blob/master/wiki/firebase/2.jpg)

* นำไฟล์ไปไว้ใน `/android/app`
![3](https://github.com/FlutterInThai/Flutter-zero-to-hero-workshop/blob/master/wiki/firebase/3.jpg)

* เพิ่ม 

`classpath 'com.google.gms:google-services:4.2.0'`

ในไฟล์ `android/build.gradle` (อย่าไปใช้ version 4.3.2 นะครับ ตอนนี้ Flutter ยังไม่ support)
![4](https://github.com/FlutterInThai/Flutter-zero-to-hero-workshop/blob/master/wiki/firebase/4.jpg)

* เพิ่ม 

`apply plugin: 'com.google.gms.google-services'` 

ไว้บรรทัดล่างสุดของไฟล์ android/app/build.gradle และปรับ minSdkVersion จากในรูปเป็น 16 ให้เปลี่ยนเป็น 21
![5](https://github.com/FlutterInThai/Flutter-zero-to-hero-workshop/blob/master/wiki/firebase/5.jpg)
![android1](https://github.com/FlutterInThai/Flutter-zero-to-hero-workshop/blob/master/wiki/firebase/android1.jpg)

**iOS app**
* กด Add app และกรอก bundle ID (ถ้าหาไม่เจออยู่ในไฟล์ `ios\Runner.xcodeproj\project.pbxproj` ชื่อ PRODUCT_BUNDLE_IDENTIFIER หรือใช้ Xcode เปิดดูใน tab General)
![ios1](https://github.com/FlutterInThai/Flutter-zero-to-hero-workshop/blob/master/wiki/firebase/ios1.jpg)

* ดาวน์โหลดไฟล์ GoogleService-Info.plist เปิด Xcode และลากไฟล์มาวางไว้ที่ folder `Runner/Runner`
![ios2](https://github.com/FlutterInThai/Flutter-zero-to-hero-workshop/blob/master/wiki/firebase/ios2.jpg)

* กด Next ไปเรื่อยๆ เพื่อ Skip ได้เลย

2. ใน root folder เปิดไฟล์ `pubspec.yaml` เพิ่ม

`firebase_core: ^0.4.0+9`

ต่อจาก flutter

![flutter1](https://github.com/FlutterInThai/Flutter-zero-to-hero-workshop/blob/master/wiki/firebase/flutter1.jpg)

3. เพิ่ม plugin อื่นๆ ที่ต้องการเพิ่ม

`firebase_analytics: ^5.0.2`
`firebase_auth: ^0.14.0+5`
`cloud_firestore: ^0.12.9+5`

![flutter2](https://github.com/FlutterInThai/Flutter-zero-to-hero-workshop/blob/master/wiki/firebase/flutter2.jpg)

4. Run `flutter packages get`