# MAO Kit — by Miraç Alp Oyunda

**MAO Kit** is an open-source Python license-verification SDK for games and desktop applications. The first release focuses on a small integration API, password-protected 7z archives, a blocking Tkinter verification window, and fail-closed behavior.

> **Version:** 0.1.0 · **Python:** 3.10+ · **Initial target:** Windows 10/11

## Install

```powershell
py -m pip install maokit
```

To install this source checkout locally:

```powershell
py -m pip install .
```

## Use it in a game

```python
import maokit

maokit.license("is")
maokit.keys.maokit("12345")
maokit.set.mao_kit()

# This line is reached only when the license is valid.
print("Oyun başlatılıyor!")
```

`maokit.set.mao_kit()` blocks until the user verifies a license. A successful check returns normally. A wrong/missing license, wrong password, invalid archive, canceled file picker, or closed verification window raises `maokit.LicenseVerificationError` (or a more specific subclass). Do not catch that exception and continue launching the game.

For custom interfaces and automated tests, pass a path directly:

```python
maokit.set.mao_kit(r"C:\Licenses\MAO_Test.maokit")
```

## Create a `.maokit` license archive

1. Create a UTF-8 text file named `lisans.txt`.
2. Put the license code on a single line, for example `is`. The labeled form `Lisans Kodu: is` is also accepted.
3. In 7-Zip, add `lisans.txt` to a **7z** archive.
4. Set the password to the same value passed to `maokit.keys.maokit(...)`.
5. Choose AES-256 encryption and enable **Encrypt file names** / header encryption.
6. Rename the resulting `.7z` file to `.maokit` (the archive contents are not modified).

Test values for this project: license code `is`, password `12345`, filename `MAO_Test.maokit`.

The `.maokit` suffix is not treated as proof of validity. MAO Kit checks the 7z file signature, rejects unencrypted archives, and attempts to open the archive with the configured password. The package uses `py7zr`, so a separate `7z.exe` installation is not needed at runtime.

## What v0.1.0 checks

- `.maokit` extension and real 7z signature
- archive password / decryption errors
- exactly one `lisans.txt` member
- UTF-8 and UTF-8-BOM text
- raw and `Lisans Kodu:` license-code formats
- file/member count and size limits
- extraction into a private temporary folder, with cleanup
- path traversal protections and constant-time license-code comparison
- verification window cancellation and close actions

## Requirements and limitations

- Python 3.10 or later
- Windows desktop session with Tkinter for the built-in GUI
- `py7zr` is installed automatically as a package dependency
- the application needs access to the selected `.maokit` file

The GUI is intentionally synchronous: your startup code does not continue until verification succeeds. `maokit.set.mao_kit(path)` is available when an application has its own UI.

## Tests

```powershell
py -m pip install -e ".[test]"
py -m pytest
```

## Security note

This release provides **archive encryption and local code matching**, not strong commercial anti-piracy protection. A password or expected code embedded in a distributed Python application can be extracted by a determined user, and client-side checks can be patched. v0.1.0 does not claim to provide a cryptographically strong license identity system. See [docs/SECURITY.md](docs/SECURITY.md).

## Project layout

```text
MAO-KIT/
├── maokit/             # Runtime SDK
├── tests/              # Automated tests
├── examples/           # Minimal integration example
├── docs/               # Installation, usage and security notes
├── pyproject.toml
├── requirements.txt
├── README.md
├── LICENSE
└── CHANGELOG.md
```

## License

MAO Kit is distributed under the MIT License. See [LICENSE](LICENSE).
