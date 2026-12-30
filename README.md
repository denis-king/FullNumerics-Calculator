# FullNumerics Calculator

A free calculator for big integers, with exact results. It works offline and sends nothing anywhere.

It is a demo of [FullInt](https://github.com/denis-king/FullNumerics), an open-source big integer library for .NET and C++.
This repository holds the downloads only.

## Download

The files are on the [Releases](https://github.com/denis-king/FullNumerics-Calculator/releases) page. This is a preview.

**Windows 10 or 11, 64-bit.** Download the `setup.exe` and start it. It installs for the current user, without administrator rights.
To do without an installation, unpack the zip into any folder and start `FullNumerics.Calculator.exe`.
The app is not signed yet, so Windows may warn about an unknown publisher: *More info*, then *Run anyway*.

**Android 7 or later, 64-bit ARM.** Download the APK on the phone and open it. Android asks to allow installs from your browser, as the app is not from a store.

## What it does

- Expressions such as `(2^521 - 1) mod 1000007`, `1000!`, `gcd(A, B)`, `isprime(2^521 - 1)`
- Results of up to 20 million digits on Windows and a million on Android, in decimal, hexadecimal and binary, with a search in the digits
- Numbers from the clipboard and from files, results to a file
- FullInt against `BigInteger`, measured on your own device
- The C# code of any calculation, for your own program

Found a problem? [Open an issue](https://github.com/denis-king/FullNumerics-Calculator/issues).
