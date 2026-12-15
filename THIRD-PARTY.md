# Source licensing and third-party credits

Zag Loader is part of the Zag Store source repository, which is licensed under the GNU General Public License version 3. Individual components carry their own terms. When you redistribute source or binaries, refer to the notices at the corresponding source revisions and the pinned dependency revisions below.

| Release | Corresponding source |
| --- | --- |
| 1.2.1 (6) for macOS, Intel and Apple Silicon | [d4e76a77](https://github.com/zagstore/ZagStore/tree/d4e76a77820c1398f5b5b8c0ee3383190f5848b6) · [License](https://github.com/zagstore/ZagStore/blob/d4e76a77820c1398f5b5b8c0ee3383190f5848b6/LICENSE) · [Acknowledgements](https://github.com/zagstore/ZagStore/blob/d4e76a77820c1398f5b5b8c0ee3383190f5848b6/ACKNOWLEDGEMENTS.md) |
| 1.2.1 (6) for Windows x64 | [ccff0391](https://github.com/zagstore/ZagStore/tree/ccff0391ccde611f2bda008e1ea004a713a5c49b) · [Release packaging](https://github.com/zagstore/ZagStore/tree/ccff0391ccde611f2bda008e1ea004a713a5c49b/tools/zag-loader/windows/release-1.2.1) |

## Both platforms

| Component | Terms and attribution |
| --- | --- |
| Zsign, with incorporated LiveContainer code | MIT and Apache-2.0 respectively. [Pinned source and notices (b0435b48)](https://github.com/zagorskey/Zsign-Zag/tree/b0435b486aa1be2b7cf4ab900541c1f1c2c1ab18) |
| IDeviceKit and idevice | MIT. [USB transport (47476ac2)](https://github.com/zagorskey/IDeviceKit-Zag/tree/47476ac2a220d30fe89c8b12992197d0aaf7d61d) · [tvOS transport (d2f04a81)](https://github.com/zagorskey/IDeviceKit-Zag/tree/d2f04a8165a66439e025835f913d359a63997941) |
| Rust crates in the native helpers | Permissive licences: MIT, Apache-2.0, BSD, ISC, Zlib, Unicode-3.0, CDLA-Permissive-2.0 and CC0. Every crate, version and declared licence is listed in [licenses/rust-crates-1.2.1.tsv](licenses/rust-crates-1.2.1.tsv). The full licence, copyright and notice texts of every crate are in `Rust-crates-NOTICES.txt` in each package (Mac: `Contents/Resources/ThirdPartyNotices`; Windows: `licenses`) and in `ZagLoader-1.2.1-build.6-rust-crate-notices.zip` on the release. `r-efi` is used under MIT or Apache-2.0, not LGPL. |
| OpenSSL 3.5.9 | Apache-2.0. [macOS build recipe](https://github.com/zagstore/ZagStore/blob/d4e76a77820c1398f5b5b8c0ee3383190f5848b6/tools/zag-loader/build-openssl-macos.sh) · [Windows build recipe](https://github.com/zagstore/ZagStore/blob/ccff0391ccde611f2bda008e1ea004a713a5c49b/tools/zag-loader/windows/build-openssl.ps1) |
| CPython 3.14 | Python Software Foundation License, with the notices of its bundled components (OpenSSL, libffi, SQLite, expat, bzip2, xz, zlib, zstd; Tcl/Tk on macOS). Each package includes the runtime's `LICENSE.txt`. |
| Simple Icons | CC0-1.0. Source of the GitHub, Discord and Reddit icons. |
| Language flags and Apple TV artwork | Original Zag Loader artwork, drawn as SwiftUI vectors and rasterised for Windows. It is licensed with the application under GPL-3.0. Apple TV is a trademark of Apple Inc. Zag Loader is not affiliated with or endorsed by Apple. |

## macOS

| Component | Terms and attribution |
| --- | --- |
| isideload-derived Apple authentication code | MIT and MPL-2.0. See the component's licence files and provenance. [Pinned source and notices](https://github.com/zagstore/ZagStore/tree/d4e76a77820c1398f5b5b8c0ee3383190f5848b6/AppleAuthCore/zag-isideload) |
| Sparkle 2.10.1 | MIT-style Sparkle licence, with bundled third-party notices (`ThirdPartyNotices/Sparkle-LICENSE.txt`). [Source and notices](https://github.com/sparkle-project/Sparkle/tree/2.10.1) |

## Windows

| Component | Terms and attribution |
| --- | --- |
| .NET 10.0.16 runtime and Windows Desktop (WPF) | MIT, with Microsoft's third-party notices. Self-contained in the package, with `licenses/dotnet-LICENSE.txt` and `licenses/dotnet-ThirdPartyNotices.txt`. |
| Microsoft Visual C++ runtime | The `vcruntime140`, `msvcp140`, `concrt140` and `vccorlib140` DLLs, redistributed under the Microsoft Visual C++ Redistributable licence terms. |
| apple-auth (native local Anisette and GrandSlam) | MIT, © yummy1gay. [Pinned source (98c862f7)](https://github.com/apple-auth/apple-auth/tree/98c862f7bebc8283a9b87f1578e703f0765dc81d). Includes SRP code adapted from blacktop/ipsw and ipatool (MIT). Built with vcpkg baseline [0c2a9ace](https://github.com/microsoft/vcpkg/tree/0c2a9ace1964b818b15f7ae50ba1c42404918a7b). |
| libplist 2.8.0 | LGPL-2.1-or-later. Statically linked into `apple_auth_client.dll`. [ZagLoader-1.2.1-build.6-windows-libplist-LGPL-2.1-source.zip](https://github.com/zagstore/ZagLoader/releases/download/v1.2.1/ZagLoader-1.2.1-build.6-windows-libplist-LGPL-2.1-source.zip) on this release, and the same file on the [Zag Loader website](https://zagloader.zagstore.app/downloads/ZagLoader-1.2.1-build.6-windows-libplist-LGPL-2.1-source.zip), contains the libplist 2.8.0 source, the vcpkg port and patch used (no other modifications), the apple-auth source, the LGPL text and a script to rebuild `apple_auth_client.dll` against a modified libplist. Zag Loader loads the DLL without checking its hash, so a rebuilt DLL can replace it in the portable package or installation folder. `licenses/libplist-LGPL-NOTICE.txt` in the Windows packages explains this. |
| Mbed TLS 3.6.5 · nlohmann/json 3.12.0 | Apache-2.0 · MIT. Built through the same vcpkg baseline. |
| Inno Setup 7.1.1 | Inno Setup licence (`licenses/InnoSetup-LICENSE.txt`). Provides the installer and uninstaller runtime. |
| Apple Root CA certificate | Apple's public root certificate, embedded as a trust anchor for Apple authentication. |

Both Windows packages include the licence texts above in their `licenses` folder.

Redistributors must keep the applicable copyright, licence and notice files, identify any modifications they make, and provide the corresponding source for any copyleft-covered code they distribute. The build instructions and lockfiles at the revisions above identify every remaining dependency.
