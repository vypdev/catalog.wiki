The device frame support is backed by [device_frame](https://pub.dev/packages/device_frame).

If your catalog page is using dummies, you can configure it to display the samples of your widget with a device frame. 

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
          description: 'iPhone 13 Max sample screen',
          device: Device(
            deviceInfo: Devices.ios.iPhone13ProMax, // <-- add this
          ),
        ),
      ];
}

```

<p align="center"><img width="70%" vspace="10" src="https://github.com/landamessenger/catalog/assets/1783618/406f6689-a388-46d3-9010-01edd18dfedf"></p>

