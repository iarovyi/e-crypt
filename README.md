eCrypt
=============
[![NuGet](https://img.shields.io/nuget/v/eVision.eCrypt.svg)](https://www.nuget.org/packages/eVision.eCrypt/)
[![Appveyor](https://ci.appveyor.com/api/projects/status/oatxw7wggrf44jon/branch/master?svg=true)](https://ci.appveyor.com/project/eVision-OSS/e-crypt/build/)

eCrypt is command line tool for creation of self-extractable encrypted package as executable file.
Also it contains application with user interface that allows to generate public and private keys.

Artifacts contains few files:

1. `eVision.eCrypt.exe` - command line tool
2. `eVision.KeyGenerator.exe` - public/private key generation tool
3. `eVision.eCrypt.<some version>.nupkg` - nuget package

Usage
-------

1. Compile the solution using build.ps1 (folder "build_output\artifacts") or download "eVision.eCrypt" nuget package from nuget.org
2. Run console app `eVision.eCrypt.exe` with parameters or use user interface to generate public and private keys `eVision.KeyGenerator.exe`


Documentation
-------

Documentation is available within tool

`eVision.eCrypt.exe --help`

### CLI reference

| Flag | Short | Required | Behavior |
|---|---|---|---|
| `--output-path` | `-o` | No (default `./eVision.exe`) | Full path of the generated executable; must end with `.exe`; output directory must already exist |
| `--key-path` | `-k` | One of `--key-path` / `--key` | Path to a file containing the public PGP key; file must exist |
| `--key` | – | One of `--key-path` / `--key` | Public key text passed inline; cannot be combined with `--key-path` |
| `--target` | `-t` | **Yes** | File or folder to encrypt and embed; must exist; a folder is zipped first |
| `--content-version` | `-v` | No | Sets the "file version" of the generated exe; format `N.N.N.N` with single digits (regex `^(\d\.){3}\d$`) |
| `--help` | – | No | Prints usage and examples |

Exit codes: `0` success, `2` failure (exception), `3` invalid arguments (`src/eCrypt/ProcessCode.cs`). Messages are written to stdout.

### Troubleshooting

| Message | Cause | Fix |
|---|---|---|
| `Public key file '<path>' doesn't exists` | `--key-path` points to a missing file | Check the path (quote it if it contains spaces) |
| `Public key should be specified in key or key-path parameter` / `Source of the public key should be specified in key or key-path parameter` | Neither `--key` nor `--key-path` was given, or both were | Pass exactly one of them |
| `Target '<path>' doesn't exists` | `--target` points to a missing file or folder (omitting `--target` entirely is reported by the parser, exit code 3) | Fix the `--target` path |
| `Output directory '<path>' doesn't exist` / `Output assembly path ... should point to executable with extension 'exe'` | `--output-path` directory is missing or the name does not end with `.exe` | Create the folder / use a `.exe` file name |
| `Content version parameter should be in '1.1.1.1' format` | `--content-version` is not four single-digit segments (e.g. `1.10.0.0` is rejected) | Use a value like `7.7.7.7` |

Public and private key can be generated using UI tool. Public key is used for encryption and private key is used for decryption.

Example:
You can create self-extractable encrypted package ("MySelfExtractablePackage.exe") using public key ("public-key.asc") and package ("package-1.0.0.zip").

```bat
...eCrypt.exe --output-path=C:\Destination\MySelfExtractablePackage.exe --key-path=C:\Keys\public-key.asc --target=C:\SomePackage\package-1.0.0.zip --content-version="7.7.7.7"
```


Self extractor has following interface:

![alt text](https://raw.githubusercontent.com/eVision-oss/e-crypt/master/docs/img/self_extracted_package.png "Self extracted package")

Key generator user interface:

![alt text](https://raw.githubusercontent.com/eVision-oss/e-crypt/master/docs/img/key_generator.png "Key generator")

Maintainers
-------

(@StefanWink, @antondimitrov, @WingTai, @Eugene1982, @iarovyi, @alex-shmyga).