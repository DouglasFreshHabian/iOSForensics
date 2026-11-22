# 🐧 Theos Takeover: Rebuilding JimWas Recorder on Linux

### A Fresh Forensics walkthrough: install Theos, patch an iOS project, build a rootless package, and deploy it to a Dopamine-jailbroken iPhone.

![Platform](https://img.shields.io/badge/Platform-Ubuntu%2026.04-orange)
![Build](https://img.shields.io/badge/Build-Theos-blue)
![Target](https://img.shields.io/badge/Target-iOS%2016.3.1-lightgrey)
![Architecture](https://img.shields.io/badge/Architecture-ARM64-green)

---

## 📌 Project overview

In this walkthrough, we take the existing JimWas Recorder (DiscreetCam) source repository, prepare a Linux-based Theos development environment, make the compatibility changes required for our tested build, compile the project, and install the resulting Debian package on a jailbroken iPhone.

This demonstrates that you can work with an existing Objective-C iOS project from Linux without relying on Xcode as your build environment.

### 🧪 Tested configuration

| Component | Tested configuration |
|---|---|
| Linux workstation | Ubuntu 26.04 Resolute |
| Project build system | Theos |
| Theos project directory | `~/iOS/DiscreetCam` |
| iPhone | iPhone 13 Pro Max |
| iOS | 16.3.1 (Build 20D67) |
| Jailbreak | Dopamine, rootless |
| Package manager | Sileo |
| Repository | `https://github.com/JimWas/DiscreetCam.git` |
| Debian package ID | `com.jimwas.recorder` |
| Built package version | `2.0.3` |
| Package architecture | `iphoneos-arm64` |
| Required iPhone compatibility package | `oldabi` 2.0.1 |

> 🔐 **Authorization and privacy:** Only build and install software on devices you own or are authorized to administer. Use camera and microphone features only with the device user's knowledge and consent, and follow applicable recording laws. This guide demonstrates installation and a foreground, permission-based test; it does not cover covert recording or bypassing iOS privacy protections.

## 🧭 What we're going to do

1. Install Linux build dependencies.
2. Install Theos and configure the environment.
3. Understand Theos NIC and why we do not need it for this existing repository.
4. Clone JimWas Recorder.
5. Add `JWRAvailabilityCompat.m` to resolve a missing availability-check symbol.
6. Replace the original Makefile with the corrected Linux/rootless Makefile.
7. Install `oldabi` on the iPhone.
8. Build the `.deb` package.
9. Transfer and install the package.
10. Open the companion app and perform a foreground test.

---

# 1. 🧰 Prepare Ubuntu

Theos should be installed and run as a **normal Linux user**, not root. Use root privileges only when installing system packages.

Install the build tools:

```bash
sudo apt update

sudo apt install -y \
    bash \
    curl \
    git \
    make \
    perl \
    clang \
    build-essential \
    libtool \
    pkg-config \
    fakeroot \
    dpkg-dev \
    ldid \
    xz-utils \
    unzip \
    ca-certificates \
    openssh-client
```

If you are already logged in as `root`, omit `sudo`.

These packages provide the compiler, Make, Perl, Git, package-building utilities, signing helper, and SSH/SCP client used in the workflow.

# 2. 🏗️ Install Theos

[Theos](https://theos.dev/) is a Make-based development and packaging system commonly used for jailbreak development. It supports building iOS projects from Linux.

Run the official installer as your **regular Linux user**:

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/theos/theos/master/bin/install-theos)"
```

The default installation location is:

```text
~/theos
```

The installer downloads Theos and its required toolchain components. The available SDKs can be inspected after installation.

## Configure Theos in Fish

If you use Fish, set `THEOS` as a universal variable:

```fish
set -Ux THEOS $HOME/theos
```

Open a new terminal, or reload your Fish session, then check:

```fish
echo $THEOS
ls $THEOS
ls $THEOS/sdks
```

## Configure Theos in Bash

For Bash, add this line to `~/.bashrc`:

```bash
export THEOS="$HOME/theos"
```

Reload the shell configuration:

```bash
source ~/.bashrc
```

Verify:

```bash
echo "$THEOS"
ls "$THEOS/sdks"
```

> ⚠️ **Do not install or run Theos as root.** The official Theos instructions specify a normal user installation. Use `sudo` only for system package installation.

## Verify the Theos installation

```bash
test -d "$THEOS" && echo "Theos directory found"
test -f "$THEOS/makefiles/common.mk" && echo "Theos makefiles found"
ls "$THEOS/bin"
ls "$THEOS/sdks"
```

The exact SDK directory name depends on the SDK downloaded and installed by the installer.

# 3. 🧱 What about Theos NIC?

Theos NIC means **New Instance Creator**. It generates a new project from a template, such as an iOS application, tweak, framework, or command-line tool.

Check whether NIC is present:

```bash
ls "$THEOS/bin/nic.pl"
```

Launch it:

```bash
perl "$THEOS/bin/nic.pl"
```

NIC 2.0 offers templates such as:

```text
iphone/application_modern
iphone/application_swift_modern
iphone/application_swiftui
iphone/tweak
iphone/tool
```

For example, selecting `iphone/application_modern` creates a new application project.

**We do not use NIC to recreate JimWas Recorder.** JimWas Recorder is an existing project with its own source files and build configuration. We clone that repository and adapt its Makefile for our build instead.

# 4. 📥 Clone the JimWas Recorder repository

Create the working directory:

```bash
mkdir -p ~/iOS
cd ~/iOS
```

Clone the repository:

```bash
git clone https://github.com/JimWas/DiscreetCam.git
```

Enter the project:

```bash
cd ~/iOS/DiscreetCam
```

The resulting project path is:

```text
~/iOS/DiscreetCam/
```

Inspect the files:

```bash
ls -la
find . -maxdepth 3 -type f | sort
```

Record the current Git revision and check for local changes:

```bash
git rev-parse --short HEAD
git status --short
```

# 5. 🩹 Add `JWRAvailabilityCompat.m`

The original source did not link successfully in the tested Ubuntu/Theos build environment. The linker reported a missing symbol:

```text
___isOSVersionAtLeast
```

This symbol is associated with compiler-generated operating-system availability checks. The build environment did not provide the expected implementation at link time.

To address this, we added a compatibility source file:

```text
JWRAvailabilityCompat.m
```

The file supplies the missing availability-check compatibility implementation using iOS runtime version information exposed through `NSProcessInfo`.

### Why is this file needed?

The compatibility source provides the implementation the linker could not find. It is not a new user-facing feature or a camera feature. It addresses a build/link compatibility issue.

The file must also be included in the source lists in the Makefile. If it exists in the project folder but is not compiled into the relevant targets, it will not resolve the missing symbol.

```text
#import <Foundation/Foundation.h>
#include <stdint.h>

/*
 * Compatibility implementation for the availability helper emitted by
 * this Linux/Theos Clang toolchain when compiling Objective-C @available.
 * The linker error spells this symbol as ___isOSVersionAtLeast; the C symbol
 * that must be provided by the object file is __isOSVersionAtLeast.
 */
__attribute__((visibility("default")))
int32_t __isOSVersionAtLeast(int32_t requiredMajor,
                             int32_t requiredMinor,
                             int32_t requiredPatch) {
    NSOperatingSystemVersion current =
        [NSProcessInfo processInfo].operatingSystemVersion;

    if (current.majorVersion != requiredMajor) {
        return current.majorVersion > requiredMajor ? 1 : 0;
    }

    if (current.minorVersion != requiredMinor) {
        return current.minorVersion > requiredMinor ? 1 : 0;
    }

    return current.patchVersion >= requiredPatch ? 1 : 0;
}
```

### Important reproducibility note

The saved project history confirms the filename, purpose, and that the compatibility file was included in both the tweak and companion-app source lists. The exact original contents of `JWRAvailabilityCompat.m` were not preserved in the available project artifacts.

**Use the exact known-good `JWRAvailabilityCompat.m` from the patched working checkout. Do not substitute a guessed implementation.** If you are recreating it, inspect the compiler-generated reference, expected symbol signature, and all call sites first.

Search the source tree for availability checks:

```bash
grep -RIn --exclude-dir=.git \
    -E 'isOSVersionAtLeast|___isOSVersionAtLeast|@available|NSProcessInfo' .
```

After applying the patch, confirm the file is present:

```bash
ls -l JWRAvailabilityCompat.m
```

# 6. 📝 Replace the Makefile

The Makefile tells Theos what to compile, which SDK and deployment target to use, which architectures to build, which frameworks to link, and how to package the result.

The original Makefile was replaced with our corrected file:

```text
Makefile-DiscreetCam-fixed
```

The active build file in the project directory must be named:

```text
Makefile
```

If you have the saved corrected Makefile alongside the project, back up the original and copy the corrected one into place:

```bash
cp Makefile Makefile.original
cp Makefile-DiscreetCam-fixed Makefile
```

If you downloaded the corrected Makefile separately, place it in the project directory first.

## The corrected Makefile

The following is the saved Makefile used for the successful build:

```make
export THEOS ?= $(HOME)/theos

ARCHS = arm64 arm64e

TARGET = iphone:clang:16.5:15.0

THEOS_PACKAGE_SCHEME = rootless
INSTALL_TARGET_PROCESSES = SpringBoard Preferences

include $(THEOS)/makefiles/common.mk

TWEAK_NAME = JimWasRecorder

JimWasRecorder_FILES = Tweak.xm JWRRecorderManager.m JWRPreferences.m JWRLogger.m JWRAvailabilityCompat.m

JimWasRecorder_FRAMEWORKS = AVFoundation AVFAudio Photos AudioToolbox UIKit Foundation

JimWasRecorder_CFLAGS = -fobjc-arc

JimWasRecorder_LDFLAGS = -Wl,-undefined,dynamic_lookup

APPLICATION_NAME = JWRRecorderApp

JWRRecorderApp_FILES = app/main.m app/JWRAppDelegate.m JWRRecorderManager.m JWRPreferences.m JWRLogger.m JWRLocationProvider.m JWRAvailabilityCompat.m

JWRRecorderApp_FRAMEWORKS = AVFoundation Photos CoreLocation AudioToolbox UIKit Foundation

JWRRecorderApp_CFLAGS = -fobjc-arc

JWRRecorderApp_INSTALL_PATH = /Applications

JWRRecorderApp_CODESIGN_FLAGS = -Sapp/JWRRecorderApp.entitlements

JWRRecorderApp_RESOURCE_FILES = app/JWRBlackVideo.mov app/Icons/AppIcon60x60@2x.png app/Icons/AppIcon60x60@3x.png app/Icons/AppIcon29x29@2x.png app/Icons/AppIcon29x29@3x.png app/Icons/AppIcon20x20@2x.png app/Icons/AppIcon20x20@3x.png

BUNDLE_NAME = JimWasRecorderPrefs

JimWasRecorderPrefs_FILES = prefs/JWRRootListController.m JWRPreferences.m JWRLogger.m

JimWasRecorderPrefs_FRAMEWORKS = UIKit AVFoundation

JimWasRecorderPrefs_PRIVATE_FRAMEWORKS = Preferences

JimWasRecorderPrefs_INSTALL_PATH = /Library/PreferenceBundles

JimWasRecorderPrefs_CFLAGS = -fobjc-arc

JimWasRecorderPrefs_RESOURCE_DIRS = prefs/Resources

JimWasRecorderPrefs_INFO_PLIST = prefs/JimWasRecorderPrefs.plist

BUNDLE_NAME += JWRVideoModule

JWRVideoModule_FILES = modules/JWRVideoModule.m JWRLogger.m

JWRVideoModule_FRAMEWORKS = UIKit

JWRVideoModule_PRIVATE_FRAMEWORKS = ControlCenterUIKit

JWRVideoModule_INSTALL_PATH = /Library/ControlCenter/Bundles

JWRVideoModule_CFLAGS = -fobjc-arc

JWRVideoModule_INFO_PLIST = modules/JWRVideoModule.plist

BUNDLE_NAME += JWRAudioModule

JWRAudioModule_FILES = modules/JWRAudioModule.m JWRLogger.m

JWRAudioModule_FRAMEWORKS = UIKit

JWRAudioModule_PRIVATE_FRAMEWORKS = ControlCenterUIKit

JWRAudioModule_INSTALL_PATH = /Library/ControlCenter/Bundles

JWRAudioModule_CFLAGS = -fobjc-arc

JWRAudioModule_INFO_PLIST = modules/JWRAudioModule.plist

include $(THEOS_MAKE_PATH)/tweak.mk

include $(THEOS_MAKE_PATH)/application.mk
include $(THEOS_MAKE_PATH)/bundle.mk

after-install::
	install.exec "sbreload"
```

### 🔧 Adjust the Theos path

The saved Makefile contains this machine-specific path:

```make
export THEOS ?= $(HOME)/theos
```

If your Linux username or Theos installation directory differs, change that line. For example, a portable home-directory setting is:

```make
export THEOS ?= $(HOME)/theos
```

The Makefile uses these important settings:

| Setting | Purpose |
|---|---|
| `ARCHS = arm64 arm64e` | Builds for the listed device architectures. |
| `TARGET = iphone:clang:16.5:15.0` | Selects the iOS SDK/toolchain and minimum deployment target used by this build. |
| `THEOS_PACKAGE_SCHEME = rootless` | Builds a package for a rootless jailbreak layout such as Dopamine. |
| `JimWasRecorder_FILES` | Lists the tweak source files, including the compatibility file. |
| `JWRRecorderApp_FILES` | Lists the companion app source files, including the compatibility file. |
| `*_FRAMEWORKS` | Lists Apple frameworks linked by each target. |
| `*_CFLAGS = -fobjc-arc` | Enables Objective-C Automatic Reference Counting. |
| `*_INSTALL_PATH` | Defines where the app or bundle is staged in the package. |
| `tweak.mk` | Adds the Theos tweak build rules. |
| `application.mk` | Adds the Theos application build rules. |
| `bundle.mk` | Adds the Theos bundle build rules. |

The corrected Makefile builds several components: the SpringBoard tweak, the companion application, the preferences bundle, and Control Center modules.

### Confirm the patch is wired into the build

```bash
grep -n 'JWRAvailabilityCompat.m' Makefile
```

You should see it in both:

```make
JimWasRecorder_FILES = ... JWRAvailabilityCompat.m
JWRRecorderApp_FILES = ... JWRAvailabilityCompat.m
```

Also verify that the project still contains the source paths referenced by the Makefile:

```bash
test -f Tweak.xm
test -f JWRRecorderManager.m
test -f app/main.m
test -f app/JWRAppDelegate.m
test -f prefs/JWRRootListController.m
test -f modules/JWRVideoModule.m
test -f modules/JWRAudioModule.m
```

# 7. 📱 Prepare the iPhone: install `oldabi`

The tested iPhone was an iPhone 13 Pro Max running iOS 16.3.1 with Dopamine rootless jailbreak.

The device also required the `oldabi` compatibility package. The version verified during our setup was:

```text
oldabi 2.0.1
```

Make sure SSH is enabled and that the phone is reachable from Ubuntu. Replace the example IP with the iPhone's current address.

Test the connection:

```bash
ssh mobile@192.168.1.227
```

Exit back to Ubuntu:

```bash
exit
```

Install `oldabi` from Ubuntu over SSH:

```bash
ssh mobile@192.168.1.227 'sudo apt-get update && sudo apt-get install -y oldabi'
```

Verify on the iPhone:

```bash
ssh mobile@192.168.1.227 'dpkg-query -W oldabi'
```

The installed package should report version 2.0.1 or newer.

> 💡 `oldabi` is a device-side compatibility dependency. Installing Theos on Ubuntu does not install this package on the iPhone.

# 8. 🔨 Build JimWas Recorder

Return to the patched project directory on Ubuntu:

```bash
cd ~/iOS/DiscreetCam
```

Clean any previous build output:

```bash
make clean
```

Build the release package:

```bash
make package FINALPACKAGE=1
```

The successful build produced:

```text
packages/com.jimwas.recorder_2.0.3_iphoneos-arm64.deb
```

Verify the package:

```bash
ls -lh packages/com.jimwas.recorder_2.0.3_iphoneos-arm64.deb
```

The build produced an ARM64 package. The build log also contained arm64e ABI warnings, but those did not prevent the ARM64 package from being generated in the tested environment.

If the build fails, start with the first compiler or linker error. In particular, verify:

- The `THEOS` path is correct.
- The configured iOS SDK exists under `$THEOS/sdks`.
- `JWRAvailabilityCompat.m` exists.
- The compatibility file is included in the tweak and app source lists.
- All source paths and resource files referenced by the Makefile exist.

# 9. 📦 Transfer the package to the iPhone

From Ubuntu, copy the generated package to the iPhone:

```bash
scp packages/com.jimwas.recorder_2.0.3_iphoneos-arm64.deb \
    mobile@192.168.1.227:/var/mobile/
```

Use the iPhone's current IP address if it has changed.

# 10. ⚙️ Install the package

Install the package using the iPhone's root SSH account:

```bash
ssh root@192.168.1.227 \
    'dpkg -i /var/mobile/com.jimwas.recorder_2.0.3_iphoneos-arm64.deb'
```

Verify the installed package:

```bash
ssh root@192.168.1.227 'dpkg -s com.jimwas.recorder'
```

The package identifier is:

```text
com.jimwas.recorder
```

If `dpkg` reports a dependency problem, resolve the named dependency through Sileo or the device's configured package manager before continuing.

# 11. 🔐 Open the companion app and grant permissions

The companion app bundle installed by this build is:

```text
/var/jb/Applications/JWRRecorderApp.app
```

Open it over SSH:

```bash
ssh mobile@192.168.1.227 \
    'uiopen --bundleid com.jimwas.recorder.app'
```

On the iPhone:

1. Unlock the device.
2. Keep JimWas Recorder open in the foreground.
3. Grant camera and microphone permissions when iOS requests them.
4. Grant any other permissions you intentionally want the app to use.
5. Confirm that the app is active before performing a capture test.

# 12. 🎥 Perform a foreground recording test

The foreground companion-app workflow was the working path established during testing.

With the app open and permissions granted, the tested foreground command was:

```bash
ssh mobile@192.168.1.227 \
    '/var/jb/Applications/JWRRecorderApp.app/JWRRecorderApp --post-foreground-video'
```

The same foreground toggle command was used again to stop the recording:

```bash
ssh mobile@192.168.1.227 \
    '/var/jb/Applications/JWRRecorderApp.app/JWRRecorderApp --post-foreground-video'
```

The tested capture session requested 1920 × 1080 video at 30 FPS with audio enabled.

A successful start log included:

```text
multitasking camera supported=1 enabled=1
capture startRunning returned running=1 interrupted=0
video+audio recording started
video recording confirmed healthy
```

The active recording was initially written beneath:

```text
/var/mobile/Documents/JimWasRecorder/.inprogress/
```

The recording directory was:

```text
/var/mobile/Documents/JimWasRecorder
```

List completed `.mov` files:

```bash
ssh mobile@192.168.1.227 \
    'find /var/mobile/Documents/JimWasRecorder -type f -name "*.mov" ! -path "*/.inprogress/*" -ls'
```

## 📤 Copy a recording from the iPhone to Ubuntu

Once the recording has finished and the `.mov` file appears in the recording directory, use `scp` from the Ubuntu workstation to copy it off the iPhone.

For example, the test recording shown in this walkthrough was:

```text
JWR_2026-11-21_02-06-33-309.mov
```

Create a directory on Ubuntu for the recordings, then copy the file from the phone. Replace the example IP address with the iPhone's current IP address:

```bash
mkdir -p ~/JimWasRecordings

scp mobile@192.168.1.227:/var/mobile/Documents/JimWasRecorder/JWR_2026-11-21_02-06-33-309.mov \
    ~/JimWasRecordings/
```

You can then play the copied video on Ubuntu with `mpv`:

```bash
mpv ~/JimWasRecordings/JWR_2026-11-21_02-06-33-309.mov
```

If `mpv` is not installed:

```bash
sudo apt update
sudo apt install -y mpv
```

To confirm the file arrived and check its size:

```bash
ls -lah ~/JimWasRecordings/
```

The `scp` command is run on Ubuntu, not inside the iPhone's SSH session. It copies the completed `.mov` file from the phone to your local Linux machine. Wait until recording has stopped and the file is finalized before copying it; avoid copying files still being written inside `.inprogress/`.

> ⚠️ **Testing note:** The foreground capture session started and generated a `.mov` file during testing, but the first resulting video showed colored/distorted imagery. A successful session start and file creation do not prove that the resulting video is visually correct. Inspect a short test recording before relying on the output.

---

# 🛠️ Troubleshooting

### Theos directory is not found

Check the variable:

```bash
echo "$THEOS"
```

It should point to the directory where Theos was installed, normally:

```text
/home/yourusername/theos
```

For Fish:

```fish
set -Ux THEOS $HOME/theos
```

### The SDK cannot be found

Inspect installed SDKs:

```bash
ls "$THEOS/sdks"
```

Compare the SDK version available on disk with the `TARGET` setting in the Makefile.

### `___isOSVersionAtLeast` is undefined

Confirm that:

```text
JWRAvailabilityCompat.m
```

exists and that it is included in the source lists for both the tweak and companion app. Use the known-good compatibility implementation; do not add a guessed function signature.

### The package has the wrong architecture

Check the Makefile:

```make
ARCHS = arm64 arm64e
```

The successful package from this session was:

```text
iphoneos-arm64
```

### The package does not install

Check the package metadata and dependency output:

```bash
dpkg-deb -I packages/com.jimwas.recorder_2.0.3_iphoneos-arm64.deb
```

Then inspect the error reported by `dpkg` on the iPhone.

### The app does not open

Verify that the package is installed:

```bash
ssh root@192.168.1.227 'dpkg -s com.jimwas.recorder'
```

Check that the companion app bundle exists:

```bash
ssh root@192.168.1.227 \
    'ls -ld /var/jb/Applications/JWRRecorderApp.app'
```

### The video is distorted

The first generated test file showed colored/distorted imagery even though the capture session reported that it had started. Treat this as an unresolved video-quality issue and inspect the actual output before considering the recording workflow validated.

---

# 📚 Official resources

- [Theos documentation](https://theos.dev/)
- [Theos Linux installation guide](https://theos.dev/docs/installation-linux)
- [Theos configuration](https://theos.dev/docs/configuration)
- [Theos NIC documentation](https://theos.dev/docs/nic)
- [Theos packaging documentation](https://theos.dev/docs/packaging)
- [JimWas DiscreetCam source repository](https://github.com/JimWas/DiscreetCam)

---

## 🎬 Fresh Forensics

🐧 **Linux is the workstation.**  
🔧 **Theos is the build system.**  
🩹 **The compatibility patch fixes the missing symbol.**  
📦 **Theos packages the project.**  
📱 **The iPhone is the deployment target.**

### Build it. Patch it. Understand it.

**Fresh Forensics — Linux, Cybersecurity & Digital Forensics**
