# FPCText
Class that combines static methods with all text widgets for quick display.\
Example of using a class:
```dart
FPCText.regular16Black(
  context: context,
  text: "Text",
),
```
![](https://github.com/ivangalkindeveloper/flutter_platform_component/blob/master/asset/text/text.png)
# FPCTextSpan
Ready-made shell widget for receiving text span items.\
Example of using a class:
```dart
FPCTextSpan(
  children: [
    FPCTextSpanItem.regular16Black(
      context,
      text: "First Item",
    ),
    FPCTextSpanItem.regular16Black(
      context,
      text: "Second Item",
    ),
  ],
),
```
![](https://github.com/ivangalkindeveloper/flutter_platform_component/blob/master/asset/text/text_span.png)
# FPCTextStyle
Class that combines static methods with all text styles methods.\
Example of using a class:
```dart
FPCTextStyle.regular16Black(
  context,
),
```