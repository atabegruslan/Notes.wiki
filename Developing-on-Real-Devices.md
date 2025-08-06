# Android

## USB Debug: 

- Enable Developer options on Android phone: Settings, About phone, tap Build number 7 times.
- Enable USB debugging: Settings, Developer options, turn this on, turn on Stay awake, turn on USB debugging.
- Connect device: Press Allow on phone. Set to the appropriate USB connect options on phone. Download necessary drivers if needed.

![](https://github.com/user-attachments/assets/38fe4443-02a0-4bfd-8835-202296213b41)

![](https://github.com/user-attachments/assets/704eb162-6e97-4bd7-b514-7d24765f92d1)

### Mac

- https://www.samsung.com/vn/apps/smart-switch/
- https://www.android.com/filetransfer/

### Windows

If you cant see your phone there or in AndroidStudio's Select Deployment Target window, the most likely cause is the driver. 

Start, Device Manager: If you see "other devices" with ADB Interface and Android Samsung under it with exclaimation icons beside them, then do:

- https://uptodrivers.com/samsung-galaxy-a01-usb-driver-free-download/90393/ (I have Samsung A01)
  - https://uptodrivers.com/android-usb-driver/ (Get Google USB Driver in Android Package Manager > SDK tools)
    - https://uptodrivers.com/adb-usb-drivers-free-download/ (NEED ADB Driver)
      - https://www.youtube.com/watch?v=171KC_K3W4E (Have to manually install ADB Driver)
    - https://developer.samsung.com/mobile/android-usb-driver.html (Get Android driver)

Manually install ADB Driver:

1. Device Manager
2. Right click on faulty ADB interface
3. Update Driver Software
4. Browse computer
5. Pick from a list of device drivers
6. Select the android_winusb.inf in the unzipped ADB driver that was downloaded from https://dl-ssl.google.com/android/repository/latest_usb_driver_windows.zip
7. Install

# iOS

## Run on real device via USB connection

Enable USB debug on iPhone. Easiest way is to use `iCareFone`

![](https://github.com/user-attachments/assets/ae2f6a99-b84e-4fef-888f-e1420913d864)

Physically connect iPhone to Mac laptop

![](https://github.com/user-attachments/assets/43c4bec2-a63c-4071-b01b-3bb6953e4651)

On iPhone, you'll also see this warning

![](https://github.com/user-attachments/assets/cc64d869-f334-4e52-a88c-2ef76df87357)

https://stackoverflow.com/a/72139989/21917494

![](https://github.com/user-attachments/assets/b32dbf71-4359-4eba-b5fd-a100c9cab600)

![](https://github.com/user-attachments/assets/866be622-bad6-4a8b-b5ee-d9c596f8d248)

If you are using React Native ( and Expo ), then you need to run `npx expo run:ios` in the terminal too.

## Development Build - Internal Distribution Build

`eas.json`
```
{
  "build": {
    "development": {
      "developmentClient": true,
      "distribution": "internal"
    },
```

`eas build -p ios --profile development`

Install `expo-dev-client` if needed.

When build is finish, you will a first QR code.

Then type `es` into terminal

You will get a second QR code.

Scan both QR codes. First QR code leads you to install. Second QR code is to do with Expo Server, permitting your Wifi

https://discord.com/channels/452213930350084105/1118811974785040456/1397582575966359613

---

# To Read:

- https://github.com/atabegruslan/Notes/wiki/React-Native-Expo#development-build
- https://github.com/expo/expo/discussions/23358
- https://docs.expo.dev/workflow/overview
- https://www.youtube.com/watch?v=uQCE9zl3dXU
- https://www.youtube.com/watch?v=D612BUtvvl8
- https://expo.dev/orbit
- iOS usb debug (?) https://discord.com/channels/452213930350084105/1121043483768127538/1392550461122281694
  - https://discord.com/channels/452213930350084105/1121043483768127538/1392571982691827723 
- wireless debug 
- https://developer.apple.com/documentation/xcode/running-your-app-in-simulator-or-on-a-device#Connect-real-devices-to-your-Mac 
- https://reactnative.dev/docs/running-on-device?os=macos
- https://stackoverflow.com/questions/77830902/how-to-run-expo-project-on-an-iphone-that-i-connect-via-usb-c 
- See error message on real devices: https://discord.com/channels/452213930350084105/1121043483768127538/1392769185456848938
