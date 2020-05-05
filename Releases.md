## Overview

Releases of new versions of Maap Collector are published according to lifecycles of projects (https://github.com/instedd/maap-collector/projects), usually grouping a couple of features and bug fixes on each iteration. Each release comprises the publication of a group of files required for the installation
of Maap Collector in both Windows and MacOs environments, that are generated after each successful build.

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