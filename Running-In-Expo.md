### Use the following steps when testing the project in EXPO 

1. `expo init FYPexpo` then select bare minimum work flow to create the project 
2. Copy the `App.js` contents from the **react-native** project and paste them in the **expo project**.
3. Change the functional App component to class component (_This is because of the 5th step_)
4. Copy the src folder to your project folder

5. Put this under the App class component

   ` async componentWillMount() {`

      `await Expo.Font.loadAsync({`

      `'Roboto': require('native-base/Fonts/Roboto.ttf'),`

      `'Roboto_medium': require('native-base/Fonts/Roboto_medium.ttf'),});}`

      ### Otherwise it gives an Loading font native-base error 

    **fontFamily 'Roboto_medium' is not a system font and has not been loaded through Exponent.Font.loadAsync**

6. Then install the following packages

    `expo install expo-splash-screen`

    `npm i @react-navigation/native @react-navigation/stack @react-native-community/masked-view  native-base react-native-paper @react-native-community/datetimepicker --save`

> If any other error occurs , read the console log and **install the missing packages** in your project


> to start project via usb-debugging  
  ` expo start --localhost --android`
