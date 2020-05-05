Build process for `maap-collector` electron app comprises the generation of required installation
files for both Windows and MacOS environments.

## Files

Currently, the following files are being generated during each build:
* latest-mac.yml
* latest.yml
* maap-collector-[instance]-[release-version]-[instance].dmg
* maap-collector-[instance]-[release-version]-[instance].dmg.blockmap
* maap-collector-[instance]-[release-version]-[instance].msi
* maap-collector-[instance]-setup-[release-version]-[instance].exe
* maap-collector-[instance]-setup-[release-version]-[instance].exe.blockmap

At this moment, macOS files are being used only for testing purposes, whereas Windows files are being used
in productive instances. Actual application installers are in `.dmg`, `.msi` and `.exe` files.

# Creating