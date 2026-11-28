# ONNX Runtime 1.20.0 pod archives (unofficial mirror)

The CocoaPods specs `onnxruntime-c` and `onnxruntime-objc` 1.20.0 download their archives from
`download.onnxruntime.ai`. Since November 2026 that host answers with a certificate issued for
another name:

```text
curl: (60) SSL: no alternative certificate subject name matches target host name 'download.onnxruntime.ai'
```

So `pod install` fails on every machine that does not already have these pods in its CocoaPods
cache. This repository keeps a copy of the two archives in its
[v1.20.0 release](https://github.com/nuunoo1977/onnxruntime-pods-mirror/releases/tag/v1.20.0),
so that projects can keep building until the official host works again. Anyone may use it.

This is not an official distribution, and it is not affiliated with Microsoft or the ONNX Runtime
project.

## Files

| Release asset | Size (bytes) | SHA-256 |
| --- | --- | --- |
| `pod-archive-onnxruntime-c-1.20.0.zip` | 43 985 835 | `3f76380d0462570c01cc1bc6dba1472d9e080230e23ae6f8d9c10a89240e5de3` |
| `pod-archive-onnxruntime-objc-1.20.0.zip` | 30 428 | `07c9eb07554de15a98aa9d91e209016c1204507984fa5dc694f93aec11d22231` |

The release also has `SHA256SUMS`, to check a download with `shasum -a 256 -c SHA256SUMS`.

## How the files were checked

The official archives cannot be downloaded from their host, so they could not be compared byte for
byte. Instead, every file inside these archives was compared by SHA-256 with the files that a
CocoaPods cache had extracted from the official archives before the outage:

- `onnxruntime-c`: all 48 files and symbolic links are identical. The archive also has
  `ThirdPartyNotices.txt`, which CocoaPods removes on install because the podspec does not use it.
- `onnxruntime-objc`: all 34 files are identical, and nothing is added.

The archives come from two earlier public mirrors:
[madewith-bestpractice/onnxruntime-pods](https://github.com/madewith-bestpractice/onnxruntime-pods/releases/tag/v1.20.0)
for `onnxruntime-c` and
[Swepilot/atcpro-voice-assets](https://github.com/Swepilot/atcpro-voice-assets/releases/tag/onnxruntime-1.20.0)
for `onnxruntime-objc`. From each mirror, the archive that matched the cache exactly was taken.

## How to use it

Copy the two podspecs of this repository, `onnxruntime-c.podspec.json` and
`onnxruntime-objc.podspec.json`, into your project, for example into `ios/podspecs/`. They are the
official 1.20.0 specs with only `source` changed: it points to this release and pins the SHA-256,
so CocoaPods rejects any other file. Then add them to your `Podfile`:

```ruby
target 'YourApp' do
  pod 'onnxruntime-c', :podspec => 'podspecs/onnxruntime-c.podspec.json'
  pod 'onnxruntime-objc', :podspec => 'podspecs/onnxruntime-objc.podspec.json'
  # ...
end
```

Run `pod install`. `Podfile.lock` then lists both pods under `EXTERNAL SOURCES`, with new
checksums.

When `download.onnxruntime.ai` works again, remove the two lines and the podspecs, and run
`pod install` again.

## Licence

ONNX Runtime is released under the MIT License, Copyright (c) Microsoft Corporation. `LICENSE` and
`ThirdPartyNotices.txt` are copied unchanged from the archive.

## Status

This mirror is kept while the official host is broken. After that, the repository will be
archived, not deleted, so builds that still point here keep working.
