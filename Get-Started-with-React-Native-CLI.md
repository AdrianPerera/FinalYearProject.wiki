# Welcome to the FinalYearProject wiki!

HAXM is _Hardware Accelerated Execution Manager (HAXM)_. HAXM is a cross-platform hardware-assisted **virtualisation engine**.

To verify that Intel HAXM is running, open a Command Prompt window with administrator privileges (Run as Administrator) and execute the following command:
sc query intelhaxm

If Intel HAXM is working, the command will show a status message indicating that the state is: "4 RUNNING".

## To stop or start Intel HAXM, use these commands:
Stop:
`sc stop intelhaxm`

Start:
`sc start intelhaxm`

***

At the beginning of the project there were some minor issues with the gradle version and android plugin. Here are the steps taken

1. Deleted build.gradle file and failed
2.  `cd android && ./gradlew clean && ./gradlew :app:bundleRelease`
3. read the compatible android gradle plugin and gradle version and changed them in the build.gradle file and gradle.properties file to 4.0.0 and 6.1.1 . 
4. Then ran the command  `npx react-native run-android`


### When trying to use the package react-native-router-flux(_Later I changed it to react-navigation_) you need to install the prerequisite libraries first, to get them working 

`react-native-screens  by yarn add react-native-screens`

`react-native-gesture-handler by yarn add react-native-gesture-handler`

`react-native-reanimated by yarn add react-native-reanimate`

When using reanimate package there is a warning sign coming from the debugger saying **useNativeDriver** is not mentioned. For some animations you can set it to true and some false. However either method is fine since this will send the Animation code to the Native driver first and then it will render from there instead of using the bridge always. 

while building up the App another set of community components had to be included. That was from native-base package. such as Form, Item , Checkbox , button 

`npm install native-base --save`

`react-native link native-base` _(this command will link the package installed to the project you are working on but in the recent version it is deprecated)_

### And there are some peer dependencies which needed 

`npm install react-native-vector-icons @react-native-community/masked-view @react-navigation/native @react-navigation/stack`

`react-native link react-native-vector-icons`

and to the android/app/build file the following lines were added 

`project.ext.vectoricons = [`
    `iconFontNames: [ 'MaterialIcons.ttf', 'EvilIcons.ttf' ] // Name of the font files you want to copy`
`]`

`apply from: "../../node_modules/react-native-vector-icons/fonts.gradle"`

And the gradle compiled successfully without giving any error.

> react-native-router-flux is later deprecated in the project by using react-navigation package. I used it since it is gives the flexibility to handle many navigation methods (stack,Drawer,Tab).


@react-native-comunity/AsyncStorage package was installed, and for android some configurations had to be added manually

[refer documentation](https://react-native-community.github.io/async-storage/docs/link#android)

And a problem evoked 
`> Task :app:mergeExtDexDebug FAILED`
if this is the case then add the following line to your /android/app/build.gradle file

`compileOptions {`

    `sourceCompatibility JavaVersion.VERSION_1_8`

    `targetCompatibility JavaVersion.VERSION_1_8`

`}`

`defaultConfig {`
    `applicationId "xxxxx"`
    `minSdkVersion rootProject.ext.minSdkVersion`
    `targetSdkVersion rootProject.ext.targetSdkVersion`
    `versionCode 1`
    `versionName "1.0"`

    `multiDexEnabled true //add this line`

`}`

`}`

