Sliding segment control compoennt does not have a direct analogue on android, therefore it does not have a decomposition for this platform.
# FPCSlidingSegmentControl
Sliding Segment control component with solid colors.\
Example of using a ready-made component:
```dart
FPCSlidingSegmentControl<String>(
  value: value,
  onChanged: (String value) {},
  items: const [
    FPCSlidingSegmentControlItem<String>(
      value: "first_item",
      title: "First Item",
    ),
    FPCSlidingSegmentControlItem<String>(
      value: "second_item",
      title: "Second Item",
    ),
  ],
),
```
![](https://github.com/ivangalkindeveloper/flutter_platform_component/blob/master/asset/sliding_segment_control/sliding_segment_control.gif)
