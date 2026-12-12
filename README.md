# Flutter — Proxy voting check

Verifies a proxy before they cast a vote on someone's behalf. This repo is the Flutter version (Dart).

The proxy records a short selfie that is matched to their registered photo before the vote opens.

All the heavy lifting is the FaceOnLive engine. This code just feeds it images and reads the score.

## Running it

1. Run `flutter pub get`.
2. Check the path to the plugin in `pubspec.yaml`.
3. Run `flutter run` on a phone. The camera doesn't work in the simulator.

## Files

- `lib/main.dart`
- `pubspec.yaml`

## Gotchas

The gallery lives on the device, so enrolled faces are gone after an uninstall.

## Going further

I trimmed this down from the FaceOnLive [idv-agent](https://github.com/faceonlive/idv-agent); grab that if you want the complete version.

Happy to take fixes — open an issue if something looks off.
