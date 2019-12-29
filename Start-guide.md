# Installation

1. Install Dart (https://dart.dev/get-dart) (might not be required, but some external tools may use it)
1. Install Flutter (https://flutter.dev/docs/get-started/install)
1. Install Dart & Flutter packages to IDE
1. Install Android Studio (https://developer.android.com/studio)
1. // If required, install an emulator.

# Running

1. Fix all issues in `flutter doctor`
1. Connect a mobile device to computer (in USB debugging mode; you can see your devices in `flutter devices`) and run `flutter run`

# Cool tools

- Screen sharing https://github.com/Genymobile/scrcpy

Run 

```
scrcpy --window-title 'Totally Not Chernobyl' --always-on-top
``` 

or for wireless run 

```
scrcpy --window-title 'Totally Not Chernobyl' --always-on-top --bit-rate 2M --max-size 800
```

In WSL2 run with `cmd.exe /c [command]`.