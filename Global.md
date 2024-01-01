Methods that contains platform-decomposed functions to invoke the required interface behaviors.
# Bottom sheet
Global methods for opening bottom sheets:
```dart
showFPCExpandedBottomSheet<T>(
  context,
  child: const Child(),
);
```
```dart
showFPCSmallBottomSheet<T>(
  context,
  child: const Child(),
);
```
# Dialog
Global method for opening dialogs:
```dart
showFPCDialog<T>(
  context,
  child: const Child(),
);
```
# Picker
Global methods for opening pickers:
```dart
showFPCDatePicker(
  context,
  cupertinoBottomSheetBuilder: (
    BuildContext context,
  ) => const CupertinoBottomSheetBuilder(),
);
```
```dart
showFPCTimePicker(
  context,
  cupertinoBottomSheetBuilder: (
    BuildContext context,
  ) => const CupertinoBottomSheetBuilder(),
);
```
# SnackBar
Global method for showing snackbar:
```dart
showFPCSnackBar(
  context,
  child: const Child(),
);
```
And hide current snackbar:
```dart
hideFPCSnackBar(
  context,
);
```