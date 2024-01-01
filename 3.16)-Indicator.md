# CircularIndicator
Circular indicator component with solid color, decomposed by platform.\
There is no basic componen, the circular indicators are divided into separate widgets based on color and size.\
Example of using a ready-made component:
```dart
const FPCPrimarySmallCircularIndicator(),
const FPCPrimaryCircularIndicator(),
const FPCPrimaryLargeCircularIndicator(),
```
| iOS (Cupertino) | Android (Material) |
| --------------- | ------------------ |
| ![](https://github.com/ivangalkindeveloper/flutter_platform_component/blob/master/asset/indicator/circular_indicator/circular_indicator_cupertino.gif) | ![](https://github.com/ivangalkindeveloper/flutter_platform_component/blob/master/asset/indicator/circular_indicator/circular_indicator_material.gif) |
# GradientCircularIndicator
Circular indicator component with gradient color, decomposed by platform.\
Example of using a ready-made component:
```dart
const FPCPrimaryGradientSmallCircularIndicator(),
const FPCPrimaryGradientCircularIndicator(),
const FPCPrimaryGradientLargeCircularIndicator(),
```
| iOS (Cupertino) | Android (Material) |
| --------------- | ------------------ |
| ![](https://github.com/ivangalkindeveloper/flutter_platform_component/blob/master/asset/indicator/circular_indicator/gradient_circular_indicator_cupertino.gif) | ![](https://github.com/ivangalkindeveloper/flutter_platform_component/blob/master/asset/indicator/circular_indicator/gradient_circular_indicator_material.gif) |
# FPCPageIndicator
Page indicator component with solid color, ideal for displaying the current page index of the carousel.\
Example of using a ready-made component:
```dart
FPCPrimaryPageIndicator(
  length: 4,
  index: index,
),
```
![](https://github.com/ivangalkindeveloper/flutter_platform_component/blob/master/asset/indicator/page_indicator/page_indicator.gif)
# FPCGradientPageIndicator
Page indicator component with gradient color, ideal for displaying the current page index of the carousel.\
Example of using a ready-made component:
```dart
FPCPrimaryGradientPageIndicator(
  length: 4,
  index: index,
),
```
![](https://github.com/ivangalkindeveloper/flutter_platform_component/blob/master/asset/indicator/page_indicator/gradient_page_indicator.gif)
# FPCProgressIndicator
Progress indicator component with solid color, needed to display the progress level.\
Example of using a ready-made component:
```dart
FPCPrimaryProgressIndicator(
  value: value,
),
```
![](https://github.com/ivangalkindeveloper/flutter_platform_component/blob/master/asset/indicator/progress_indicator/progress_indicator.gif)
# FPCStoryIndicator
Story indicator component with solid color, needed to display the steps and the progress level.\
Example of using a ready-made component:
```dart
FPCPrimaryStoryIndicator(
  length: 4,
  index: index,
  value: value,
),
```
![](https://github.com/ivangalkindeveloper/flutter_platform_component/blob/master/asset/indicator/story_indicator/story_indicator.gif)