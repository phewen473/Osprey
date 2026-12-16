# Osprey

A free, all-around lossless compressor and archiver for 64-bit Windows and Linux, with a classic late 90's style Windows program,
AES-256 passwords, an MD5 for every file, recovery records that can repair a damaged archive, and self-extracting
archives. It also opens .zip, .7z, .rar, .tar and .arj archives, .iso disc images and PC floppy images (read-only) and
converts them to its own `.osz` format.

**Download:** the newest `Osprey-vX.Y.Z-Setup.exe` is on the [Releases page](../../releases). It installs into
`C:\Program Files\Osprey` (or a folder you choose), so Windows asks for administrator rights. 64-bit Windows 10 or 11.
The setup program is not code-signed, so Windows SmartScreen may warn the first time you run it
("More info" > "Run anyway").

**Linux:** each release also has the `osprey` command for Linux, as `Osprey-vX.Y.Z-linux-x64.tar.gz`
(x86-64 PCs and servers) and `Osprey-vX.Y.Z-linux-arm64.tar.gz` (arm64, such as a Raspberry Pi 4 or 5 on a 64-bit
system). Each is one self-contained, statically linked program that needs no libraries: unpack it and copy `osprey`
somewhere on your PATH (its README.txt shows how). It has the same commands as on Windows and reads and writes the
same `.osz` archives; the windows and menus, automatic updates and self-extracting `.exe` files are Windows only.
Check a Linux download with `sha256sum -c Osprey-vX.Y.Z-linux-x64.tar.gz.sha256`.

This repository holds the releases only; the source code is not published.

## What it does

- **Osprey for Windows:** add, extract, view, test, rename and delete inside archives, find files, comments, a
  compression chart, an eleven-page Settings dialog, and F1 help on every menu, button and dialog.
- **The `osprey` command:** everything from a command prompt or a script (`osprey -h` lists the commands).
- **.osz archives:** LZ4 and Zstandard with automatic delta and x86 transforms, multi-threaded, AES-256-GCM
  passwords (Argon2id), an XXH3 checksum per block and an MD5 per file.
- **Damage handling:** salvage every intact file, spare copies of the file list, and an optional recovery record
  (1-50%) that repairs damage exactly.
- **Self-extracting archives:** a small .exe that needs nothing installed.
- **Other formats:** opens .zip, .7z, .rar, .tar and .arj, .iso disc images (ISO 9660 and UDF) and PC floppy images
  (read-only) and converts them to .osz.
- **Themes:** System (follows Windows' light or dark setting), 18 built-in themes and your own.
- **Explorer menu:** an Osprey submenu with the real names: Add to "Devel.osz", Extract to "photos\", and more.

The user manual is installed with Osprey (Start menu > Osprey > Osprey manual) and is also the program's help.

## Updates

Osprey can update itself: Options > Check for updates, and at most once a day when it starts
(Settings > General can switch that off). It offers the newest release here (Install now, Release page, Remind me
later, Skip this version).

Every release is signed with PEGP by Osprey's author. Each release carries the setup program, its
detached signature (`.sig`) and its SHA-256 (`.sha256`). Osprey checks the signature before anything is run, against
the author's public key built into it, fingerprint

    1A3989D9EE6A3ACD D71876A02AAC9316 010EBFB5B02C4B81 5321692C94678473

A download whose signature is missing, not good, or made by any other key is deleted and nothing is installed.
Install now asks Windows for administrator rights, closes Osprey, replaces only the program files (shortcuts, file
types, Explorer menus, PATH and settings stay as they are) and starts Osprey again.

To check a download yourself with an installed Osprey: `osprey vu Osprey-vX.Y.Z-Setup.exe Osprey-vX.Y.Z-Setup.exe.sig`
(exit code 0 and "good signature by the Osprey release key").

## License

Osprey is free to use and to pass on - see [LICENSE](LICENSE). It includes zstd, LZ4, xxHash, MD5, libsodium,
libarchive, zlib, bzip2, xz and PEGP's signature-checking code (with Monocypher, mlkem-native, mldsa-native,
slhdsa-c and OpenSSL's curve448 code); their licenses are installed with Osprey in its `licenses` folder (on Linux, in the archive's `licenses`
folder).
