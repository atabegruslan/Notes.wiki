# SSE

![](https://github.com/user-attachments/assets/753fc4ed-7693-4cde-9ec1-60f8bf2eeb89)

- https://www.youtube.com/watch?v=1cFyfT0m3bA
- https://www.youtube.com/watch?v=4HlNv1qpZFY
- https://www.youtube.com/watch?v=6QnTNKOJk5A

---

# Websockets

- https://www.youtube.com/watch?v=1BfCnjr_Vjg

Some Websocket libraries are built atop those async technologies

## Socket IO

- Build atop Websockets
- https://socket.io/docs/v4
- https://socket.io/docs/v4/client-socket-instance

### Check Socket IO with Postman

https://gist.github.com/atabegruslan/78690f99b0c9994c1938ef9845f1096f

### Socket IO with Auth

Backend

```
const socketIo = require("socket.io")(server);
socketIo.on("connection", (socket) => {
    // Here you have 
    //      socket.handshake.query      POSTMAN params
    //      socket.handshake.headers    POSTMAN headers
    //      socket.handshake.auth       Not supported in POSTMAN yet, but can via code. https://stackoverflow.com/a/70975533
```

Frontend

```
const socket = io.connect('https://{domain}',{
    auth: {
        username, password
    }
})
```

https://viblo.asia/p/authentication-cho-socketio-maGK78n9Zj2

## Socket and log file

- https://segment.com/blog/how-to-make-async-requests-in-php
	- https://stackoverflow.com/questions/124462/how-to-make-asynchronous-http-requests-in-php/2924987#2924987

## Plain PHP

- https://tsh.io/blog/php-websocket (GOOD)
- https://dev.to/robertobutti/websocket-with-php-4k2c
- https://stackoverflow.com/questions/14512182/how-to-create-websockets-server-in-php

## Laravel

- Ably
- Pusher
- Laravel Websockets (free Pusher, made obsolete by Reverb): https://github.com/Ruslan-Aliyev/laravel-websockets
- Reverb (built atop ReactPHP)
    - https://www.youtube.com/watch?v=TkYXIHgdrgA
    - https://www.youtube.com/watch?v=rMtlrsnChxw 

## Corresponding JS

- Echo
- Soketi

---

# Chat

Chat normally relies on Websockets

**Examples**

- PHP, Ratchet: https://github.com/Ruslan-Aliyev/chat-php-ratchet
- Laravel Websockets: https://medium.com/@lfoster49203/building-real-time-applications-with-laravel-and-websockets-1f0e4465ef3a
- Laravel Chatify: https://www.youtube.com/watch?v=9tj7sz-JF3Q
- Node, WebSocket: https://github.com/Ruslan-Aliyev/chat-NodeJS-WebSocket
- Node, socket.io: https://github.com/Ruslan-Aliyev/chat-NodeJS-SocketIo
- Node, React, socket.io: https://github.com/Ruslan-Aliyev/chat-NodeJS-ReactJS-SocketIo
- Strapi v4, React, socket.io: https://github.com/Ruslan-Aliyev/chat-Strapi-ReactJS-SocketIo
- Node, React Native, socket.io: https://github.com/Ruslan-Aliyev/chat-NodeJS-ReactNative-SocketIo
- Strapi v4, React Native, socket.io: https://github.com/Ruslan-Aliyev/chat-Strapi-ReactNative-SocketIo
- Java: https://github.com/Ruslan-Aliyev/chat-java
- Express, React, socket.io: https://www.freecodecamp.org/news/build-a-realtime-chat-app-with-react-express-socketio-and-harperdb
- Zendesk: https://developer.zendesk.com/documentation/apps/build-an-app/build-your-first-chat-app/part-1-laying-the-groundwork
	- https://en.wikipedia.org/wiki/Zendesk

**Ones that don't rely on Websockets**

- PHP, AJAX: https://gist.github.com/atabegruslan/0cc6e074dc3f8709e17aa2e63e1520dd
- RabbitMQ & PHP: https://github.com/Ruslan-Aliyev/chat-php-rabbitmq

---

# WebRTC

![](https://github.com/user-attachments/assets/bd3d6f3f-2c0a-47a8-8f10-c728645d4a08)

### Free STUN servers

- stun.l.google.com: 19302
- stun1.l.google.com: 19302
- stun2.1.google.com: 19302
- stun3.l.google.com: 19302
- stun4.l.google.com: 19302
- stun01.sipphone.com
- stun.ekiga.net
- stun.fwdnet.net

### Basic WebRTC (intrinsic to every modern web browser)

[![](http://img.youtube.com/vi/g42yNO_dxWQ/0.jpg)](http://www.youtube.com/watch?v=g42yNO_dxWQ "Best Youtube Tutorial about WebRTC")

See: https://github.com/Ruslan-Aliyev/WebRTC_Plain_JS

See also: https://www.youtube.com/watch?v=k3qx7-5_Tjk

Other helpful tutorials:

- https://www.youtube.com/watch?v=WmR9IMUD_CY
    - https://github.com/fireship-io/webrtc-firebase-demo
- https://www.youtube.com/watch?v=SsN4gl_wV_8&list=PLsOU6EOcj51fvJK7Z5sb5qM57NU8vYhTy

### Using a library wrapping around WebRTC

- Using the `simple-peer` library: 
    - https://www.youtube.com/watch?v=BpN6ZwFjbCY
        - https://github.com/coding-with-chaim/react-video-chat
- Using the `peerjs` library: 
    - https://www.youtube.com/watch?v=DvlyzDZDEq4
        - https://github.com/WebDevSimplified/Zoom-Clone-With-WebRTC
- Other libraries: https://www.quora.com/Which-is-the-best-WebRTC-JavaScript-library-PeerJS-or-EasyRTC

- WebRTC & React Native: 
    - https://www.youtube.com/watch?v=r-IlbcKoSRg
    - https://github.com/react-native-webrtc/react-native-webrtc
        - https://unpkg.com/browse/@livekit/react-native-webrtc@125.0.4
        - https://unpkg.com/browse/react-native-webrtc@1.69.0
    - NOTE!: Cant use Expo Go
        - https://stackoverflow.com/questions/78806644/cant-use-webrtc-on-expo-go
        - https://www.daily.co/blog/deploying-webrtc-on-an-expo-react-native-app-2

### Using a WebRTC platform

- Using the Daily Co platform: https://www.daily.co
    - https://dashboard.daily.co
- Other platforms: https://www.zegocloud.com/blog/webrtc-api

Comparing pure WebRTC to a WebRTC platform: https://www.videosdk.live/webrtc-vs-daily

### Daily Co
- Tutorials:
    - https://docs.daily.co/guides/products/client-sdk#demo-apps-and-tutorials
    - https://github.com/daily-demos
        - https://docs.daily.co/guides/products/audio-only
- Support:
    - https://www.daily.co/company/contact/support

#### Plain JS:
- Requires:
    - In plain HTML & JS: `<script crossorigin src="https://unpkg.com/@daily-co/daily-js"></script>`
    - In HTML and NPM: `@daily-co/daily-js`
- Examples
    - Daily-Co in HTML & JS: https://gist.github.com/atabegruslan/99768ea0d4ce979716511a33676eb841
    - Daily-Co in HTML & NPM: https://gist.github.com/atabegruslan/7e4e2a21ea27325e334febf11be4068d
- Documentations: 
    - https://www.npmjs.com/package/@daily-co/daily-js/v/0.9.4-beta.1
    - https://docs.daily.co/reference/daily-js
        - https://docs.daily.co/reference/daily-js/daily-call-client/properties
        - https://docs.daily.co/reference/daily-js/instance-methods
            - https://docs.daily.co/reference/daily-js/instance-methods/set-local-audio
    - Daily's Prebuild: https://docs.daily.co/guides/products/prebuilt
        - So with Prebuild, use `callFrame` https://docs.daily.co/reference/daily-js/factory-methods/create-frame
        - and with non-Prebuild, it all revolves around `callObject` https://docs.daily.co/reference/daily-js/factory-methods/create-call-object
- Tutorials:
    - https://github.com/daily-demos/daily-samples-js/tree/main/samples/client-sdk/getting-started-daily-js
- Common problems:
    - https://stackoverflow.com/questions/30014090/uncaught-typeerror-cannot-read-property-appendchild-of-null/58824439#58824439
    - https://github.com/daily-co/daily-js/?tab=readme-ov-file#strictmode-false-will-no-longer-allow-multiple-call-instances

#### In Node <-> Daily and its API
- https://www.youtube.com/watch?v=EukhMNNosXw
    - https://github.com/michaelkitas/Dailyco-Video-Chat
- https://www.daily.co/blog/deploy-a-daily-co-backend-node-js-server-instantly/

#### ReactJS
- Requires:
    - `"@daily-co/daily-js": "^0.73.0",`
    - `"@daily-co/daily-react": "^0.22.0",`
        - https://www.npmjs.com/package/@daily-co/daily-react
        - https://docs.daily.co/reference/daily-react
- Examples
    - Prebuild: https://github.com/Ruslan-Aliyev/Daily_React/blob/master/src/Prebuild.jsx
    - Non-Prebuild: https://github.com/Ruslan-Aliyev/Daily_React/blob/master/src/NonPrebuild.jsx
- Good Demo:
    - https://github.com/daily-solutions/daily-react-kitchen-sink
- Tutorials:
    - https://dev.to/trydaily/build-a-video-chat-app-in-minutes-with-react-and-daily-js-481c
    - https://github.com/kimberleehowley/daily-demos/blob/master/react-demo/src/index.js
    - https://www.daily.co/blog/building-a-custom-video-chat-app-with-react
- Common problems:
    - `Uncaught Error: Duplicate DailyIframe instances are not allowed`, which is because React renders one of these functions multiple times: `Daily.createCallObject` or `Daily.createFrame`
        - In React Prebuild, use: https://docs.daily.co/reference/daily-react/use-call-frame
        - In React non-Prebuild, `<DailyProvider dailyConfig={} startCameraOff=false startMicOff=false />` intrinsically takes care of that. https://docs.daily.co/reference/daily-react/daily-provider (PS: This ONLY works on React, not React Native)

#### React Native
- Requires:
    - `"@config-plugins/react-native-webrtc": "^8.0.0",`        
    - `"@daily-co/config-plugin-rn-daily-js": "^0.0.5",`        
    - `"@daily-co/react-native-daily-js": "^0.70.0",`          
        - https://docs.daily.co/reference/rn-daily-js 
        - https://docs.daily.co/reference/rn-daily-js/daily-call-client/properties
    - `"@daily-co/react-native-webrtc": "118.0.3-daily.2",` 
- Examples:
    - https://github.com/Ruslan-Aliyev/Daily_React_Native
    - https://github.com/Ruslan-Aliyev/Daily_React_Native-Provider_Pattern
- Good Demo:
    - https://github.com/daily-co/react-native-daily-js-playground 
- Tutorials:
    - https://github.com/daily-demos/daily-expo-demo    
    - https://github.com/daily-demos/daily-bots-react-native-demo
    - https://github.com/daily-demos/react-native-live-streaming
    - https://github.com/daily-co/react-native-daily-js 

#### Non Coding
- Tutorials:
    - https://medium.com/geekculture/easiest-way-to-add-daily-co-video-call-support-to-your-react-app-19ad97441df3
