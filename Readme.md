# FileIndexer-Windows

A Windows file indexing and search utility designed to make file discovery faster and more convenient from the command line.

## Overview

FileIndexer-Windows is a Windows-focused project for indexing files and searching for them without repeatedly browsing directories manually.

The project is intended to provide a convenient CLI workflow. The exact search options and capabilities depend on the version of the application you build and distribute.

## Features

- File indexing and search from a Windows environment
- Command-line launch support
- Windows installation script
- Portable distribution layout for the executable and required runtime libraries

Update this list to reflect the features currently implemented in the source code. Avoid advertising options that the application does not yet support.

## Requirements

### For developers building from source

- Windows 10 or later (confirm the minimum version supported by your application)
- MSYS2 with the MinGW-w64 UCRT64 toolchain
- G++ (GCC C++ compiler)
- Visual Studio Code (optional editor)
- Git (for cloning and updating the source)

Visual Studio Code is an editor, not a runtime requirement. End users should not need VS Code or G++ when using a packaged release that includes the executable and all required runtime dependencies.

### For end users

For a prebuilt release, users should need only a supported Windows version. The release package must include the compiled executable and any required non-system runtime DLLs.

## Install the development toolchain

1. Install MSYS2 from <https://www.msys2.org/>.
2. Open the MSYS2 UCRT64 terminal.
3. Install the compiler toolchain:

   ```bash
   pacman -S --needed base-devel mingw-w64-ucrt-x86_64-toolchain
   ```

4. Add the following directory to your Windows PATH if it is not already present:

   ```text
   C:\msys64\ucrt64\bin
   ```

5. Open a new PowerShell terminal and check that the compiler is available:

   ```powershell
   g++ --version
   gcc --version
   gdb --version
   ```

6. Install Visual Studio Code from <https://code.visualstudio.com/> if you want to edit or debug the source code. The Microsoft C/C++ extension is recommended.

## Build from source

Clone the repository:

```powershell
git clone https://github.com/chakayantika-cmyk/FileIndexer-Windows.git
cd FileIndexer-Windows
```

Open the project in Visual Studio Code or your preferred editor.

Build the application using the project's actual build script or documented compiler command. For example, a simple single-source C++ program might be compiled with:

```bash
g++ src/main.cpp -O2 -std=c++17 -o FileIndexer.exe
```

This is an example only. Replace the source path and build flags to match the repository. Projects with multiple source files or external libraries need their complete build command.

Run the generated executable from PowerShell:

```powershell
.\FileIndexer.exe --help
```

If the program does not implement a `--help` option, use its documented commands instead.

## Install a prebuilt release

A prebuilt release should be distributed as a ZIP package containing the executable, launcher, and required runtime files.

Recommended package layout:

```text
FileIndexer-Windows/
├── bin/
│   └── FileIndexer.exe
├── dependencies/
│   └── required-runtime-dlls
├── fileindexer.cmd
├── install-to-path.ps1
├── uninstall-from-path.ps1
└── README.md
```

Extract the release ZIP to a local folder.

Open PowerShell in that folder and run:

```powershell
.\install-to-path.ps1
```

The installation script should copy the application to a location under the user's Local AppData directory and add that location to the user's PATH.

Open a new terminal after installation and run:

```powershell
fileindexer --help
```

Use the actual commands supported by the installed version of FileIndexer.

## Runtime dependencies

A program compiled with MinGW may depend on GCC runtime DLLs or additional third-party libraries.

To make a release usable on systems without the development toolchain:

1. Build the application using the intended release toolchain.
2. Inspect the executable's imported DLLs.
3. Include the required redistributable runtime DLLs in the `dependencies` folder, or link suitable runtime components statically.
4. Do not bundle Windows system DLLs.
5. Test the release on a clean Windows machine that does not have MSYS2, MinGW, or the compiler installed.
6. Check third-party licenses and redistribution requirements.

Do not copy the entire MSYS2 installation into the release package. Include only the files the application needs.

## Uninstall

If the release includes an uninstall script, run it from PowerShell:

```powershell
.\uninstall-from-path.ps1
```

The uninstaller should remove the application directory and its PATH entry. Confirm whether user-created index data or configuration files are preserved before deleting them.

## Security note

Review PowerShell installation scripts before executing them. Avoid piping a remote script directly into `iex` unless you have inspected and trust its contents.

## Development and contributions

Issues, bug reports, and improvement suggestions are welcome through the repository's GitHub Issues page.

Before submitting a change:

- Build the project using the documented toolchain.
- Test the relevant CLI commands.
- Update the README if behavior, options, or installation steps change.
- Do not commit build outputs, local configuration, or machine-specific dependency paths unless they are intentionally part of the release.

## License

Add the project's actual license here. If the repository does not yet contain a license file, specify and add a license before inviting redistribution or contributions.
