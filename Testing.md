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

![](https://github.com/user-attachments/assets/0b39ae27-03c4-448e-952c-ebc2c4520dd8)

## Internal Distribution Build 

- https://www.youtube.com/watch?v=1fQuGLHxWks 
- https://docs.expo.dev/build/internal-distribution
- How to generate `apk` instead of `aab`: https://docs.expo.dev/build-reference/apk
- Nowadays Google Play Console only accepts `aab`: https://support.google.com/googleplay/android-developer/answer/2481797

## Note 

- Internal Distribution Builds are more for alpha testing (internal testing), while iOS TestFlight and Google Play Beta are for both internal (alpha) and external (beta) testing.
- iOS TestFlight are limited to 1 active build (ie: testers can only focus on testing 1 version at a time). It can accomodate for 100 internal testers and 10000 external testers via public link.

## Others

- https://www.codecademy.com/article/ios-how-to-push-your-app-to-app-store-connect

# Android

## Easiest way

### Build apk

```
cd android 
./gradlew assembleRelease
```

Then transfer `{project}/android/app/build/outputs/apk/release/app-release.apk` onto your Android Phone.

### Build aab

```
cd android 
./gradlew app:bundleRelease
```

Then upload `{project}/android/app/build/outputs/bundle/release/app-release.aab` onto Google Play Console.

Ref: 
- https://docs.expo.dev/guides/local-app-production
- https://developer.android.com/studio/publish/app-signing

## EAS Build Locally

- Build locally instead of on Expo Cloud: https://docs.expo.dev/build-reference/local-builds
  - Common problem and solution: https://stackoverflow.com/questions/27620262/sdk-location-not-found-define-location-with-sdk-dir-in-the-local-properties-fil/57764831#57764831

## Google Play Beta

- 12 Testers

(Todo complete)

## Others

- https://docs.expo.dev/build-reference/apk

# Distribution via Firebase

- https://medium.com/one-thing-i-learned-today/perfect-guide-for-releasing-your-react-native-ios-and-android-app-using-firebase-app-distribution-7107f98ca122
- https://firebase.google.com/docs/app-distribution/create-invite-links


