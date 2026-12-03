# fast_file_picker

[![pub package](https://img.shields.io/pub/v/fast_file_picker.svg)](https://pub.dev/packages/fast_file_picker)

`fast_file_picker` is a fast file picker for Flutter. To achieve the best performance, it returns OS file info directly and never performs any file copying or conversion. It supports picking files, folders, and save paths on all platforms. Based on [file_selector](https://pub.dev/packages/file_selector).

> [!NOTE]
> iOS: Starting from v2.0.0, [UIScene adoption](https://docs.flutter.dev/release/breaking-changes/uiscenedelegate) is required.

|                  | iOS                | Android       | macOS              | Windows / Linux |
| ---------------- | ------------------ | ------------- | ------------------ | --------------- |
| Pick files       | ✅ (Name/Path/URL) | ✅ (Name/Uri) | ✅ (Name/Path/URL) | ✅ (Name/Path)  |
| Pick a folder    | ✅ (Name/Path/URL) | ✅ (Name/Uri) | ✅ (Name/Path/URL) | ✅ (Name/Path)  |
| Pick a save path | ❓                 | ❓            | ✅ (Name/Path/URL) | ✅ (Name/Path)  |

- ⚠️: For each operation, please **follow the platform-specific notes below**.
- ❓: Supported. But it's recommended to use share menu on iOS and Android to share/save files.

## Usage

### Preqrequisites

On macOS, you need to add the following key to entitlements in order for macOS app to be able to access file system:

```xml
  <key>com.apple.security.files.user-selected.read-write</key>
  <true/>
```

### `FastFilePickerPath`

Since `fast_file_picker` can return path or URI or both, the result is wrapped in `FastFilePickerPath`:

```dart
class FastFilePickerPath {
  // The name of the file or directory.
  final String name;
  final String? path;
  final String? uri;

  // Releases access held by an iOS or macOS picker result.
  // no-op for other platforms or `file_selector` results.
  Future<void> release();
}
```

### Pick a file or multiple files

**Platform notes:**

- iOS / macOS / Windows / Linux: Use Dart IO to access the file path.
- Android: use [saf_stream](https://pub.dev/packages/saf_stream) for reading/writing or [saf_util](https://pub.dev/packages/saf_util) for other things.

> [!NOTE]
> iOS / macOS: To trigger iCloud download for a file, use `ns_file_coordinator_util` to access the file URL.

Example:

```dart
// Pick a file.
final file = await FastFilePicker.pickFile();
if (file == null) {
  print('Cancelled');
} else {
  await _readFiles([file]);
}

// Pick multiple files.
final files = await FastFilePicker.pickMultipleFiles();
if (files == null) {
  print('Cancelled');
} else {
  await _readFiles(files);
}

Future<void> _readFiles(List<FastFilePickerPath> files) async {
  try {
    for (final file in files) {
      try {
        // Include the selected item in the result shown by the example app.
        print('File: $file');

        // iOS / macOS / Windows / Linux: Read the file directly when the picker returns a local path.
        if (file.path != null) {
          final bytes = await File(file.path!).readAsBytes();
          print('Bytes: ${_formatBytes(bytes)}');
        }
        // Android documents are URIs, read them with saf_stream.
        else if (file.uri != null && Platform.isAndroid) {
          final bytes = await _safStream.readFileBytes(file.uri!);
          print('Bytes: ${_formatBytes(bytes)}');
        }
      } finally {
        // Releases security-scoped access on iOS/macOS; no-op elsewhere.
        await file.release();
      }
    }

  } catch (err) {
    print('Error: $err');
  }
}
```

### Pick a folder

**Platform notes:**

- iOS / macOS / Windows / Linux: Use Dart IO to access the folder.
- Android: use [saf_stream](https://pub.dev/packages/saf_stream) for reading/writing or [saf_util](https://pub.dev/packages/saf_util) for other things.

> [!NOTE]
> iOS / macOS: To trigger iCloud download for a file, use `ns_file_coordinator_util` to access the file URL.

Example:

```dart
try {
  final folder = await FastFilePicker.pickFolder(writePermission: false);
  if (folder == null) {
    print('Cancelled');
    return;
  }

  try {
    // iOS / macOS / Windows / Linux: Use Dart IO when the picker returns a local path.
    if (folder.path != null) {
      final subFileNames = (await Directory(folder.path!).list().toList())
          .map((entry) => entry.path);
        print('Folder: $folder\n\nSubfiles: $subFileNames');
    }
    // Android documents are URIs, list folder contents using saf_util.
    else if (Platform.isAndroid && folder.uri != null) {
      final subFileNames = (await _safUtil.list(folder.uri!))
          .map((entry) => entry.name);
        print('Folder: $folder\n\nSubfiles: $subFileNames');
    }
  } finally {
    // Release the security-scoped resource after the folder is accessed.
    await folder.release();
  }
} catch (err) {
  print(err);
}
```

#### Remembering the last visited folder on macOS and Windows

On macOS and Windows, pass an `identifier` to let the native dialog remember
its state separately for each identifier across app launches:

```dart
final folder = await FastFilePicker.pickFolder(
  writePermission: false,
  identifier: 'documents',
);
```

The identifier is ignored when `initialDirectory` is provided, when
`useFileSelector: true`, and on other platforms. Native dialog state can include
the last visited directory, which is not necessarily the last selected folder.

### Pick a save path

**Platform notes:**

- iOS / Android: Not supported. It's recommended to use mobile share menu to save files.
- Windows / macOS / Linux: Use Dart IO to handle the save path.

Example:

```dart
try {
  final savePath = await FastFilePicker.pickSaveFile();
  // A null path means the user canceled the save dialog.
  print(savePath ?? 'Cancelled');
} catch (err) {
  print(err);
}
```

### Switch to `file_selector` implementation

If you want to use `file_selector` implementation for a particular API, pass `useFileSelector: true`:

```dart
final files = await FastFilePicker.pickMultipleFiles(useFileSelector: true);
```
