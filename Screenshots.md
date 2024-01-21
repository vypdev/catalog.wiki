If your catalog page is using dummies, you can configure it to build screenshots from your components. 

> This sample uses [stringcare](https://pub.dev/packages/stringcare) for string resources management.

```dart
import 'package:catalog/catalog.dart';
import 'package:example/r.dart';
import 'package:stringcare/stringcare.dart';

class MainScreenDummy extends PreviewDummy {
  Dummy get baseDummy => Dummy(
        parameters: {
          'title': R.strings.title_app.string(),
          'infoText': R.strings.info_text.string(),
          'incrementCounter': () {
            // nothing to do here
          },
          'counter': 12345,
        },
      );

  @override
  List<Dummy> get dummies => [
        baseDummy.copyWith(
          description: 'iPhone 13 Max main screen',
          device: Device(
            deviceInfo: Devices.ios.iPhone13ProMax,
          ),
        ),
      ];
}
```

`catalog` by itself can't manage the screenshot storing. So before pressing the screenshot generation you have to run this command in your project:

```bash
dart run catalog:screenshots
```

Then your catalog page will allow you to build a high-resolution screenshot of your sample (or samples):

<img width="450" alt="Screenshot 2024-01-21 at 05 46 18" src="https://github.com/landamessenger/catalog/assets/1783618/3ccb127f-d86f-4b49-bd85-9e5d17dc0a35">


This is a sample of the logs when generating screenshots:

```log
$ dart run catalog:screenshots

Building package executable... (1.1s)
Built catalog:screenshots.
  ════════════════════════════════════════════
     📘 Catalog (v 1.0.0)                
  ════════════════════════════════════════════
  
Waiting for screenshots..
🖼️ Writing file: ./1705814570984.png
```

## Fastlane screenshots

This example is thought for Fastlane but you can configure it according to your needs.

The `outputFolder` places your generated screenshots inside your project. You have some options for `fastlane` preconfigured.

- `Screenshot.iOSFastlaneDirectory`: `ios/fastlane/screenshots/LOCALE`
- `Screenshot.macOSFastlaneDirectory`: `macos/fastlane/screenshots/LOCALE`
- `Screenshot.androidFastlaneDirectory`: `android/fastlane/metadata/android/LOCALE/images/phoneScreenshots`

You can set any output folder.

The `screenshots` field allows you to generate the exact screenshot size for AppStore and PlayStore. You can generate multiple screenshots with different sizes of each dummy.

```dart
import 'package:catalog/catalog.dart';
import 'package:example/r.dart';
import 'package:stringcare/stringcare.dart';

class MainScreenDummy extends PreviewDummy {
  Dummy get baseDummy => Dummy(
        parameters: {
          'title': R.strings.title_app.string(),
          'infoText': R.strings.info_text.string(),
          'incrementCounter': () {
            // nothing to do here
          },
          'counter': 12345,
        },
      );

  @override
  List<Dummy> get dummies => [
        baseDummy.copyWith(
          description: 'iPhone SE main screen',
          device: Device(
            deviceInfo: Devices.ios.iPhoneSE,
          ),
          screenshot: Screenshot(
            outputFolder: Screenshot.iOSFastlaneDirectory,
            screenshots: [
              IPhone55(
                index: 1,
              ),
            ],
          ),
        ),
        baseDummy.copyWith(
          description: 'iPhone 13 Max main screen',
          device: Device(
            deviceInfo: Devices.ios.iPhone13ProMax,
          ),
          screenshot: Screenshot(
            outputFolder: Screenshot.iOSFastlaneDirectory,
            screenshots: [
              IPhone65(
                index: 1,
              ),
            ],
          ),
        ),
        baseDummy.copyWith(
          description: 'iPad Pro 11 inch Gen 4 main screen',
          device: Device(
            deviceInfo: Devices.ios.iPadPro11Inches,
          ),
          screenshot: Screenshot(
            outputFolder: Screenshot.iOSFastlaneDirectory,
            screenshots: [
              IPadPro(
                index: 1,
              ),
              IPadPro3Gen(
                index: 1,
              ),
            ],
          ),
        ),
        baseDummy.copyWith(
          description: 'macOS main screen',
          device: Device(
            deviceInfo: Devices.macOS.macBookPro,
          ),
          screenshot: Screenshot(
            outputFolder: Screenshot.macOSFastlaneDirectory,
            screenshots: [
              MacOS(
                index: 1,
              ),
            ],
          ),
        ),
        baseDummy.copyWith(
          description: 'Samsung Galaxy S20 main screen',
          device: Device(
            deviceInfo: Devices.android.samsungGalaxyS20,
          ),
          screenshot: Screenshot(
            outputFolder: Screenshot.androidFastlaneDirectory,
            screenshots: [
              AndroidPhone(
                index: 1,
              ),
            ],
          ),
        ),
      ];
}
```

## Multi-language support

Well, for this step it is strongly recommended to use [stringcare](https://pub.dev/packages/stringcare) for string resources management. This is because `catalog` will generate a screenshot of your example in each language you want and `stringcare` will easily change it while the process is running.

Also working with strings becomes easy because you don't have to take care about the context:

```
// stringcare resources
R.strings.title_app.string()
```

Let's check the needed configuration for taking multi-language screenshots:

```dart
import 'package:catalog/catalog.dart';
import 'package:flutter/material.dart';
import 'package:stringcare/stringcare.dart';

import 'catalog/catalog_component.dart';
import 'r.dart';
import 'widgets/main_screen.dart';

void main() {
  /**
   * Available languages.
   */
  Stringcare().locales = [
    const Locale('en'),
    const Locale('es'),
    // set your needed locales
  ];

  /**
   * If you don't use [go_router] and launch [CatalogRunner] you need to provide
   * any kind of context.
   */
  Catalog().runnerRouterSet = (router) => Stringcare().router = router;

  /**
   * In order to capture screenshots of your app in different languages you
   * have to change the language programmatically.
   */
  Catalog().beforeCapture = Stringcare().refreshWithLocale;

  /**
   * CatalogRunner will run your app as normal
   * and will open the catalog if:
   *
   * - [CatalogRunner.enabled] is TRUE
   * - Run the project with: flutter run -d ANY_DEVICE --dart-define catalog=true
   */
  runApp(
    CatalogRunner(
      enabled: false,
      application: const MyApp(),
      route: CatalogComponent.route,
      supportedLocales: Stringcare().locales,
      localizationsDelegates: Stringcare().delegates,
    ),
  );
}
```

If you don't use [stringcare](https://pub.dev/packages/stringcare) you'll have to change the application language OTA when `Catalog().beforeCapture` is invoked:

```dart
Catalog().beforeCapture = (Locale locale) async {
  // change the application language OTA
};
```

Finally set your desired locales in your dummy file:

```dart
import 'package:catalog/catalog.dart';
import 'package:example/r.dart';
import 'package:stringcare/stringcare.dart';

class MainScreenDummy extends PreviewDummy {
  Dummy get baseDummy => Dummy(
        parameters: {
          'title': R.strings.title_app.string(),
          'infoText': R.strings.info_text.string(),
          'incrementCounter': () {
            // nothing to do here
          },
          'counter': 12345,
        },
      );

  @override
  List<Dummy> get dummies => [
        baseDummy.copyWith(
          description: 'iPhone SE main screen',
          device: Device(
            deviceInfo: Devices.ios.iPhoneSE,
          ),
          screenshot: Screenshot(
            outputFolder: Screenshot.iOSFastlaneDirectory,
            locales: Stringcare().locales,   // <-- set here your application locales. if you used stringcare you can simply set the active locales
            screenshots: [
              IPhone55(
                index: 1,
              ),
            ],
          ),
        ),
      ];
}
```

This is a sample of the logs when generating screenshots for all the stores:

```log
$ dart run catalog:screenshots

Building package executable... (1.7s)
Built catalog:screenshots.
  ════════════════════════════════════════════
     📘 Catalog (v 1.0.0)                
  ════════════════════════════════════════════
  
Waiting for screenshots..
📁 Creating output folder: ./ios/fastlane/screenshots/en-US/
🖼️ Writing file: ./ios/fastlane/screenshots/en-US/1_APP_IPHONE_55_1.png
📁 Creating output folder: ./ios/fastlane/screenshots/es-ES/
🖼️ Writing file: ./ios/fastlane/screenshots/es-ES/1_APP_IPHONE_55_1.png
🖼️ Writing file: ./ios/fastlane/screenshots/en-US/1_APP_IPHONE_65_1.png
🖼️ Writing file: ./ios/fastlane/screenshots/es-ES/1_APP_IPHONE_65_1.png
🖼️ Writing file: ./ios/fastlane/screenshots/en-US/1_APP_IPAD_PRO_129_1.png
🖼️ Writing file: ./ios/fastlane/screenshots/en-US/1_APP_IPAD_PRO_3GEN_129_1.png
🖼️ Writing file: ./ios/fastlane/screenshots/es-ES/1_APP_IPAD_PRO_129_1.png
🖼️ Writing file: ./ios/fastlane/screenshots/es-ES/1_APP_IPAD_PRO_3GEN_129_1.png
📁 Creating output folder: ./macos/fastlane/screenshots/en-US/
🖼️ Writing file: ./macos/fastlane/screenshots/en-US/1_APP_DESKTOP_1.png
📁 Creating output folder: ./macos/fastlane/screenshots/es-ES/
🖼️ Writing file: ./macos/fastlane/screenshots/es-ES/1_APP_DESKTOP_1.png
📁 Creating output folder: ./android/fastlane/metadata/android/en-US/images/phoneScreenshots/
🖼️ Writing file: ./android/fastlane/metadata/android/en-US/images/phoneScreenshots/1_en-US.png
📁 Creating output folder: ./android/fastlane/metadata/android/es-ES/images/phoneScreenshots/
🖼️ Writing file: ./android/fastlane/metadata/android/es-ES/images/phoneScreenshots/1_es-ES.png
```

## Samples

![1_en-US](https://github.com/landamessenger/catalog/assets/1783618/9f54eac2-b08c-42cb-983e-cc48951b252e)
![1_es-ES](https://github.com/landamessenger/catalog/assets/1783618/a1e04c53-fdde-431f-b62f-2f4f6c286909)

![1_APP_IPAD_PRO_3GEN_129_1](https://github.com/landamessenger/catalog/assets/1783618/e6659662-3557-4c9b-b57f-f5f701b7ca5d)
![1_APP_IPAD_PRO_3GEN_129_1](https://github.com/landamessenger/catalog/assets/1783618/3e8e10de-ab35-4d22-915a-7c439d783693)

![1_APP_IPAD_PRO_129_1](https://github.com/landamessenger/catalog/assets/1783618/b7ce304d-5448-4121-80d9-602a2eaf1066)
![1_APP_IPAD_PRO_129_1](https://github.com/landamessenger/catalog/assets/1783618/24e03aa0-cf93-4f56-a7c1-f2e9a2aff589)

![1_APP_IPHONE_55_1](https://github.com/landamessenger/catalog/assets/1783618/1d0e0d07-1762-41f4-84cd-c3a65db04761)
![1_APP_IPHONE_55_1](https://github.com/landamessenger/catalog/assets/1783618/cf853a5e-f873-4354-8bfd-14cd8b46c985)

![1_APP_IPHONE_65_1](https://github.com/landamessenger/catalog/assets/1783618/04fd0805-b73c-4e84-ae62-a691c7f06b3d)
![1_APP_IPHONE_65_1](https://github.com/landamessenger/catalog/assets/1783618/abbbdff1-667c-4da5-a7d0-9b1dd05144a8)

![1_APP_DESKTOP_1](https://github.com/landamessenger/catalog/assets/1783618/7e9e6bcd-2668-49a8-b780-5643f4da88f9)
![1_APP_DESKTOP_1](https://github.com/landamessenger/catalog/assets/1783618/56131dda-b318-44e2-ba00-d47110707081)

