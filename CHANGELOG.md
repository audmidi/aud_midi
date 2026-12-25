# Changelog

## Unreleased

### Changed

- Upgrade the SDK, the dependencies and the DNA
- Raise Android Gradle plugin to 9.1.1, Kotlin 2.4.20

Flutter 3.50 refuses to build with an Android Gradle plugin below 9.1.1
Flutter warns about Kotlin below 2.4.20

## 1.0.0 - 2026-11-14

### Changed

- Upgrade the dependencies
- Require Flutter 3.50 and Dart 3.14, build the DNA

## 0.2.0 - 2026-10-28

### Changed

- Require Dart 3.13 and upgrade the dependencies

- Require Dart 3.13

- Upgrade dna_audanika to ^0.1.0

- Upgrade helix to ^1.14.0

- Set the identity the DNA layers ask for in dna/_vars.json

- Reformat 9 files with the Dart 3.13 formatter

- Add the blog post of this change, in English and German

- Bring the README to the README template, in English and German

- Replace organisation identifiers in examples by placeholders

- Upgrade aud_midi_standard to 0.2.0

- Lift the lock file to the newest resolvable versions

- Let the examples resolve the sibling packages by path

- Resolve the example together with the package

- Add the example to a pub workspace, resolution: workspace in the example

- Drop the lock file of the example, the package lock covers it

- Move the dependency overrides of the example to the workspace root

- Keep test within the test_api that flutter_test pins


## 0.1.4 - 2026-10-24

### Changed

- Make all repos run on Windows

## 0.1.3 - 2026-10-14

## 0.1.2 - 2026-10-13

### Added

- Add examples that resolve outside a full ticket
- The Flutter and the command line example override no siblings; the family comes from pub.dev

## 0.1.1 - 2026-10-12

### Added

- Add native taps to MidiInput

- MidiInput.supportsNativeTap and attachNativeTap through the MIDI isolate; MidiNativeTapHandle.detach

- The constraints on core, apple and android at ^0.1.1

- Add MidiBluetooth.showSystemDevicePicker

- The system device picker of the backend, through the MIDI isolate

- Add aud_midi_standard from pub.dev to the example

- The example resolves aud_midi_standard from pub.dev instead of a sibling checkout

- Add review fixes of ticket 26

- Add a goodbye that answers when a tap fails to detach

- Add independent constraints on the aud_midi packages

- Add review fixes of ticket 26

- A failed detach of a native tap other than MidiPortGone leaves the tap attached, so that detach can be called again

- A tap whose proxy left during the attach is detached at once

- aud_midi_core, aud_midi_android and aud_midi_apple ^0.2.0

- README: native taps in German, the Bluetooth system picker in both languages


## 0.1.0 - 2026-10-07

### Changed

- Turn aud_midi into the app-facing MIDI umbrella
- Reference the aud_midi packages on pub.dev and the audmidi organization
- Bound loopback arrival times by the block, not by 20 ms

## 0.0.1 - 2026-10-06

### Added

- Add dna_audanika

### Changed

- Replace DNA
- Prepare publishing

## 0.0.0 - 2026-10-06

- Initial Boilerplate
