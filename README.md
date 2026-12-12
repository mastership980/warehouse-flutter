# Warehouse shift login (Flutter, Dart)

Signs a picker into a shared terminal with their face. This repo is the Flutter version (Dart).

The worker captures at the station, the match runs against the roster, and the shift starts.

All the heavy lifting is the FaceOnLive engine. This code just feeds it images and reads the score.

## Getting started

1. Run `flutter pub get`.
2. Check the path to the plugin in `pubspec.yaml`.
3. Run `flutter run` on a phone. The camera doesn't work in the simulator.

## Files

- `lib/main.dart`
- `pubspec.yaml`

## Worth knowing

The gallery lives on the device, so enrolled faces are gone after an uninstall.

## Related

The end-to-end flow this is carved out of lives at [idv-agent](https://github.com/faceonlive/idv-agent).

Happy to take fixes — open an issue if something looks off.
