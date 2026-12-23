# Flutter To-Do List

A small task list built with Flutter’s Material widgets. Add items with the plus button and remove them individually with the trash icon.

## Try it

Add **Review SQL joins** and **Practise Python**. Delete the first task and check that the second stays on the list. Tasks are held in memory and reset when the app restarts.

## Run locally

Install Flutter and start an emulator or connect a device. Check the setup with `flutter doctor`, then run the following commands.

```sh
git clone https://github.com/SantheeshCS/Todo-App.git
cd Todo-App
flutter pub get
flutter run
```

The interface and state logic are in [lib/main.dart](lib/main.dart). See [pubspec.yaml](pubspec.yaml) for dependencies and SDK requirements.
