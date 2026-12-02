# Nord Files

**User-centered file and content management for NordOS.**

Nord Files is the graphical file-management application
being developed for the Nord Software ecosystem.

Its purpose is to organize user-owned information around
meaningful content and everyday tasks rather than expose
the technical organization of the operating system by default.

## Design direction

Nord Files is intended to make User Space approachable,
predictable and independent of the software execution
architecture beneath it.

The target experience includes semantic views for:

- Applications.
- Documents.
- Music.
- Photos.
- Videos.
- Personal projects and other user-owned content.

Traditional folders and direct file organization remain
important capabilities.

Applications are intended to appear as registered,
launchable objects referencing installations in Application
Space rather than as exposed executable payloads.

## Architectural integration

The intended Nord Files experience distinguishes:

### User Space

Personal files, documents, media and registered application
objects presented through ordinary graphical navigation.

### Application Space

Application installations, libraries, runtimes and
development infrastructure.

Authorized Developer Mode access is intended to expose
relevant Application Space resources.

### Kernel Space

Underlying operating-system and hardware infrastructure,
which is not exposed through ordinary graphical navigation.

Nord Files is intended to use authorized resource access
and application-management interfaces rather than directly
modify protected system resources.

These describe the target architecture. Complete enforcement
and graphical integration remain under development.

## Current implementation

The repository contains the inherited Cutefish file manager,
which provides a substantial starting implementation:

- Icon and list views.
- File and folder navigation.
- File operations.
- Thumbnail generation and previews.
- Trash integration.
- Archive handling.
- Remote storage integration.
- Mounted removable devices.
- FUSE-based mounting of supported disk images and devices.
- Application launch and file chooser integration.

Remote storage and device infrastructure include SFTP,
SMB and MTP support.

## Development status

Nord Files has been established as an independently maintained
Nord Software repository.

The current source still consumes the inherited CutefishToolkit
and CutefishFiles CMake packages.

Migration to the native Nord Toolkit, Nord architectural APIs
and the complete SoftGlass interface is not yet complete.

The repository rename does not imply that its executable,
services or internal library identities have already changed.

## Building the current implementation

Use the matching transitional toolkit and file-management
Framework libraries.

The native Nord Framework client migration does not yet
include the inherited CutefishFiles library.

Conventional Debian development dependencies include:

    sudo apt install build-essential cmake pkg-config \
        libicu-dev libarchive-dev libzip-dev \
        libfuse3-dev libssh-dev libsmbclient-dev \
        libmtp-dev libudev-dev zlib1g-dev libbz2-dev \
        liblzma-dev liblzfse-dev libgtest-dev

Configure and build:

    cmake -S . -B build
    cmake --build build

Enable and run tests:

    cmake -S . -B build -DBUILD_TESTING=ON
    cmake --build build
    ctest --test-dir build --output-on-failure

Use an isolated development environment for installation
and file-operation validation.

## Roadmap

- Migrate to native Nord Toolkit controls.
- Establish the Nord Files SoftGlass interface.
- Implement semantic User Space navigation.
- Integrate authorized document and resource access.
- Integrate registered application objects.
- Implement Developer Mode navigation.
- Migrate or replace inherited mount and file services.
- Establish native Nord package and application identities.

## Related projects

- [NordOS](https://github.com/serjykalstryke/NordOS)
- [Nord Toolkit](https://github.com/serjykalstryke/NordToolkit)
- [Nord Framework](https://github.com/serjykalstryke/NordFramework)
- [Nord Software Center](https://github.com/serjykalstryke/NordSoftwareCenter)

## History and license

Nord Files originated from the Cutefish File Manager.

BSD-3-Clause. See [LICENSE](LICENSE).

Original copyright and attribution notices remain applicable.
