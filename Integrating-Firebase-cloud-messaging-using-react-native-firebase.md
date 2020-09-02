### Implementing Firebase cloud messaging for React Native

First Install react-native-firebase and asyncStorage to the project
npm install --save react-native-firebase
npm install @react-native-community/AsyncStorage

configure Android Project 

**MainApplication.java**

`import io.invertase.firebase.messaging.RNFirebaseMessagingPackage;`

`import io.invertase.firebase.notifications.RNFirebaseNotificationsPackage;`

 `@Override`

        `protected List<ReactPackage> getPackages() {`

          `@SuppressWarnings("UnnecessaryLocalVariable")`

          `List<ReactPackage> packages = new PackageList(this).getPackages();`

          `// Packages that cannot be autolinked yet can be added manually here, for example:`

          `// packages.add(new MyReactNativePackage());`
       
          `packages.add(new RNFirebaseMessagingPackage()); // add this line `
          
  `packages.add(new RNFirebaseNotificationsPackage()); // add this line `
  
        `return packages;`
  
      `}`

**build.gradle**

` implementation "com.google.firebase:firebase-messaging:20.1.5"`

 `implementation "com.google.android.gms:play-services-base:17.2.1"`
 
`implementation "com.google.firebase:firebase-core:16.0.8"`

 `compile(project(':react-native-firebase')) {   `

  `transitive = false }`

end of the page

`apply plugin: 'com.google.gms.google-services'`


### AndroidManifest.xml

<manifest …>
  <!-- Add this lines  -->
  <uses-permission android:name="android.permission.INTERNET" />
  <uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" />
  <uses-permission android:name="android.permission.VIBRATE" />
  
  <application ...>

  <!-- If we want to schedule local notifications, we must also add the following -->

    <receiver android:name="io.invertase.firebase.notifications.RNFirebaseNotificationReceiver"/>
      <receiver 
        android:enabled="true"
        android:exported="true"
        android:name="io.invertase.firebase.notifications.RNFirebaseNotificationsRebootReceiver">
        <intent-filter>
          <action android:name="android.intent.action.BOOT_COMPLETED"/>
          <action android:name="android.intent.action.QUICKBOOT_POWERON"/>
          <action android:name="com.htc.intent.action.QUICKBOOT_POWERON"/>
          <category android:name="android.intent.category.DEFAULT" />
        </intent-filter>
      </receiver>
      <receiver android:name="io.invertase.firebase.notifications.RNFirebaseBackgroundNotificationActionReceiver" android:exported="true">
      <intent-filter>
        <action android:name="io.invertase.firebase.notifications.BackgroundAction"/>
      </intent-filter>
    </receiver>
    <service android:name="io.invertase.firebase.notifications.RNFirebaseBackgroundNotificationActionsService"/>
    
    <!-- Add this line for Message service  -->
    <service android:name="io.invertase.firebase.messaging.RNFirebaseMessagingService">
      <intent-filter>
        <action android:name="com.google.firebase.MESSAGING_EVENT" />
      </intent-filter>
    </service>
    
   <!-- Add this line to enable backgound messaging services -->
   <service android:name="io.invertase.firebase.messaging.RNFirebaseBackgroundMessagingService"/>

  </application>
</manifest>


### App.js

import React, { Component } from "react";
import { Alert, View } from "react-native";
import AsyncStorage from '@react-native-community/async-storage';
import firebase from "react-native-firebase";

class App extends Component {

  async componentDidMount() {
    //we check if user has granted permission to receive push notifications.
    this.checkPermission();
    // Register all listener for notification 
    this.createNotificationListeners();
  }

  async checkPermission() {
    const enabled = await firebase.messaging().hasPermission();
    // If Premission granted proceed towards token fetch
    if (enabled) {
      this.getToken();
    } else {
      // If permission hasn’t been granted to our app, request user in requestPermission method. 
      this.requestPermission();
    }
  }

  async getToken() {
    let fcmToken = await AsyncStorage.getItem('fcmToken');
    if (!fcmToken) {
      fcmToken = await firebase.messaging().getToken();
      if (fcmToken) {
        // user has a device token
        await AsyncStorage.setItem('fcmToken', fcmToken);
      }
    }
  }

  async requestPermission() {
    try {
      await firebase.messaging().requestPermission();
      // User has authorised
      this.getToken();
    } catch (error) {
      // User has rejected permissions
      console.log('permission rejected');
    }
  }

  async createNotificationListeners() {

    // This listener triggered when notification has been received in foreground
    this.notificationListener = firebase.notifications().onNotification((notification) => {
      const { title, body } = notification;
      this.displayNotification(title, body);
    });

    // This listener triggered when app is in backgound and we click, tapped and opened notifiaction
    this.notificationOpenedListener = firebase.notifications().onNotificationOpened((notificationOpen) => {
      const { title, body } = notificationOpen.notification;
      this.displayNotification(title, body);
    });

    // This listener triggered when app is closed and we click,tapped and opened notification 
    const notificationOpen = await firebase.notifications().getInitialNotification();
    if (notificationOpen) {
      const { title, body } = notificationOpen.notification;
      this.displayNotification(title, body);
    }
  }


  displayNotification(title, body) {
    // we display notification in alert box with title and body
    Alert.alert(
      title, body,
      [
        { text: 'Ok', onPress: () => console.log('ok pressed') },
      ],
      { cancelable: false },
    );
  }

  render() {
    return (
      <View style={{ flex: 1 }}>
        <Text>React Native Push Notification</Text>
      </View>
    );
  }
}

export default App;
