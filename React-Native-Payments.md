# Plain basic method (without RevenueCat)

## Start with testing (with a simple demo app)

Use this library: https://github.com/hyochan/react-native-iap

It support both IAP and Subscriptions. It supports both iOS and Android.

In it, there is already an example demo app: https://github.com/hyochan/react-native-iap/blob/main/IapExample/README.md

```
git clone git@github.com:hyochan/react-native-iap.git
cd react-native-iap-main/IapExample
yarn
cd ios
pod install
cd ..
```
Then edit like this: https://github.com/facebook/metro/issues/431#issuecomment-566262158  
```
yarn ios
```

You can actually try it in action without setting up payments in your own AppStoreConect or Google Play Console, because the maker of  react-native-iap have their own demos setup on their accounts.   
See: https://medium.com/dooboolab/react-native-in-app-purchase-121622d26b67   
PS: Here, no need to add the Payment capability via xCode. Apparently the makers of this already did.  

Create sandbox tester account here: https://appstoreconnect.apple.com/access/users/sandbox   
Follow this tutorial: https://www.youtube.com/watch?v=GeB2ws0YgsQ   
Then you also get email to verify your email.   

On real iPhone:   
Follow this tutorial: https://www.youtube.com/watch?v=GeB2ws0YgsQ    
Was: Settings > iTunes & App Store   
Now: App Store app → scroll down → sign in with Sandbox Apple ID   

On Simulator:   
Follow these tutorials:    
- https://developer.apple.com/documentation/Xcode/setting-up-storekit-testing-in-xcode 
- https://developer.apple.com/videos/play/wwdc2020/10659
- https://www.youtube.com/watch?v=Nf-6IeGXRTY 

So in short:

Open react-native-iap-main > IapExample > ios in xCode. Create a StoreKit Config File (named Products) and an InApp Consumable.  

![](https://github.com/user-attachments/assets/d8a03710-f7d4-483d-96d7-cdbdba55203b)

If the IapExample uses product ID of com.cooni.point1000, then create the same product ID here.   

Then edit the Schema to include the StoreKit Config file.   

![](https://github.com/user-attachments/assets/07916c8a-e4ad-4f8f-ac85-e3a536f1f7a1)

Tweek the demo example app’s source code, just to view the result data.   

![](https://github.com/user-attachments/assets/c71ec44f-bb3d-4642-b616-d83cef164026)

The run it from xCode (Do NOT run via the React Native script `yarn ios`)

![](https://github.com/user-attachments/assets/a15b4ba9-4460-40e8-8040-c9081276048b)

For Android, this tutorial should cover it all: https://www.youtube.com/watch?v=u5p1P0gCmJo   
In short, create some Licensed Testers in Google Play Console, verify those emails, then use those accounts in Google Play Store.

However, as of now, if you run `yarn android:play`, you will notice that it won't work, because nowadays Android is unstable.  

### FAQ

Testing long period subscriptions

Where money cone from

Where money go

Cancellation
