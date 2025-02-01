Source: https://docs.expo.dev/

# Expo Setup

### Create expo project:
`npx create-expo-app@latest`

This command also installs dependencies.

### Set up the environment
At first, we can choose Android or IOS device using Expo Go: https://docs.expo.dev/get-started/set-up-your-environment/?platform=ios&device=physical&mode=expo-go

**Start development server**   
`npx expo start`

Scan the QR code with Expo Go (Android) or the Camera app (iOS). Expo Go app must be installed in your device.

This is what the app will look like:

<img src="https://github.com/user-attachments/assets/53393c9e-409b-4f39-af1c-c325454c34f0" height="400">


### 
**Configuration files explained:**
* `tsconfig.json` contains the rules that Typescript will use to enforce type safety.
* `package.json` contains the project dependencies, scripts and metadata.
* `app.json` contains the configuration objects for the project. It's called the app config. These options change the project's behaviour while developing, building, submitting or updating the app.

Note that in `app.json` React's `newArchEnable` is set to `true` by default. This new architecture is also known as a BRIDGELESS architecture. Before, we had to have a bridge to communicate between JavaScript and native mobile application code, which sometimes would lead to several communication issues. On the other hand, in the new architecture there is no bridge at all. React Native has introduced new methods to allow direct synchronous communication between JS and native code without the bridge.

### Reset project template
This allows to start from an empty project, cleaning up the example that came by default.

* Run `npm run reset-project`
* Rerun `npx expo start` to start the development server again
* Hit `r` on keyboard to reload the app.
* Delete the `app-example` folder

# Setup Routes
In the `the app directory`, create a `(root)` folder, and a `(tabs)` folder inside `(root)`. This is for organizational purposes only,  they won't display in the URL. 

<img width="152" alt="image" src="https://github.com/user-attachments/assets/b76beac7-9eb5-46de-be4a-d29dadfb4720" />

Source: https://docs.expo.dev/router/layouts/#groups  

Then, inside `(tabs)` we can create files to display screens that will include tabs. You can name these files whatever suits your app.
For now I'll call mine `explore.tsx` and `profile.tsx`

In my case, I'm developing an app to showcase basketball courts locations, so I'll add a `courts` folder inside `(root)`.   
Inside `courts` folder, create a new file `[id].tsx`:

<img width="240" alt="image" src="https://github.com/user-attachments/assets/46cf836e-a24b-4363-a0e4-ff23cd5ef4f3" />


Inside `[id].tsx` we can rename the functional component (in my case to `Court`), extract the `id` and then declare it to see in which court we're on like this:
```
import {SafeAreaView} from "react-native-safe-area-context";
import {Text} from "react-native";
import {useLocalSearchParams} from "expo-router";

const Court = () => {

    const {id} = useLocalSearchParams()
    return (
        <SafeAreaView>
            <Text>Court {id}</Text>
        </SafeAreaView>
    );
};

export default Courts;
```

In `index.tsx` we can do the following just to check if the routes are working:

```

import {View} from "react-native";
import {Link} from "expo-router";

export default function Index() {
    return (
    <View
      style={{
        flex: 1,
        justifyContent: "center",
        alignItems: "center",
      }}
    >
        <Link href="/explore">Explore</Link>
        <Link href="/profile">Profile</Link>
        <Link href="/courts/1">About</Link>
    </View>
  );
}


```

# Setup Nativewind
Nativewind is a styling library. Source: https://www.nativewind.dev/

Follow installation docs: https://www.nativewind.dev/getting-started/expo-router

**If after following the docs, tailwindcss is still not working, try the following:**
* In `metro.config.js`, check if the path to `global.css` is correct
* In `tailwind.config.js`, add `"./components/**/*.{js,jsx,ts,tsx}"` to the `content` array.

# Splash Screen
For some reason, the `expo-splash-screen` plugin doesn't seem to work. Instead, I added the `splash` property and it works:

```
"expo": {
    "name": "yourAppName",
    //(...)
    "icon": "./assets/images/yourAppIcon.png",
    "splash": {
      "image": "./assets/images/yourAppSplashScreenImage.png",
      "resizeMode": "contain",   // or cover
      "backgroundColor": "yourAppBgColor"
    },
```

# Sign-in Screen
[Example](https://github.com/rodbbranco/documentation/blob/main/auth/sign-in-ui)