# Google Authentication

1. Create a new Flutter project
1. Replace the `main.dart` with this [file](https://github.com/flutter/plugins/blob/master/packages/google_sign_in/google_sign_in/example/lib/main.dart)
1. Install `google_signin` and `http` package in pubspec.yml file.
1. [Sign](https://flutter.dev/docs/deployment/android#signing-the-app) the app.
1. Add/update the following code in `android/app/build.gradle` file
```
 signingConfigs {
        release {
           keyAlias keystoreProperties['keyAlias']
           keyPassword keystoreProperties['keyPassword']
           storeFile keystoreProperties['storeFile'] ? file(keystoreProperties['storeFile']) : null
           storePassword keystoreProperties['storePassword']
        }
         debug {
           keyAlias keystoreProperties['keyAlias']
           keyPassword keystoreProperties['keyPassword']
           storeFile keystoreProperties['storeFile'] ? file(keystoreProperties['storeFile']) : null
           storePassword keystoreProperties['storePassword']
        }
   }

   buildTypes {
       release {
           signingConfig signingConfigs.release
       }
        debug {
           signingConfig signingConfigs.debug
       }
   }
```
_The keys mentioned are added when following step-4_

6. Create a oauth client id. You will need to add the sha-1 key created on the step when signin the flutter application. Add also the name of the application from AndroidManifest.yml


##### References
1. [Without using Firebase](https://github.com/dwyl/learn-flutter/issues/4#issuecomment-578737531)