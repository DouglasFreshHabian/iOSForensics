## 🐧 Building an Intentionally Vulnerable iOS Application with Theos & Frida

Welcome to another Fresh Forensics hands-on security lab!

In this walkthrough, we're going to build a deliberately vulnerable iOS application using **Theos**, install it on a jailbroken iPhone, and use **Frida** to investigate how hardcoded credentials can be exposed.

We'll demonstrate two techniques:

1. 🔎 **Static Analysis:** Extract hardcoded credentials directly from the compiled application binary using Linux.
2. 🕵️ **Dynamic Analysis:** Attach Frida to the running application, intercept its authentication method, and inspect credentials at runtime.

The objective is to demonstrate why embedding credentials directly into a mobile application is dangerous and how security researchers can identify this weakness.

> ⚠️ **Disclaimer:** This application is intentionally vulnerable and designed exclusively for security education and authorized testing. Never use hardcoded production credentials in a real application.

---

## 🎯 Lab Overview

### What we're building

A small iOS application called `HardcodedCredentials`.

The application contains:

- A username field.
- A password field.
- A login button.
- A simple authentication method.
- Intentionally hardcoded credentials.

Our test credentials:

| Field | Value |
|---|---|
| Username | `admin` |
| Password | `Fresh123` |

### Lab Environment

| Component | Configuration |
|---|---|
| Development OS | Ubuntu Linux |
| Development Framework | Theos |
| Programming Language | Objective-C |
| Target Device | iPhone 13 Pro Max |
| iOS Version | 16.3.1 |
| Build Version | 20D67 |
| Jailbreak | Dopamine (rootless) |
| Dynamic Instrumentation | Frida 17.23.3 |
| Application Architecture | arm64 |

### OWASP Classification

This exercise demonstrates **OWASP Mobile Top 10 2024 — M1: Improper Credential Usage**.

Hardcoded credentials are specifically identified in the OWASP discussion of improper credential handling.

Reference: https://owasp.org/www-project-mobile-top-10/

---

# 🛠️ Part 1 — Installing Theos on Ubuntu

Theos is a cross-platform build system used to develop applications, tweaks, utilities, and other software for Apple platforms.

We'll use Theos to compile our Objective-C source code and package the application into an installable Debian package.

### 1. Install prerequisites

On Ubuntu, install the required prerequisites:

```bash
sudo apt install bash curl sudo
```

If you're already operating as root, you can omit `sudo`.

### 2. Install Theos

Run the official installer as your normal Linux user:

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/theos/theos/master/bin/install-theos)"
```

The installer sets up Theos and its required components.

### 3. Configure the THEOS environment variable

The default installation directory is:

```text
~/theos
```

Since we're using the fish shell, configure the environment variable:

```fish
set -Ux THEOS $HOME/theos
```

Verify the installation:

```bash
ls -lah $THEOS
```

Verify that NIC is available:

```bash
ls -lah $THEOS/bin/nic.pl
```

The New Instance Creator (NIC) is used to generate new Theos projects from templates.

Official documentation:

https://theos.dev/docs/installation-linux

---

# 🏗️ Part 2 — Creating the iOS Application

We're going to create a standard Objective-C iOS application using Theos NIC.

### 1. Create the project directory

One small but important detail: **run NIC from the parent directory rather than creating the project directory first.**

Otherwise, NIC will create an unnecessary nested directory.

```bash
mkdir -p ~/Theos
cd ~/Theos
```

### 2. Launch NIC

```bash
$THEOS/bin/nic.pl
```

Choose the following options:

```text
Choose a Template (required): 1
Project Name (required): HardcodedCredentials
Package Name [com.yourcompany.hardcodedcredentials]: com.freshforensics.hardcodedcredentials
Author/Maintainer Name [fresh]: fresh
[iphone/application_modern] Class name prefix (two or more characters) [XX]: FF
```

**Important:** Enter `com.freshforensics.hardcodedcredentials` at the package name prompt. Do not simply press Enter and accept the default `com.yourcompany` identifier.

The `FF` class prefix gives us:

- `FFAppDelegate`
- `FFRootViewController`

NIC should create the following project:

```text
~/Theos/HardcodedCredentials/
```

Enter the project directory:

```bash
cd ~/Theos/HardcodedCredentials
```

### 3. Inspect the project structure

```bash
tree
```

Our generated project should resemble:

```text
HardcodedCredentials/
├── control
├── FFAppDelegate.h
├── FFAppDelegate.m
├── FFRootViewController.h
├── FFRootViewController.m
├── main.m
├── Makefile
└── Resources/
    ├── AppIcon29x29@2x.png
    ├── AppIcon40x40@2x.png
    ├── AppIcon60x60@2x.png
    └── Info.plist
```

The generated template contains the application boilerplate. We'll modify the Makefile, package metadata, application identifier, and root view controller.

---

# ⚙️ Part 3 — Configuring the Theos Project

### 1. Update the Makefile

Open the Makefile:

```bash
nano Makefile
```

Replace its contents with:

```makefile
TARGET := iphone:clang:latest:13.0
THEOS_PACKAGE_SCHEME = rootless
ARCHS = arm64

INSTALL_TARGET_PROCESSES = HardcodedCredentials

include $(THEOS)/makefiles/common.mk

APPLICATION_NAME = HardcodedCredentials

HardcodedCredentials_FILES = main.m FFAppDelegate.m FFRootViewController.m
HardcodedCredentials_FRAMEWORKS = UIKit CoreGraphics
HardcodedCredentials_CFLAGS = -fobjc-arc

include $(THEOS_MAKE_PATH)/application.mk
```

A few important settings:

| Setting | Purpose |
|---|---|
| `TARGET` | Sets the iOS deployment target |
| `THEOS_PACKAGE_SCHEME` | Enables rootless packaging |
| `ARCHS` | Builds for ARM64 |
| `APPLICATION_NAME` | Defines the application name |
| `INSTALL_TARGET_PROCESSES` | Identifies the application process |

### 2. Update the control file

Open:

```bash
nano control
```

Use the following metadata:

```text
Package: com.freshforensics.hardcodedcredentials
Name: HardcodedCredentials
Version: 0.0.1
Architecture: iphoneos-arm64
Description: Intentionally vulnerable iOS hardcoded credentials lab
Maintainer: fresh
Author: fresh
Section: Utilities
```

Save the file.

### 3. Correct the application bundle identifier

This is an important step.

During our original build, we changed the package identifier in `control`, but the application still contained the original NIC-generated identifier:

```text
com.yourcompany.hardcodedcredentials
```

This caused Frida to fail when we attempted to attach using our Fresh Forensics identifier.

The package identifier and the application's `CFBundleIdentifier` are separate pieces of metadata. Both need to match.

Our application identifier should be:

```text
com.freshforensics.hardcodedcredentials
```

Inspect the current value:

```bash
grep -A1 CFBundleIdentifier Resources/Info.plist
```

Update the plist using Python's built-in `plistlib` module:

```bash
python3 - <<'PY'
import plistlib

path = "Resources/Info.plist"

with open(path, "rb") as f:
    plist = plistlib.load(f)

plist["CFBundleIdentifier"] = "com.freshforensics.hardcodedcredentials"

with open(path, "wb") as f:
    plistlib.dump(plist, f)

print("[+] Bundle identifier updated:")
print(plist["CFBundleIdentifier"])
PY
```

Verify:

```bash
grep -A1 CFBundleIdentifier Resources/Info.plist
```

Expected:

```text
CFBundleIdentifier
com.freshforensics.hardcodedcredentials
```

This corrects the source plist. Theos will regenerate the application plist during the next build.

**Remember:** Always verify both `control` and `Resources/Info.plist` before packaging an application.

---

# 💻 Part 4 — Creating the Vulnerable Login Screen

Now we'll implement our login interface.

### 1. Update FFRootViewController.h

Open:

```bash
nano FFRootViewController.h
```

Replace the contents with:

```objective-c
#import <UIKit/UIKit.h>

@interface FFRootViewController : UIViewController

@end
```

The generated template initially uses `UITableViewController`. We're changing it to `UIViewController` because we're creating a simple login screen rather than a table-based interface.

### 2. Update FFRootViewController.m

Open:

```bash
nano FFRootViewController.m
```

Replace its contents with:

```objective-c
#import "FFRootViewController.h"

@interface FFRootViewController ()

@property (nonatomic, strong) UITextField *usernameField;
@property (nonatomic, strong) UITextField *passwordField;
@property (nonatomic, strong) UILabel *statusLabel;

@end

@implementation FFRootViewController

- (void)viewDidLoad {
    [super viewDidLoad];

    self.title = @"Hardcoded Credentials Lab";
    self.view.backgroundColor = [UIColor systemBackgroundColor];

    UILabel *titleLabel = [[UILabel alloc] init];
    titleLabel.text = @"Fresh Vulnerable Lab";
    titleLabel.font = [UIFont boldSystemFontOfSize:26];
    titleLabel.textAlignment = NSTextAlignmentCenter;
    titleLabel.translatesAutoresizingMaskIntoConstraints = NO;

    self.usernameField = [[UITextField alloc] init];
    self.usernameField.placeholder = @"Username";
    self.usernameField.borderStyle = UITextBorderStyleRoundedRect;
    self.usernameField.autocapitalizationType = UITextAutocapitalizationTypeNone;
    self.usernameField.translatesAutoresizingMaskIntoConstraints = NO;

    self.passwordField = [[UITextField alloc] init];
    self.passwordField.placeholder = @"Password";
    self.passwordField.borderStyle = UITextBorderStyleRoundedRect;
    self.passwordField.secureTextEntry = YES;
    self.passwordField.translatesAutoresizingMaskIntoConstraints = NO;

    UIButton *loginButton = [UIButton buttonWithType:UIButtonTypeSystem];
    [loginButton setTitle:@"Login" forState:UIControlStateNormal];
    loginButton.titleLabel.font = [UIFont boldSystemFontOfSize:18];
    loginButton.translatesAutoresizingMaskIntoConstraints = NO;

    [loginButton addTarget:self
                    action:@selector(loginButtonPressed)
          forControlEvents:UIControlEventTouchUpInside];

    self.statusLabel = [[UILabel alloc] init];
    self.statusLabel.textAlignment = NSTextAlignmentCenter;
    self.statusLabel.translatesAutoresizingMaskIntoConstraints = NO;

    UIStackView *stack = [[UIStackView alloc] initWithArrangedSubviews:@[
        titleLabel,
        self.usernameField,
        self.passwordField,
        loginButton,
        self.statusLabel
    ]];

    stack.axis = UILayoutConstraintAxisVertical;
    stack.spacing = 20;
    stack.translatesAutoresizingMaskIntoConstraints = NO;

    [self.view addSubview:stack];

    [NSLayoutConstraint activateConstraints:@[
        [stack.centerYAnchor constraintEqualToAnchor:self.view.centerYAnchor],
        [stack.leadingAnchor constraintEqualToAnchor:self.view.leadingAnchor constant:35],
        [stack.trailingAnchor constraintEqualToAnchor:self.view.trailingAnchor constant:-35]
    ]];
}

- (BOOL)authenticateUser:(NSString *)username
               password:(NSString *)password {

    // INTENTIONALLY VULNERABLE: Hardcoded credentials

    NSString *validUsername = @"admin";
    NSString *validPassword = @"Fresh123";

    return [username isEqualToString:validUsername] &&
           [password isEqualToString:validPassword];
}

- (void)loginButtonPressed {

    BOOL authenticated = [self authenticateUser:self.usernameField.text
                                       password:self.passwordField.text];

    if (authenticated) {
        self.statusLabel.text = @"Authentication Successful!";
        self.statusLabel.textColor = [UIColor systemGreenColor];
    } else {
        self.statusLabel.text = @"Invalid Credentials";
        self.statusLabel.textColor = [UIColor systemRedColor];
    }
}

@end
```

### 3. Understand the vulnerability

The critical portion of our application is:

```objective-c
NSString *validUsername = @"admin";
NSString *validPassword = @"Fresh123";
```

We're embedding the username and password directly into the application source code.

When Theos compiles the application, these string literals become part of the compiled application binary.

This creates two opportunities for investigation:

- Static analysis can search the compiled executable for the embedded strings.
- Dynamic instrumentation can observe the arguments passed into the authentication method.

The method we'll investigate with Frida is:

```objective-c
- (BOOL)authenticateUser:(NSString *)username
               password:(NSString *)password
```

### 4. Verify the application delegate

The generated `FFAppDelegate.m` already loads our root view controller.

It should look like this:

```objective-c
#import "FFAppDelegate.h"
#import "FFRootViewController.h"

@implementation FFAppDelegate

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    _window = [[UIWindow alloc] initWithFrame:[UIScreen mainScreen].bounds];
    _rootViewController = [[UINavigationController alloc] initWithRootViewController:[[FFRootViewController alloc] init]];
    _window.rootViewController = _rootViewController;
    [_window makeKeyAndVisible];
    return YES;
}

@end
```

No additional modifications are necessary.

---

# 🔨 Part 5 — Building the Application

We're ready to compile our application.

From the project directory:

```bash
make clean
make package
```

Our build should compile the Objective-C source files, link the application, sign it, and generate a Debian package.

A successful build should produce output similar to:

```text
==> Cleaning…
> Making all for application HardcodedCredentials…
==> Copying resource directories into the application wrapper…
==> Compiling FFRootViewController.m (arm64)…
==> Compiling main.m (arm64)…
==> Compiling FFAppDelegate.m (arm64)…
==> Linking application HardcodedCredentials (arm64)…
==> Generating debug symbols for HardcodedCredentials…
==> Signing HardcodedCredentials…
> Making stage for application HardcodedCredentials…
dm.pl: building package `com.freshforensics.hardcodedcredentials:iphoneos-arm64'
```

The generated package should be:

```text
packages/com.freshforensics.hardcodedcredentials_0.0.1-1+debug_iphoneos-arm64.deb
```

Verify:

```bash
ls -lah packages/
```

---

# 📱 Part 6 — Installing the Application on the iPhone

Transfer the package to the jailbroken iPhone.

Replace `<IPHONE_IP>` with your device's SSH address:

```bash
scp packages/com.freshforensics.hardcodedcredentials_0.0.1-1+debug_iphoneos-arm64.deb mobile@<IPHONE_IP>:/var/mobile/
```

Connect over SSH:

```bash
ssh mobile@<IPHONE_IP>
```

Install the package as root:

```bash
dpkg -i /var/mobile/com.freshforensics.hardcodedcredentials_0.0.1-1+debug_iphoneos-arm64.deb
```

If you're logged in as a non-root user with sudo configured, use:

```bash
sudo dpkg -i /var/mobile/com.freshforensics.hardcodedcredentials_0.0.1-1+debug_iphoneos-arm64.deb
```

### Verify installation

Back on Ubuntu:

```bash
frida-ps -Uai | grep -i Hardcoded
```

Expected:

```text
HardcodedCredentials  com.freshforensics.hardcodedcredentials
```

**Important:** Verify the bundle identifier carefully. We previously encountered a mismatch between the package identifier and the application's original `com.yourcompany` bundle identifier.

---

# 🧪 Part 7 — Test the Application

Launch HardcodedCredentials on the iPhone.

The application should display:

- Fresh Vulnerable Lab
- Username field
- Password field
- Login button

### Test successful authentication

Enter:

```text
Username: admin
Password: Fresh123
```

Expected:

```text
Authentication Successful!
```

### Test unsuccessful authentication

Try:

```text
Username: admin
Password: pass
```

Expected:

```text
Invalid Credentials
```

We've now verified that both authentication paths work.

---

# 🕵️ Part 8 — Dynamic Analysis with Frida

Now we're going to attach Frida to the running application and intercept its authentication method.

Our goal is to observe the username and password passed into the method.

### 1. Identify the running application

From Ubuntu:

```bash
frida-ps -Uai | grep -i Hardcoded
```

Confirm the application identifier:

```text
com.freshforensics.hardcodedcredentials
```

### 2. Create the Frida script

Create a working directory if necessary:

```bash
mkdir -p ~/ios-Frida
cd ~/ios-Frida
```

Create the script:

```bash
nano credentials.js
```

Add:

```javascript
'use strict';

if (!ObjC.available) {
    console.log('[-] Objective-C runtime unavailable');
} else {
    const cls = ObjC.classes.FFRootViewController;
    const method = cls['- authenticateUser:password:'];

    if (!method) {
        console.log('[-] Authentication method not found');
    } else {
        console.log('[+] Found FFRootViewController');
        console.log('[+] Hooking authenticateUser:password:');

        Interceptor.attach(method.implementation, {
            onEnter(args) {
                const username = new ObjC.Object(args[2]);
                const password = new ObjC.Object(args[3]);

                console.log('\n[+] Authentication method called');
                console.log('[+] Username: ' + username.toString());
                console.log('[+] Password: ' + password.toString());
            },

            onLeave(retval) {
                console.log('[+] Authentication result: ' +
                    (retval.toInt32() !== 0 ? 'SUCCESS' : 'FAILURE'));
            }
        });
    }
}
```

### 3. Understand the Frida hook

The Objective-C method has this signature:

```objective-c
- (BOOL)authenticateUser:(NSString *)username
               password:(NSString *)password
```

Frida receives the native method arguments:

| Argument | Meaning |
|---|---|
| `args[0]` | Objective-C object (`self`) |
| `args[1]` | Objective-C selector |
| `args[2]` | Username |
| `args[3]` | Password |

This is why our script uses:

```javascript
const username = new ObjC.Object(args[2]);
const password = new ObjC.Object(args[3]);
```

We're wrapping the native Objective-C object pointers so Frida can inspect their string values.

`onEnter` executes when the method is called.

`onLeave` executes when the method returns. Since our method returns a Boolean, we can inspect whether authentication succeeded.

### 4. Attach Frida

Make sure the application is running on the iPhone.

From Ubuntu:

```bash
frida -U -N com.freshforensics.hardcodedcredentials -l credentials.js
```

Expected initial output:

```text
[+] Found FFRootViewController
[+] Hooking authenticateUser:password:
```

Frida is now attached and waiting for the authentication method to execute.

### 5. Trigger the hook

Keep the Frida session open.

On the iPhone, try logging in with:

```text
Username: admin
Password: pass
```

Then try:

```text
Username: admin
Password: Fresh123
```

Our actual test produced:

```text
[+] Authentication method called
[+] Username: admin
[+] Password: pass
[+] Authentication result: FAILURE

[+] Authentication method called
[+] Username: admin
[+] Password: Fresh123
[+] Authentication result: SUCCESS
```

**We successfully intercepted the authentication method and observed the credentials at runtime.**

### What did we demonstrate?

The password field uses:

```objective-c
self.passwordField.secureTextEntry = YES;
```

This masks the password visually on the screen.

However, it does not prevent someone with instrumentation access to the application process from inspecting the string passed into the authentication method.

This demonstrates the difference between masking a password in the user interface and protecting sensitive information during application execution.

---

# 🔎 Part 9 — Static Analysis with Linux

We've successfully demonstrated dynamic instrumentation.

Now let's investigate the compiled application without launching it or attaching Frida.

Our goal is to recover the embedded username and password directly from the executable.

### 1. Extract the application package

Return to the Theos project directory:

```bash
cd ~/Theos/HardcodedCredentials
```

Create an extraction directory:

```bash
mkdir -p /tmp/hardcoded-lab
```

Extract the Debian package:

```bash
dpkg-deb -x packages/com.freshforensics.hardcodedcredentials_0.0.1-1+debug_iphoneos-arm64.deb /tmp/hardcoded-lab
```

### 2. Locate the executable

Search for the application binary:

```bash
find /tmp/hardcoded-lab -name HardcodedCredentials -type f
```

Our package extraction placed the application under:

```text
/tmp/hardcoded-lab/var/jb/Applications/HardcodedCredentials.app/HardcodedCredentials
```

### 3. Search for the embedded password

Use Linux `strings`:

```bash
strings /tmp/hardcoded-lab/var/jb/Applications/HardcodedCredentials.app/HardcodedCredentials | grep -i fresh
```

Our actual output:

```text
Fresh Vulnerable Lab
Fresh123
```

We recovered the password directly from the compiled executable.

### 4. Search for both credentials

Run:

```bash
strings /tmp/hardcoded-lab/var/jb/Applications/HardcodedCredentials.app/HardcodedCredentials | grep -E 'admin|Fresh123'
```

Expected:

```text
admin
Fresh123
```

We did not need to:

- Launch the application.
- Attach Frida.
- Enter a username or password.
- Successfully authenticate.
- Access the original Objective-C source code.

We simply extracted the application package and searched the compiled executable.

---

# 📡 Part 10  — Live iOS Logging with pymobiledevice3

There's another useful technique we can use while investigating our vulnerable application: monitoring its logs directly from Linux.

Since we already have `pymobiledevice3` installed, we can use it to observe log messages associated with our application process in real time.

This gives us another perspective into what happens when users interact with the application.

### 1. Identify the application PID

First, identify our running application:

```bash
frida-ps -Uai | grep -i Hardcoded
```

Our previous output:

```text
2134  HardcodedCredentials  com.freshforensics.hardcodedcredentials
```

The important value here is:

```text
2134
```

This is the process ID (PID) of our running application.

**Remember:** PIDs are temporary. They can change when an application is terminated and relaunched. Always retrieve the current PID before starting a new monitoring session.

### 2. Start live system logging

Open another terminal on Ubuntu and run:

```bash
pymobiledevice3 syslog live --pid 2134
```

Replace `2134` with the current PID reported by `frida-ps`.

This starts a live stream of log messages associated with the selected process.

### 3. Interact with the application

Keep the logging session running.

On your iPhone:

1. Open HardcodedCredentials.
2. Enter an incorrect username or password.
3. Attempt authentication.
4. Try again using the correct credentials.
5. Observe the Ubuntu terminal.

You should see messages associated with the application and the system frameworks it uses.

### 4. Understanding the output

Our captured logs included entries such as:

```text
HardcodedCredentials{UIKitCore}[2134] <DEBUG>:
useVisualModeWindowed: 0 (windowingModeEnabled: 0)
```

And:

```text
HardcodedCredentials{UIKitCore}[2134] <NOTICE>:
Sending UIEvent type: 0; subtype: 0; to windows: 1
```

We also observed:

```text
HardcodedCredentials{TextInput}[2134] <DEBUG>: <private>
```

These entries provide information about activity associated with the application process.

Some of the frameworks we observed included:

| Framework | General Purpose |
|---|---|
| UIKitCore | User interface and event handling |
| TextInput | Text entry and keyboard-related functionality |
| AudioToolbox | Audio services |
| CoreFoundation | Core system functionality |

The `private` placeholder is an indication that the corresponding log content has been redacted. It does not mean that the application is necessarily hiding credentials.

**Important:** These particular logs demonstrate UI and system-framework activity. They do not show our hardcoded password or prove that authentication data is being logged.

### 5. Why this is useful

Live logging is valuable because it gives us another source of evidence while investigating an application.

We can correlate:

- The time a user presses the login button.
- The activity reported by UIKit.
- Application-generated diagnostic messages.
- Frida's intercepted authentication method.
- The authentication result.

For example, we can keep three terminals open:

**Terminal 1 — Frida**

```bash
frida -U -N com.freshforensics.hardcodedcredentials -l credentials.js
```

**Terminal 2 — Live iOS logs**

```bash
pymobiledevice3 syslog live --pid 2134
```

**Terminal 3 — Process identification**

```bash
frida-ps -Uai | grep -i Hardcoded
```

Now we can interact with the application and observe it through multiple instrumentation techniques simultaneously.

### 6. Optional: Add application-generated log messages

We can also add our own diagnostic messages to the Objective-C application.

For example, inside `loginButtonPressed`, after the authentication method returns:

```objective-c
NSLog(@"[FreshLab] Authentication result: %@",
      authenticated ? @"SUCCESS" : @"FAILURE");
```

Rebuild and reinstall the application.

When we monitor the process with pymobiledevice3, we can look for our application-generated message.

**Security note:** Never log real passwords, authentication tokens, or other sensitive information. For this intentionally vulnerable lab, we can observe authentication outcomes without writing the credentials into the system log.

---

### 🧠 What We Learned

We now have three complementary approaches to investigating our iOS application:

| Technique | Tool | What It Reveals |
|---|---|---|
| Static analysis | `strings` | Embedded credentials in the executable |
| Dynamic instrumentation | Frida | Runtime method calls, arguments, and return values |
| Live logging | pymobiledevice3 | Application and system-framework log activity |

The important lesson is that no single technique tells us everything.

Combining static analysis, runtime instrumentation, and operating-system logging gives us a much richer understanding of application behavior.

**Fresh Forensics — Learn. Investigate. Understand. 🐧**

# 📊 What We Demonstrated

We now have two successful demonstrations of the same underlying security weakness.

## 🔎 Static Analysis

**Tool:** Linux `strings`

We extracted the compiled application from its Debian package and recovered:

```text
admin
Fresh123
```

This demonstrates that credentials embedded in an application can remain recoverable after compilation.

## 🕵️ Dynamic Analysis

**Tool:** Frida

We attached to the running application, located:

```objective-c
-authenticateUser:password:
```

We intercepted the method and observed:

```text
Username: admin
Password: Fresh123
Authentication result: SUCCESS
```

This demonstrates that credentials passed through an application method can be inspected at runtime.

## Summary

| Technique | Tool | Result |
|---|---|---|
| Application development | Theos | Successful |
| Application compilation | Theos | Successful |
| Package installation | dpkg | Successful |
| Runtime instrumentation | Frida | Successful |
| Authentication interception | Frida | Successful |
| Credential extraction | strings | Successful |

---

# 🛡️ Part 11 — How Should This Be Fixed?

The correct solution is not to hide the password, encode it, or make the string harder to find.

The fundamental problem is that we're placing a shared authentication secret inside an application distributed to users.

Anything embedded in a client-side application should be treated as potentially accessible to someone who can inspect that application.

A more secure architecture would:

1. Avoid embedding shared passwords, API secrets, or private keys in the application.
2. Perform authentication through a properly secured backend service.
3. Validate authentication and authorization on the server rather than trusting client-side checks.
4. Issue short-lived, revocable access tokens where appropriate.
5. Protect sensitive data during transmission using HTTPS and appropriate TLS configuration.
6. Avoid exposing credentials through logs, debugging output, or error messages.

Simply moving a hardcoded password into another client-side file or obfuscating it does not solve the underlying problem.

---

# 🐧 Final Thoughts

This was a relatively small application, but it demonstrates an important concept in mobile application security.

We used Theos to create an intentionally vulnerable iOS application, Linux to inspect the compiled binary, and Frida to observe the application's behavior at runtime.

We didn't need an elaborate application, complicated exploit chain, or a collection of specialized tools.

We built the application ourselves, understood exactly where the vulnerability existed, and demonstrated two independent ways of exposing the credentials.

**The lesson: Compiling an application doesn't make its secrets secret.**

The real value of mobile application security testing is understanding what an application exposes, how that exposure happens, and how developers can prevent it.

---

## 📚 References

- [Theos — Official Documentation](https://theos.dev/docs/)
- [Theos — Linux Installation](https://theos.dev/docs/installation-linux)
- [Theos — New Instance Creator](https://theos.dev/docs/nic)
- [Frida — Official Documentation](https://frida.re/docs/home/)
- [OWASP Mobile Top 10](https://owasp.org/www-project-mobile-top-10/)
- [OWASP M1 — Improper Credential Usage](https://owasp.org/www-project-mobile-top-10/2023-risks/m1-improper-credential-usage.html)
- [OWASP Mobile Application Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Mobile_Application_Security_Cheat_Sheet.html)

**Fresh Forensics — Learn. Investigate. Understand.** 🐧
