# Plain basic method (without RevenueCat)

Introductory article: https://docs.expo.dev/guides/in-app-purchases

## Start with react-native-iap's simple demo app

Use this library: https://github.com/hyochan/react-native-iap

It support both IAP and Subscriptions. It supports both iOS and Android.

In it, there is already an example demo app: https://github.com/hyochan/react-native-iap/blob/main/IapExample/README.md

An independent good video tutorial for using this: https://www.youtube.com/watch?v=kOWdwnHf4xY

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

To test it on real iPhone:   

https://github.com/atabegruslan/Notes/wiki/React-Native-Payments#with-real-iphones

To test it on iOS Simulator:   

Open `react-native-iap-main > IapExample > ios` in xCode. 

Then refer to this: https://github.com/atabegruslan/Notes/wiki/React-Native-Payments#with-simulator
   
PS: If the IapExample uses product ID of com.cooni.point1000, then create the same product ID here.    

Tweek the demo example app’s source code, just to view the result data.   

![](https://github.com/user-attachments/assets/c71ec44f-bb3d-4642-b616-d83cef164026)

The run it from xCode (Do NOT run via the React Native script `yarn ios`)

![](https://github.com/user-attachments/assets/a15b4ba9-4460-40e8-8040-c9081276048b)

To test it on Android: https://github.com/atabegruslan/Notes/wiki/React-Native-Payments#android

However, as of now, if you run `yarn android:play`, you will notice that it won't work, because nowadays Android is unstable.  

## Code it up yourself

Reference: https://react-native-iap.hyo.dev/docs/get-started/

### Steps

**Step 0**: Set up on AppStoreConnect and Google Play Console

Set up these pre-requisites first in Apple and Google: https://github.com/atabegruslan/Notes/wiki/React-Native-Payments#how-do-money-ultimately-reach-you

iOS: AppStoreConnect > Go into App > Left Side Menu > App Store section > Monetization subsection: In App Purchases or Subscriptions

Android: Google Play Console > Go into App > Left Side Menu > Monetize with Play section > Products subsection > In App Products or Subscriptions

Creating IAP in Apple and Google is straightforward. But creating Subscriptions can be a bit more confusing.

Here are 2 good tutorials for creating Subscriptions in Apple and Google:   
- Apple: https://www.youtube.com/watch?v=vg_XKY6VtX8
- Google: https://www.youtube.com/watch?v=ak4WiPK6HwE

**Tricky Part 1**: In Apple, after you filled all the required fields for Subscription, but you still see a "missing metadata" status. That's because you should also enter some Localizations for its Subscription Group.

**Tricky Part 2**: In Google, when you fill out the prices for all the countries, it may seem like that you are forced to manually enter all the prices for all the countries. But rather you should use the "Set Prices" button here: https://youtu.be/ak4WiPK6HwE?t=254

Note for Apple:

![](https://github.com/user-attachments/assets/1736357d-c777-4c3b-97e5-31b818893e14)

![](https://github.com/user-attachments/assets/0ecbbcab-b3f5-4127-9743-3d8e0446fb7a)

So, **Tricky Part 3**: If you already had a previous build released, and your dashboard looks like this:

![](https://github.com/user-attachments/assets/636cba70-0952-4a00-bc71-3b46d0628ca8)

Then you should first cancel that release and then continue.

Additional notes:   
- With IAP, Apple will also require that the Account Holder must accept the Paid Apps Agreement in the Business section of AppStoreConnect.
- With Subscriptions, Apple will also require a Terms of Use link. It can either be Apple's standard EULA: https://www.apple.com/legal/internet-services/itunes/dev/stdeula , or you can upload your own custom EULA to AppStoreConnect: https://developer.apple.com/help/app-store-connect/manage-app-information/provide-a-custom-license-agreement . Then you can paste the link into the App's Description:   

![](https://github.com/user-attachments/assets/ab0b1317-989c-4c5c-be1b-79478a5d9318)

**Step 1**: `npx expo install react-native-iap`

**Step 2**: in `app.json`, add:
```
{
 "expo": {
   "plugins": ["react-native-iap"]
 }
}
```
If step 1 didn't automatically do that.

**Step 3** (ios only): Open `ios` folder in xCode, add the In App Purchase capability. Here is how you can add a capability: https://developer.apple.com/documentation/xcode/adding-capabilities-to-your-app  

**Step 4**: https://github.com/hyochan/react-native-iap/blob/main/docs/docs/api-reference/hooks.md#installation

If you are using `expo-router` and your existing code is like this:

```
export default function RootLayout() { 
    return(
        <Stack>
            <Stack.Screen name="index" />
        </Stack>
    )
}
```

then add it in this way:

```
import { withIAPContext } from 'react-native-iap';

function RootLayout() { 
    return(
        <Stack>
            <Stack.Screen name="index" />
        </Stack>
    )
}

export default withIAPContext(RootLayout);
```

If you are using React Navigation, you can imitate this https://github.com/hyochan/react-native-iap/blob/main/IapExample/src/navigators/StackNavigator.tsx#L18

**Step 5**: The code   

Initialize Connection:   

`import { initConnection, endConnection } from 'react-native-iap';`

At the beginning, initialize the connection to the store:    
`await initConnection();`

At the end, if there is a connection, end it by `endConnection()`

Subscriptions for iOS:    
```
import { getSubscriptions, requestSubscription } from 'react-native-iap';

const subscriptions = await getSubscriptions({ skus: ['your.product.id'] });
const result = await requestSubscription({ sku: 'your.product.id' });
```

`subscriptions`:   
```
[{
  "countryCode":"USA",
  "currency":"USD",
  "description":"bla bla",
  "discounts":[
   
  ],
  "introductoryPrice":"",
  "introductoryPriceAsAmountIOS":"",
  "introductoryPriceNumberOfPeriodsIOS":"",
  "introductoryPricePaymentModeIOS":"",
  "introductoryPriceSubscriptionPeriodIOS":"",
  "localizedPrice":"$55.99",
  "platform":"ios",
  "price":"55.99",
  "productId":"your.product.id",
  "subscriptionPeriodNumberIOS":"1",
  "subscriptionPeriodUnitIOS":"MONTH",
  "title":"bla bla",
  "type":"subs"
}]
```

`result`:   
```
{
      "productId":"your.product.id",
      "transactionId":"0",
      "transactionReceipt":"MIAGC…xo/4MAAAAAAAA=",
      "transactionDate":1749025582877
}
```

Subscriptions for Android:    
```
import { getSubscriptions, requestSubscription, useIAP } from 'react-native-iap';

const { subscriptions } = useIAP();  // Note 2: otherwise this subscriptions is empty.

const offerToken = subscriptions[i].subscriptionOfferDetails[j].offerToken;

await getSubscriptions({ skus: ['your.product.id'] }); // Note 1: Need to call this first (eg. in useEffect),
await requestSubscription({
    'your.product.id',
    subscriptionOffers:[
      {
        sku: 'your.product.id',
        offerToken: offerToken,
      }
    ]
});
```

**More info about the required Offer Token in Android**: https://github.com/hyochan/react-native-iap/issues/2155#issuecomment-1689152125 .    
 
`subscriptions`:    
```
[
   {
      "description":"",
      "name":"bla bla",
      "platform":"android",
      "productId":"your.product.id",
      "productType":"subs",
      "subscriptionOfferDetails":[
         {
            "basePlanId":"the-base-plan-name",
            "offerId":null,
            "offerTags":[
               
            ],
            "offerToken":"Xxxx==",
            "pricingPhases":{
               "pricingPhaseList":[
                  "Array"
               ]
            }
         }
      ],
      "title":"bla bla (your.product.id (unreviewed))"
   }
]
```

`result`:  
```
[{
  "autoRenewingAndroid":true,
  "dataAndroid": { // STRINGIFIED
      "orderId":"GPA.3304-5343-1082-12882",
      "packageName":"xxx.yyy.zzz",
      "productId":"your.product.id",
      "purchaseTime":1750295050933,
      "purchaseState":0,
      "purchaseToken":"keino...7RZlqY",
      "quantity":1,
      "autoRenewing":true,
      "acknowledged":false
  },
  "developerPayloadAndroid":"",
  "isAcknowledgedAndroid":false,
  "obfuscatedAccountIdAndroid":"",
  "obfuscatedProfileIdAndroid":"",
  "packageNameAndroid":"xxx.yyy.zzz",
  "productId":"your.product.id",
  "productIds":[
      "your.product.id"
  ],
  "purchaseStateAndroid":1,
  "purchaseToken":"keino...7RZlqY",
  "signatureAndroid":"yUzi...vcyww==",
  "transactionDate":1750295050933,
  "transactionId":"GPA.3304-5343-1082-12882",
  "transactionReceipt": { // STRINGIFIED
      "orderId":"GPA.3304-5343-1082-12882",
      "packageName":"xxx.yyy.zzz",
      "productId":"your.product.id",
      "purchaseTime":1750295050933,
      "purchaseState":0,
      "purchaseToken":"keino...7RZlqY",
      "quantity":1,
      "autoRenewing":true,
      "acknowledged":false
  }
}]
```

#### Things that may go wrong:   
- Buying Android Subscription, getting `Error: Billing is unavailable. This may be a problem with your device, or the Play Store may be down.`: https://github.com/hyochan/react-native-iap/issues/1243#issuecomment-1709854926
- Buying Android Subscription, getting Item Unavailable Error: https://github.com/hyochan/react-native-iap/issues/618#issuecomment-565736823

IAP (I am not 100% sure about this IAP part):  

```
import { getProducts } from 'react-native-iap'; 

const products = await getProducts({ skus: ['product_id'] });
```

Request Purchase:   
Trigger the purchase flow:    
```
import { requestPurchase } from 'react-native-iap'; 

await requestPurchase({ sku: 'product_id' });
```

Handle Purchase Updates:   
Listen for purchase updates:    
```
import { purchaseUpdatedListener, finishTransaction } from 'react-native-iap'; 

const purchaseUpdateSubscription = purchaseUpdatedListener(async (purchase) => {
    const { transactionReceipt } = purchase;
    if (transactionReceipt) {
        // Handle transaction, send receipt to your server for validation
        await finishTransaction({ purchase, isConsumable: true });
    }
});

return () => {
    purchaseUpdateSubscription.remove();
};
```

Note for iOS: https://github.com/hyochan/react-native-iap/blob/main/src/iap.ts#L531

### Validate Receipts

**Google Play Developer API**

If you don't do this step, Google will cancel the purchase after a while.

1. `purchaseToken` will be obtained from the mobile app after purchase.  
2. Need OAuth2 access token from Google service account.   
3. Checks if the purchase is valid, refunded, etc:   
- For IAP: https://developers.google.com/android-publisher/api-ref/rest/v3/purchases.products/get   
- For Subscription: ~~https://developers.google.com/android-publisher/api-ref/rest/v3/purchases.subscriptions/get (obsolete)~~  
    - ~~https://developers.google.com/android-publisher/api-ref/rest/v3/purchases.subscriptionsv2/get~~ 
    - https://developers.google.com/android-publisher/api-ref/rest/v3/purchases.subscriptions/acknowledge

Create an account on Google Cloud Console first

![](https://github.com/user-attachments/assets/bade84e7-4671-4679-984a-e79cfde73c24)

![](https://github.com/user-attachments/assets/fe68015b-1ff5-4e94-94d3-4843e28ce8c7)

You also need to add your service account into your Google Play:

![](https://github.com/user-attachments/assets/168ebafa-9910-4de5-aaa1-80d94ed9b3d0)

Then for it, click "Manage->", under the Account Permissions tab (NOT App Permissions tab), give it all the Financial permissions. Then wait a day or 2 for the changes to propagate through Google's system.

Then generate an JWT:   
```js
const jwt = require('jsonwebtoken');

let payload = {
  iss: GOOGLE_CLOUD_SERVICE_ACCOUNT_CLIENT_EMAIL,
  scope: 'https://www.googleapis.com/auth/cloud-platform https://www.googleapis.com/auth/pubsub https://www.googleapis.com/auth/androidpublisher',
  aud: 'https://oauth2.googleapis.com/token'
};
let options = {
  expiresIn: '1h',
  algorithm: 'RS256',
  header: {
    alg: 'RS256',
    typ: "JWT"
  }
};
let assertionToken = jwt.sign(payload, GOOGLE_CLOUD_SERVICE_ACCOUNT_PRIVATE_KEY, options);
```

Then use the JWT to obtain an access token:   
```
curl --location 'https://oauth2.googleapis.com/token' \
--header 'Host: oauth2.googleapis.com' \
--header 'Content-Type: application/x-www-form-urlencoded' \
--data-urlencode 'grant_type=urn:ietf:params:oauth:grant-type:jwt-bearer' \
--data-urlencode 'assertion={THAT_ASSERTION_TOKEN}'
```

Then do the receipt verification call:   
```
curl --location --request POST 'https://androidpublisher.googleapis.com/androidpublisher/v3/applications/{packageName}/purchases/subscriptions/{subscriptionId}/tokens/{purchaseToken}:acknowledge' \
--header 'Authorization: Bearer {THAT_ACCESS_TOKEN}'
```

will get you "204 No Content". Then generate another assertion token and obtain another access token first. Then:

```
curl --location 'https://androidpublisher.googleapis.com/androidpublisher/v3/applications/{packageName}/purchases/subscriptionsv2/tokens/{purchaseToken}' \
--header 'Authorization: Bearer {THAT_ACCESS_TOKEN}'
```

will get you either this in a success scenario

```
{
    "kind": "androidpublisher#subscriptionPurchaseV2",
    "startTime": "2025-06-29T03:18:44.779Z",
    "regionCode": "US",
    "subscriptionState": "SUBSCRIPTION_STATE_ACTIVE",
    "latestOrderId": "GPA.111-222-333-4444",
    "testPurchase": {},
    "acknowledgementState": "ACKNOWLEDGEMENT_STATE_ACKNOWLEDGED",
    "lineItems": [
        {
            "productId": "your.product.id",
            "expiryTime": "2025-06-29T03:23:44.201Z",
            "autoRenewingPlan": {
                "autoRenewEnabled": true,
                "recurringPrice": {
                    "currencyCode": "USD",
                    "units": "42",
                    "nanos": 420000000
                }
            },
            "offerDetails": {
                "basePlanId": "your-base-plan-id"
            },
            "latestSuccessfulOrderId": "GPA.111-222-333-4444"
        }
    ]
}
```

or this in a failure scenario

```
{
    "kind": "androidpublisher#subscriptionPurchaseV2",
    "startTime": "2025-06-26T07:56:34.121Z",
    "regionCode": “US”,
    "subscriptionState": "SUBSCRIPTION_STATE_EXPIRED",
    "latestOrderId": "GPA.1111-2222-3333-44444”,
    "canceledStateContext": {
        "systemInitiatedCancellation": {}
    },
    "testPurchase": {},
    "acknowledgementState": "ACKNOWLEDGEMENT_STATE_PENDING",
    "lineItems": [
        {
            "productId": “your.product.id”,
            "expiryTime": "2025-06-26T08:01:34.992Z",
            "autoRenewingPlan": {
                "recurringPrice": {
                    "currencyCode": “USD”,
                    "units": "42”,
                    "nanos": 420000000
                }
            },
            "offerDetails": {
                "basePlanId": “your-base-plan-id”
            },
            "latestSuccessfulOrderId": "GPA.1111-2222-3333-44444"
        }
    ]
}
```

Note: If you ever see an error response like:

![](https://github.com/user-attachments/assets/b9ddbba5-27e2-430b-ad25-b2d36bcb7c55)

Then just follow that link, enable the API

![](https://github.com/user-attachments/assets/2a59359c-d3d9-43b6-a385-618e5928d59c)

Then wait a few minutes, then try again.

Other resources:
- Good tutorial: https://www.soliantconsulting.com/blog/google-oauth-2-service-account
- https://gist.github.com/derrek/763ef95c71491833ae3c1e4acad6785e (maybe ?)
- https://stackoverflow.com/questions/35127086/android-inapp-purchase-receipt-validation-google-play (maybe ?)

**App Store Server API** 

Begin by following: 
- https://developer.apple.com/documentation/appstoreserverapi/generating-json-web-tokens-for-api-requests
  - https://developer.apple.com/documentation/appstoreconnectapi/creating-api-keys-for-app-store-connect-api

![](https://github.com/user-attachments/assets/5b3d1c2b-def2-4a9a-a9d2-eb6332677bc6)

![](https://github.com/user-attachments/assets/bc62baab-a7b5-4d27-9fdd-bc0f56ef8331)

1. Use Private key (.p8) , Key ID & Issuer ID to obtain JWT:   

```js
let payload = {
  iss: APP_STORE_CONNECT_API_ISSUER_ID,
  aud: "appstoreconnect-v1",
  bid: "your.bundle.id"
};
const options = {
  expiresIn: '1h',
  algorithm: 'ES256',
  header: {
      alg: "ES256",
      kid: APP_STORE_CONNECT_API_KEY_ID,
      typ: "JWT"
  }
};
let jwtToken = jwt.sign(payload, APP_STORE_CONNECT_API_PRIVATE_KEY, options);
```
 
2. Getting the full purchase data:  

- https://developer.apple.com/documentation/appstorereceipts/verifyreceipt (obsolete)
  - Best answer to how to deal with that deprecation: https://stackoverflow.com/a/76461934/21917494
    - https://developer.apple.com/documentation/appstorereceipts/validating_receipts_on_the_device option is for native Swift code only
    - https://developer.apple.com/documentation/appstoreserverapi/get-transaction-info is an API Endpoint, which is suitable for non-native code.
    - Notifications is also an option ( https://developer.apple.com/documentation/appstoreservernotifications , https://developer.apple.com/documentation/appstoreservernotifications/app-store-server-notifications-v2 )
    - Maybe another way (haven't tried): https://developer.apple.com/documentation/appstoreserverapi/simplifying-your-implementation-by-using-the-app-store-server-library

PS: https://developer.apple.com/documentation/appstoreserverapi/get-transaction-history-v1 is also obsolete, use https://developer.apple.com/documentation/appstoreserverapi/get-transaction-info instead

```js
let verifyReceiptCallConfigs = {
    method: 'get',
    url: `https://api.storekit-sandbox.itunes.apple.com/inApps/v1/transactions/${transactionId}`,
    // url: `https://api.storekit.itunes.apple.com/inApps/v1/transactions/${transactionId}`,
    headers: { 
        'Authorization': `Bearer ${jwtToken}`
    }
};
let verifyReceiptCallResponse = await axios.request(verifyReceiptCallConfigs);
```

Important note: If you use StoreKit testing, you will get a "0" for `transactionId`. So you should use Sandbox testing, in order to get a proper `transactionId`. 

And then you can get a response like:
```
{
    "signedTransactionInfo": "eyJhb…”
}
```

Once you get the Apple-signed transaction and subscription information for your customer, you're all done!

Good tutorial about how to make JWT: https://www.youtube.com/watch?v=2ywnYVrzWC8     
Reference about how to make JWT: https://developer.apple.com/documentation/appstoreserverapi/creating-api-keys-to-authorize-api-requests   

Other resources:
- https://www.youtube.com/watch?v=Ip51kz7LjK4 (Very Good)
- https://www.youtube.com/watch?v=xxFWDwIO0Ww
- https://www.youtube.com/watch?v=lzQB0FFnxoQ

- https://developer.apple.com/videos/play/wwdc2022/10040/
- https://developer.apple.com/videos/play/wwdc2023/10141/
- https://developer.apple.com/videos/play/wwdc2023/10143/

### Data to keep to confirm/refute disputes later

**Android**

- purchaseToken
- orderId
- productId
- purchaseTime

There's also:
- Monetize > Reports > sales & retention data

**iOS**

- transactionId
- productId
- purchaseDate

There's also:
- Sales & Trends > aggregate reports
- Financial Reports > revenue summaries

### Check whether subsequent auto-renewing subscriptions succeeded

**Android**

From Google Support:

> You can verify your users' subscription statuses in several ways. The https://developer.android.com/reference/com/android/billingclient/api/BillingClient#queryPurchasesAsync(com.android.billingclient.api.QueryPurchasesParams,com.android.billingclient.api.PurchasesResponseListener) method via the Billing Client returns all active subscriptions. You can also use https://developer.android.com/google/play/billing/rtdn-reference#sub to be alerted of any changes in a subscription's status. Additionally, you can check the status using https://developers.google.com/android-publisher/api-ref/rest/v3/purchases.subscriptionsv2/get#http-request . Note that the `purchaseToken` for each subscription remains the same upon renewal.

Also: https://discord.com/channels/178391822186315777/1388714085389959329

> Technically it's just called a "token", and it's defined as "The token provided to the user's device when the subscription was purchased.". It does give you a way to look up the latest order ID for the subscription, so I guess an "order" would be the user spending money to renew the subscription.

See also: https://developers.google.com/android-publisher/api-ref/rest/v3/purchases.subscriptionsv2#subscriptionstate

So, just call this again: `GET https://androidpublisher.googleapis.com/androidpublisher/v3/applications/{packageName}/purchases/subscriptionsv2/tokens/{purchaseToken}`

The other option is to use some kind of webhook/notifications:   
- Pub/Sub
- https://developer.android.com/google/play/billing/rtdn-reference

**iOS**

Call the Subscriptions Status API:   
- https://www.youtube.com/watch?v=Ip51kz7LjK4&t=480s
- https://developer.apple.com/documentation/appstoreserverapi/get-all-subscription-statuses

So just call `GET https://api.storekit.itunes.apple.com/inApps/v1/subscriptions/{originalTransactionId}`

The other option is to use App Store Server Notification:   
- https://www.youtube.com/watch?v=Ip51kz7LjK4&t=1345s , `DID_RENEW`

Another good informational tutorial: https://www.youtube.com/watch?v=Z1N4ar9nfR4

Maybe another possible option (I haven't tried): `getAvailablePurchases (onlyIncludeActiveItems)` https://github.com/hyochan/react-native-iap/issues/2631#issuecomment-1847843095

### Cancellation

![](https://github.com/user-attachments/assets/7465dbfa-db43-40cb-b2ab-d15bdf9b9297)

https://github.com/hyochan/react-native-iap/blob/main/docs/docs/faq.mdx#how-can-a-user-cancel-a-subscription-in-my-app

**Android**

How to cancel: https://support.google.com/googleplay/answer/7018481?hl=en&co=GENIE.Platform%3DAndroid

Webhook that fires when cancellation happens: https://developer.android.com/google/play/billing/rtdn-reference

**iOS**

How to cancel: https://www.youtube.com/shorts/VhEVpWFWG48

Webhook that fires when cancellation happens: https://developer.apple.com/documentation/appstoreservernotifications 

More info: 
- https://developer.apple.com/help/app-store-connect/manage-subscriptions/enable-billing-grace-period-for-auto-renewable-subscriptions
- https://developer.apple.com/forums/thread/85636 (unsure ?)

### Fees

- https://developer.apple.com/help/app-store-connect/distributing-apps-in-the-european-union/commissions-fees-and-taxes
- https://support.google.com/googleplay/android-developer/answer/112622?hl=en

## Another good tutorial of plain IAP and Subscriptions in React Native

- https://www.youtube.com/watch?v=L7TSyoTP2gg
- https://medium.com/@subtain.techling/subscription-in-react-native-a-comprehensive-guide-75fa1ec34f95

# With RevenueCat

- https://www.youtube.com/watch?v=QxHeZiW4KCA
- https://www.youtube.com/live/bE6eyZcU89U
- https://www.youtube.com/watch?v=IbviHzKHDXY
- https://www.youtube.com/watch?v=UErKquhKUVA
- https://www.youtube.com/live/i5UqNMZUUKM
- https://github.com/RevenueCat/react-native-purchases
- https://www.revenuecat.com/blog/engineering/ios-in-app-subscription-tutorial-with-storekit-2-and-swift
- https://www.revenuecat.com/docs/getting-started/entitlements/android-products
- https://www.revenuecat.com/blog/engineering/expo-in-app-purchase-tutorial
  - https://www.revenuecat.com/docs/getting-started/installation/reactnative

# FAQ

## Testing without real money (ie: with dummy tester)

### Android

This tutorial should cover it all: https://www.youtube.com/watch?v=u5p1P0gCmJo   
In short, create some Licensed Testers in Google Play Console, verify those emails, then use those accounts in Google Play Store.

![](https://github.com/user-attachments/assets/678d4d11-6c36-4645-8148-e517ffe6d15f)

Then sign into Play Store using that account. It works on both emulators and real phones.

More documentation: https://developer.android.com/google/play/billing/test 

### iOS

#### With real iPhones

Create sandbox tester account here: https://appstoreconnect.apple.com/access/users/sandbox   

![](https://github.com/user-attachments/assets/98627822-68d8-41fd-88ce-52990b1751ec)

Follow this tutorial: https://www.youtube.com/watch?v=GeB2ws0YgsQ   

Then you also get email to verify your email and may subsequently setup a 2FA.

Enable iPhone's developer mode. Check iPhone > Settings > Privacy and Security. If you don't see Developer Mode, then enable it.

iPhone > Settings > Developer > Sandbox Apple Account 
 
Now get your app via TestFlight. Learn how to use TestFlight here: https://github.com/atabegruslan/Notes/wiki/Testing#testflight

Once you got your app installed, find your subscription button and press it. You will see:

![](https://github.com/user-attachments/assets/395b6aa4-1bdb-4fce-a676-52ac5392162b)

Then click the Apple icon on your Mac's top left > System Settings. Add your Apple account here in order to receive 2FAs.

![](https://github.com/user-attachments/assets/fed54461-f026-45a8-a9da-f947436a5b5f)

Then you'll either see successful or unsuccessful result.

More documentation:   
- https://developer.apple.com/help/app-store-connect/test-in-app-purchases/overview-of-testing-in-sandbox 
- https://developer.apple.com/documentation/storekit/testing-in-app-purchases-with-sandbox

#### With Simulator

StoreKit Testing:    
- https://developer.apple.com/documentation/Xcode/setting-up-storekit-testing-in-xcode 
- https://developer.apple.com/videos/play/wwdc2020/10659
- https://www.youtube.com/watch?v=Nf-6IeGXRTY 

In xCode: Create a StoreKit Config File (named Products) and an InApp Consumable.  

![](https://github.com/user-attachments/assets/d8a03710-f7d4-483d-96d7-cdbdba55203b)

Then edit the Schema to include the StoreKit Config file.   

![](https://github.com/user-attachments/assets/07916c8a-e4ad-4f8f-ac85-e3a536f1f7a1)

Then run Simulator from xCode (Press the Play button near the top left of xCode).

If you are using React Native, then DONT run it via the React Native script in terminal. You must run it from xCode, otherwise the StoreKit config file won't be taken into account.

If you are using React Native Expo, and after you pressed the Play button in xCode, you got the error saying that it cant connect to the server. Then you need to first run in the terminal `npx expo run:ios` and keep it running. Then run from xCode by pressing the Play button.

## Testing long period subscriptions

### Android

![](https://github.com/user-attachments/assets/151965db-3895-44da-988e-48b7971f2fab)

### iOS

![](https://github.com/user-attachments/assets/8cd474e5-e7c5-4154-b3ee-38a9c596a1ff)

More documentations:   
- https://developer.apple.com/documentation/storekit/testing-an-auto-renewable-subscription

## Testing - force fail (or whatever other) results

### Android

![](https://github.com/user-attachments/assets/9c682a18-7985-4530-8f34-561a2a18f83d)

### iOS

https://developer.apple.com/documentation/storekit/testing-failing-subscription-renewals-and-in-app-purchases

## Where money come from

### Android

GooglePay / Google Play Store, or physically via a shop

![](https://github.com/user-attachments/assets/0b9ecab6-2c41-4731-bf47-5fa85c988502)

### iOS

Apple pay (which is just a wrapper around credit cards, paypal, momo, ...) or iTunes wallet

## How do money ultimately reach you

### Android

Ensure your info is setup here:

![](https://github.com/user-attachments/assets/768a84e9-f06d-4aea-8faa-e3c54b35949a)

More info:   
- https://developer.android.com/google/play/billing 
- https://support.google.com/googleplay/android-developer/answer/10281818?hl=en 

### iOS

Ensure your info is setup here:   
https://appstoreconnect.apple.com > "Agreements, Tax & Banking"   

More info: https://developer.apple.com/help/app-store-connect/getting-paid/overview-of-receiving-payments   

## Change display names

## Google Play

To edit your app's details (such as app's name, description, screenshots, and promo video) on the Main store listing page (Grow users > Store presence > Main store listing).

## App Store Connect

Todo

---

# Other general and useful resources

## Android

- https://developer.android.com/google/play/billing/integrate
- https://developer.android.com/google/play/billing/subscriptions
- https://support.google.com/googleplay/android-developer/answer/1153481?hl=en&sjid=10682715252229488722-NC
- https://support.google.com/googleplay/android-developer/answer/140504?hl=en-GB&sjid=18411447860957700209-NC

## iOS

- https://developer.apple.com/storekit
- https://developer.apple.com/videos/play/wwdc2021/10114
- https://developer.apple.com/help/app-store-connect/offer-promo-codes/request-and-manage-promo-codes
- https://developer.apple.com/in-app-purchase
- https://developer.apple.com/app-store/subscriptions

