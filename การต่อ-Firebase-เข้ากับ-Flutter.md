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

ไว้บรรทัดล่างสุดของไฟล์ android/app/build.gradle
![5](https://github.com/FlutterInThai/Flutter-zero-to-hero-workshop/blob/master/wiki/firebase/5.jpg)

**iOS app**
* กด Add app และกรอก bundle ID (ถ้าหาไม่เจออยู่ในไฟล์ `ios\Runner.xcodeproj\project.pbxproj` ชื่อ PRODUCT_BUNDLE_IDENTIFIER หรือใช้ Xcode เปิดดูใน tab General)
![ios1](https://github.com/FlutterInThai/Flutter-zero-to-hero-workshop/blob/master/wiki/firebase/ios1.jpg)

* ดาวน์โหลดไฟล์ GoogleService-Info.plist เปิด Xcode และลากไฟล์มาวางไว้ที่ folder `Runner/Runner`
![ios2](https://github.com/FlutterInThai/Flutter-zero-to-hero-workshop/blob/master/wiki/firebase/ios2.jpg)

* กด Next ไปเรื่อยๆ เพื่อ Skip ได้เลย


