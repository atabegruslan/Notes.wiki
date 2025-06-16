# iOS

## TestFlight  

https://www.youtube.com/watch?v=ZUeLAMzi-oY 

1. Setup Login to AppStore with your Apple ID
2. Download TestFlight App
3. After you install TestFlight and finish the preliminary setups, you'll see:

![](https://github.com/user-attachments/assets/bfdcc26c-21db-4df1-9acd-0366e263ca02)

4. After a build of the app has been submitted:

![](https://github.com/user-attachments/assets/b84f213b-a290-4963-a77b-e1dd6a928614)

5. You'll also see in the TestFlight app:

![](https://github.com/user-attachments/assets/e7babfdd-d1f4-40c3-b48c-ea6d6fe2d414)

## Internal build 

- https://youtu.be/1fQuGLHxWks?si=35V2xLvaugwXMN0U 
- https://docs.expo.dev/build/internal-distribution
- https://docs.expo.dev/build-reference/apk

## Others

- https://developer.apple.com/documentation/xcode/running-your-app-in-simulator-or-on-a-device#Connect-real-devices-to-your-Mac

# Android

## Easiest way

Build by

```
cd android 
./gradlew assembleRelease
```

Then transfer `{project}/android/app/build/outputs/apk/release/app-release.apk` onto your Android Phone.

## Others

- https://docs.expo.dev/build-reference/apk
