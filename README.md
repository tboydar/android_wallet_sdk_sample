# CYBAVO Wallet App SDK for Android

This 2019 sample shows how the CYBAVO Android client combines sign-in, wallet screens, PIN recovery and payment intents. This fork is for source review. The original SDK repository and hosted services may no longer be available. Use isolated test data only. Do not import a real wallet or use live funds.

[Wallet list](image/sc_wallet_list.png) · [Wallet details](image/sc_wallet_detail.png) · [Application entry point](app/src/main/java/com/cybavo/example/wallet/WalletApplication.java) · [Push notifications](docs/PushNotification.md)

## Local prerequisites

- The [Android module](app/build.gradle) uses SDK 28, the CYBAVO Wallet SDK and the Google Services plugin. The build requires access to the original Maven repository. Keep its URL, username and password in untracked `local.properties` under the names `walletsdk.maven.url`, `walletsdk.maven.username` and `walletsdk.maven.password`.
- For a private test environment, supply your own `app/google-services.json`. Copy only the four string resources in [config.xml](app/src/main/res/values/config.xml) into a `<resources>` element in `app/src/debug/res/values/local_config.xml`. Set the HTTPS test endpoint, API code and Google and WeChat client identifiers there. Anything in an Android resource is visible in the built app.
- Register the sample package and your own local debug certificate fingerprint with the test service. This fork uses the Android debug signing defaults and supplies no release signing configuration. Never reuse the sample signing files from earlier revisions.

## Source map

| Area | Files to inspect |
| --- | --- |
| Sign-in and session state | [Authentication package](app/src/main/java/com/cybavo/example/wallet/auth) |
| Wallet screens and navigation | [Main activity](app/src/main/java/com/cybavo/example/wallet/MainActivity.java) and [navigation fragment](app/src/main/java/com/cybavo/example/wallet/NavFragment.java) |
| Payment intent fields | [PayActivity](app/src/main/java/com/cybavo/example/wallet/pay/PayActivity.java) and [PayFragment](app/src/main/java/com/cybavo/example/wallet/pay/PayFragment.java) |
| PIN recovery | [Original recovery screen](image/sc_pin_restore.png) |

## Which configuration does a debug build use?

A local resource can override a value without changing the checked-in XML. For example, trace the resource named `default_endpoint` through these two source sets.

| Source set | Input | Expected result |
| --- | --- | --- |
| Main | [Shared placeholders](app/src/main/res/values/config.xml) | Every variant starts with these values. |
| Debug | Optional, ignored `app/src/debug/res/values/local_config.xml` | The debug resource with the same name takes priority. A release build does not read this file. |

The filename can differ because Android matches these string resources by type and name. Compare the [Android source set rules](https://developer.android.com/build/build-variants) with the [module settings](app/build.gradle). Both build types set the cleartext traffic placeholder to false in the [manifest](app/src/main/AndroidManifest.xml).

To review this without building, verify that `git check-ignore app/src/debug/res/values/local_config.xml` prints the path and that the shared XML still contains placeholders. This checks version control hygiene only. A value packaged with the app is readable by the client.
