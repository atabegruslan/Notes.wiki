# iOS

## TestFlight  

### TestFlight for Internals

**After you uploaded your latest build, you can invite internal testers**

https://www.youtube.com/watch?v=ZUeLAMzi-oY 

1. Setup Login to AppStore with your Apple ID
2. Download TestFlight App
3. After you install TestFlight and finish the preliminary setups, you'll see:

![](https://github.com/user-attachments/assets/bfdcc26c-21db-4df1-9acd-0366e263ca02)

4. After a build of the app has been submitted:

![](https://github.com/user-attachments/assets/b84f213b-a290-4963-a77b-e1dd6a928614)

5. You'll also see in the TestFlight app:

![](https://github.com/user-attachments/assets/0b39ae27-03c4-448e-952c-ebc2c4520dd8)

### TestFlight for Externals

**After you filled out all the questions and submitted your latest build for review. After a day or so, you can invite external testers**

The shared link for external testers is here:

![](https://github.com/user-attachments/assets/b8f487b9-3fde-4d4a-9a26-e5c36e39b2a3)

You should regularly refresh that shared link. If a new build has been uploaded, a "Update" button will appear.

## Internal Distribution Build 

- https://www.youtube.com/watch?v=1fQuGLHxWks 
- https://docs.expo.dev/build/internal-distribution
- How to generate `apk` instead of `aab`: https://docs.expo.dev/build-reference/apk
- Nowadays Google Play Console only accepts `aab`: https://support.google.com/googleplay/android-developer/answer/2481797

## Note 

- Internal Distribution Builds are more for alpha testing (internal testing), while iOS TestFlight and Google Play Beta are for both internal (alpha) and external (beta) testing.
- iOS TestFlight are limited to 1 active build (ie: testers can only focus on testing 1 version at a time). It can accomodate for 100 internal testers and 10000 external testers via public link.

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

Firstly, add your external testers in Testing > {Type} Testing > Manage Your Testing Track > Testers tab > Email list

<img width="938" height="714" alt="1" src="https://github.com/user-attachments/assets/0286766e-ffde-4f3f-8e8c-a6daf00cd82a" />

Copy the "Join on the Web" link. It should be: `https://play.google.com/apps/testing/your.package.name`

You should also have things set up like this:

<img width="4105" height="1264" alt="Screenshot 2025-07-15 at 20 42 58-imageonline co-merged" src="https://github.com/user-attachments/assets/f2f2fcab-c22e-4a13-ac02-2a9e286aa5f4" />

Also ensure testers' Android phone's Play Store app and Chrome are signed in with the same email address as the one added into testers email list.

Now paste the link into Android phone's Chrome, accept to be a tester, and the tester will be eventually led into Play Store, where he can download the app.

Also note, make to have your country settings correct, on both Google Play Console and for Play Store's account:

<img width="4087" height="1691" alt="2" src="https://github.com/user-attachments/assets/db8cbb9d-6059-4be2-9834-89aab627ceea" />

Other notes:

<img width="902" height="742" alt="3" src="https://github.com/user-attachments/assets/e7e3a31d-ce88-40fb-bd24-22d845efbf0d" />

## Other ways to share to testers

![](https://github.com/user-attachments/assets/3a752d03-5b15-4bf9-a38e-195299169cad)

<img width="1329" alt="" src="https://github.com/user-attachments/assets/ebf8876c-5d0c-4c2b-b128-430d030cc8ce" />

<img width="1067" alt="" src="https://github.com/user-attachments/assets/9f09780a-3a56-42fd-9f41-99298792509f" />

Disclaimer: I never used those ways, because Firebase is much easier

## Others relevant docs

- https://docs.expo.dev/build-reference/apk

# Distribution via Firebase

- https://medium.com/one-thing-i-learned-today/perfect-guide-for-releasing-your-react-native-ios-and-android-app-using-firebase-app-distribution-7107f98ca122
- https://firebase.google.com/docs/app-distribution/create-invite-links
  - With invite links, tester just need to keep checking/refreshing `https://appdistribution.firebase.google.com/accept/{some number code}` in order to see the newest updated builds


