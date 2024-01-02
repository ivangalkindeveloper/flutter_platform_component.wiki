# FPCPopUpMenu
Pop up menu, decomposed by platform.\
Example of using a ready-made component:
```dart
FPCPopUpMenu(
  items: [
    FPCPopUpMenuHeader(
      prefix: const ColoredBox(
        color: Colors.amber,
      ),
      title: "Title",
      subtitle: "Tap to open",
      onPressed: () {},
      icon: CupertinoIcons.profile_circled,
    ),
    const FPCPopUpMenuDivider(),
    const FPCPopUpMenuTitle(
      title: "Title",
      alignment: FPCPopUpMenuAlignment.center,
    ),
    const FPCPopUpMenuDivider(),
    FPCPopUpMenuMediumRow(
      items: [
        FPCPopUpMenuMediumRowItem(
          title: "Share",
          icon: CupertinoIcons.arrowshape_turn_up_left,
          onPressed: () {},
        ),
        FPCPopUpMenuMediumRowItem(
          title: "Copy",
          icon: CupertinoIcons.doc_on_doc,
          onPressed: () {},
        ),
        FPCPopUpMenuMediumRowItem(
          title: "Edit",
          icon: CupertinoIcons.pencil,
          onPressed: () {},
        ),
      ],
    ),
    const FPCPopUpMenuDivider(),
    FPCPopUpMenuSmallRow(
      items: [
        FPCPopUpMenuSmallRowItem(
          icon: CupertinoIcons.arrowshape_turn_up_left,
          onPressed: () {},
        ),
        FPCPopUpMenuSmallRowItem(
          icon: CupertinoIcons.doc_on_doc,
          onPressed: () {},
        ),
        FPCPopUpMenuSmallRowItem(
          icon: CupertinoIcons.pencil,
          onPressed: () {},
        ),
      ],
    ),
    const FPCPopUpMenuDivider(),
    FPCPopUpMenuItem(
      title: "Pin",
      subtitle: "Pin subtitle",
      onPressed: () {},
      icon: CupertinoIcons.pin,
    ),
    FPCPopUpMenuItem(
      title: "Delete",
      subtitle: "Delete subtitle",
      onPressed: () {},
      icon: CupertinoIcons.delete,
      isDestructive: true,
    ),
  ],
  child: const Icon(
    Icons.more_horiz,
  ),
),
```
| iOS (Cupertino) | Android (Material) |
| --------------- | ------------------ |
| ![](https://github.com/ivangalkindeveloper/flutter_platform_component/blob/master/asset/pop_up/pop_up_menu_cupertino.dart.gif) | ![](https://github.com/ivangalkindeveloper/flutter_platform_component/blob/master/asset/pop_up/pop_up_menu_material.dart.gif) |