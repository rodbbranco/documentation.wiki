Source: https://docs.expo.dev/

# Expo Set up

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
`tsconfig.json` this file contains the rules that Typescript will use to enforce type safety.
`package.json` this file contains the project dependencies, scripts and metadata.
`app.json` this file contains the configuration objects for the project. It's called the app config.