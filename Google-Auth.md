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



6. Run (eg) `keytool -list -v -keystore C:\Users\MG\Desktop\test.jks -alias test` to view the sha-1.
1. Go to [Google developer console](https://console.developers.google.com/)
1. Create a OAuth client id. 
![Image of google auth id create page](https://user-images.githubusercontent.com/6057298/73176590-b0329100-4104-11ea-8d10-298f96546747.png)
1. You might be needing to give consent before adding a credential.

With this, the application should work!


***


##### References
1. https://github.com/dwyl/learn-flutter/issues/4#issuecomment-578737531
1. https://flutterowl.com/flutter-google-login/