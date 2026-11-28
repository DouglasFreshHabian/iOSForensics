# 🐧 iOSCTF — Building an iOS Security Testing Lab with Ubuntu Linux

## 📱 Introduction

In this walkthrough, we're setting up **iOSCTF**, an intentionally vulnerable iOS application designed to teach mobile application security testing.

We'll use an Ubuntu Linux workstation as our analysis environment and an iPhone as our testing device. The application communicates with a companion server running on Ubuntu, allowing us to investigate vulnerabilities involving insecure storage, network communications, WebViews, authentication, and more.

We'll cover:

- Downloading and installing the iOSCTF IPA.
- Cloning the official GitHub repository.
- Setting up a Python virtual environment using Fish.
- Installing the server requirements.
- Starting the companion server.
- Configuring UFW and local network connectivity.
- Connecting the iPhone to our Ubuntu server.

### 🧰 Lab Environment

| Component | Configuration |
|---|---|
| Workstation | Ubuntu Linux |
| Mobile device | iPhone 13 Pro Max |
| iOS version | 16.3.1 |
| Jailbreak | Dopamine (rootless) |
| App installer | TrollStore |
| Application | iOSCTF |
| Bundle ID | `com.iosctf.app` |
| HTTP server | Port 8000 |
| HTTPS server | Port 8443 |
| Shell | Fish |
| Instrumentation | Frida |

### 📥 Project Downloads

**Official GitHub repository:**

https://github.com/quixottte/iOSCTF

**Download the iOS application from Releases:**

https://github.com/quixottte/iOSCTF/releases/download/1.0/CTFApp.ipa

---

# 1. 📦 Download the iOSCTF Application

Download the IPA directly from the project's Releases:

```bash
wget https://github.com/quixottte/iOSCTF/releases/download/1.0/CTFApp.ipa \
    -O ~/Downloads/CTFApp.ipa
```

An IPA is essentially a ZIP archive containing an iOS application bundle, its executable, configuration files, and resources.

### Inspect the IPA

Before installing an application, it's useful to inspect its contents.

```bash
unzip -l ~/Downloads/CTFApp.ipa | less
```

Extract the application:

```bash
mkdir -p /tmp/ctf-inspect

unzip -q ~/Downloads/CTFApp.ipa \
    -d /tmp/ctf-inspect
```

Examine the application directory:

```bash
find /tmp/ctf-inspect/Payload/CTFApp.app \
    -maxdepth 2 -type f
```

### Inspect Info.plist

The `Info.plist` file contains important application metadata.

We can use `plistutil` to display its contents:

```bash
plistutil -p \
/tmp/ctf-inspect/Payload/CTFApp.app/Info.plist
```

Our inspection revealed:

```text
CFBundleIdentifier: com.iosctf.app
CFBundleExecutable: CTFApp
CFBundleShortVersionString: 1.0
MinimumOSVersion: 16.0
```

This tells us the application's bundle identifier, executable name, version, and minimum supported iOS version.

Our iPhone running iOS 16.3.1 meets the declared minimum requirement.

---

# 2. 📲 Install the IPA Using TrollStore

Because our iPhone is running iOS 16.3.1 with Dopamine and TrollStore installed, we can use TrollStore to install the IPA.

First, transfer the IPA to the device.

From Ubuntu:

```bash
scp ~/Downloads/CTFApp.ipa \
mobile@IPHONE_IP:/var/mobile/Downloads/
```

Replace `IPHONE_IP` with your iPhone's actual IP address.

### Locate the Files app Downloads directory

The directory `/var/mobile/Downloads/` is not necessarily the Downloads folder exposed through the iOS Files app.

On our device, we located the actual directory with:

```bash
find /var/mobile/Containers/Shared/AppGroup \
    -type d \
    -path '*/File Provider Storage/Downloads' \
    2>/dev/null
```

Our device returned:

```text
/var/mobile/Containers/Shared/AppGroup/FA20D03A-64D2-426F-96CD-2DC3888503D7/File Provider Storage/Downloads
```

The UUID is specific to the container on our device. Do not assume it will be identical on another iPhone.

Move the IPA into that directory:

```bash
mv /var/mobile/Downloads/CTFApp.ipa \
"/var/mobile/Containers/Shared/AppGroup/FA20D03A-64D2-426F-96CD-2DC3888503D7/File Provider Storage/Downloads/"
```

Verify:

```bash
ls -lah \
"/var/mobile/Containers/Shared/AppGroup/FA20D03A-64D2-426F-96CD-2DC3888503D7/File Provider Storage/Downloads/"
```

### Install through TrollStore

On the iPhone:

1. Open TrollStore.
2. Tap the `+` button.
3. Browse to Downloads.
4. Select `CTFApp.ipa`.
5. Tap Install.

Once installation finishes, the application should be available on the Home Screen.

Verify installation from Ubuntu using Frida:

```bash
frida-ps -Uai | grep -i CTF
```

We should see the application listed with its bundle identifier:

```text
com.iosctf.app
```

---

# 3. 🐧 Clone the iOSCTF Repository

Now let's prepare Ubuntu to host the companion server.

Clone the official repository:

```bash
git clone https://github.com/quixottte/iOSCTF.git
```

Enter the project directory:

```bash
cd iOSCTF
```

The companion server is located in its own directory:

```bash
cd server
```

At this point, we should be inside:

```text
iOSCTF/server/
```

---

# 4. 🐍 Create a Python Virtual Environment

Rather than installing the project's Python dependencies globally, we'll create an isolated virtual environment.

From inside the `server` directory:

```bash
python3 -m venv ServerEnvironment
```

This creates a virtual environment named `ServerEnvironment`.

### Activate the environment using Fish

Since we're using Fish shell, activate it with:

```fish
source ServerEnvironment/bin/activate.fish
```

Your shell prompt should now indicate that the virtual environment is active.

This keeps the iOSCTF server's Python dependencies separate from the rest of the Ubuntu system.

### Install the requirements

With the virtual environment activated:

```bash
pip install -r requirements.txt
```

This installs the Python packages required by the companion server.

If you open a new terminal later, remember to return to the server directory and activate the environment again:

```fish
cd ~/iOSCTF/server
source ServerEnvironment/bin/activate.fish
```

---

# 5. 🔌 Disconnect Mullvad VPN

One important detail we discovered while troubleshooting connectivity was that **Mullvad VPN needed to be disconnected**.

Our iPhone and Ubuntu workstation need to communicate directly over the local network.

A VPN configuration can interfere with local LAN traffic or route connections away from the expected network interface.

Before starting the lab:

1. Disconnect Mullvad VPN on Ubuntu.
2. Confirm Ubuntu can communicate with your local network.
3. Make sure the iPhone is connected to the same reachable Wi-Fi network.

You can verify your network interfaces with:

```bash
ip -br addr
```

And inspect your routing table with:

```bash
ip route
```

For this lab, we want the iPhone to reach the Ubuntu workstation using its local LAN address.

You can reconnect your VPN after finishing the lab.

---

# 6. 🌐 Determine Your Ubuntu LAN Address

The iPhone needs to communicate with the companion server over the local network.

Find your Ubuntu IP address:

```bash
ip -br addr
```

Alternatively:

```bash
hostname -I
```

In our lab, Ubuntu was assigned:

```text
192.168.1.216
```

Your address will probably be different.

**Important:** Use the LAN address assigned to the interface connected to the same network as your iPhone. Do not use `127.0.0.1`, because that address refers to the local device itself.

---

# 7. 🚀 Start the iOSCTF Companion Server

Make sure you're inside the `server` directory and that your Python virtual environment is activated.

Start the server:

```bash
python3 main.py
```

Our server started successfully and produced the following output:

```text
[CTF] INFO Using existing self-signed cert
[CTF] INFO iOSCTF Companion Server starting...
[CTF] INFO   HTTP  → http://192.168.1.216:8000   (N1, N4, N5, N6, N7)
[CTF] INFO   HTTPS → https://192.168.1.216:8443  (N2, N3)
[CTF] INFO   Set '192.168.1.216' as server IP in the CTF app.
[CTF] INFO Active challenge endpoints:
[CTF] INFO   ['HEAD', 'GET'] /openapi.json
[CTF] INFO   ['HEAD', 'GET'] /docs
[CTF] INFO   ['HEAD', 'GET'] /docs/oauth2-redirect
[CTF] INFO   ['GET'] /health
[CTF] INFO   ['POST'] /api/network/login
[CTF] INFO   ['GET'] /api/network/insecure-data
[CTF] INFO   ['GET'] /api/network/pinned-data
[CTF] INFO   ['POST'] /api/ws/challenge
[CTF] INFO   ['GET'] /api/auth/token
[CTF] INFO   ['POST'] /api/auth/verify
[CTF] INFO   ['GET'] /api/network/spki-pinned
[CTF] INFO   ['GET'] /api/oauth/authorize
[CTF] INFO   ['POST'] /api/oauth/token
[CTF] INFO   ['GET'] /redirect
[CTF] INFO   ['GET'] /.well-known/apple-app-site-association
```

The server exposes two services:

| Service | Address | Port |
|---|---|---:|
| HTTP | `http://192.168.1.216` | 8000 |
| HTTPS | `https://192.168.1.216` | 8443 |

The application uses these services for its network-based challenges.

### Available endpoints

The companion server provides endpoints supporting exercises involving:

- HTTP and HTTPS communications.
- WebSockets.
- JWT authentication.
- OAuth.
- Certificate validation and pinning.
- Universal links and redirects.

Keep the server running while testing the application.

---

# 8. 🔥 Configure Ubuntu UFW Firewall

This was an important troubleshooting step in our lab.

Initially, the companion server started successfully, but the iOS application timed out when attempting to test the connection.

The problem wasn't the application or the Python server.

**Ubuntu's UFW firewall was blocking incoming connections.**

We needed to allow the two ports used by the companion server.

Run:

```bash
ufw allow 8000/tcp
ufw allow 8443/tcp
```

Verify the rules:

```bash
ufw status numbered
```

You should see rules allowing TCP traffic on ports 8000 and 8443.

### Why these rules matter

- Port 8000 allows the iPhone to communicate with the HTTP challenge endpoints.
- Port 8443 allows the iPhone to communicate with the HTTPS challenge endpoints.

A service can be running correctly while a firewall prevents another device from reaching it.

This is an important distinction when troubleshooting network connectivity.

---

# 9. 🧪 Test the Companion Server

Before testing from the iPhone, verify that the server responds locally.

Open another terminal on Ubuntu while `main.py` is running:

```bash
curl -v http://127.0.0.1:8000/health
```

Then test using the LAN address:

```bash
curl -v http://192.168.1.216:8000/health
```

Replace the example address with your actual Ubuntu IP.

We can also inspect the listening ports:

```bash
ss -lntp | grep -E ':8000|:8443'
```

The server should be listening on an interface accessible from the local network, not just `127.0.0.1`.

### Test from the iPhone

Open Safari on the iPhone and navigate to:

```text
http://192.168.1.216:8000/health
```

You should receive a response from the companion server.

For HTTPS:

```text
https://192.168.1.216:8443/health
```

The HTTPS service uses a self-signed certificate, so Safari may display a certificate warning. That is expected for this lab.

If the HTTP connection times out, check:

- The Ubuntu IP address.
- Whether Mullvad is disconnected.
- Whether both devices are on the same reachable network.
- Whether UFW allows the required ports.
- Whether the server is listening on the LAN interface.

---

# 10. 📱 Connect the iOSCTF Application

With the companion server running and the firewall configured, open iOSCTF on the iPhone.

Enter your Ubuntu LAN address in the application's server IP setting.

For our lab:

```text
192.168.1.216
```

Do not include the HTTP or HTTPS scheme unless the application specifically requests it.

Use the application's connection test.

Once the connection succeeds, the iOSCTF application should be able to communicate with the Ubuntu companion server.

---

# 11. 🔍 Verify the Lab Is Operational

At this point, we have:

- Downloaded the official iOSCTF IPA from GitHub Releases.
- Inspected the application bundle and `Info.plist`.
- Installed the application using TrollStore.
- Cloned the official GitHub repository.
- Created a Python virtual environment.
- Activated the environment using Fish.
- Installed the server requirements.
- Disconnected Mullvad VPN to restore local network connectivity.
- Started the companion server.
- Opened the required UFW ports.
- Verified connectivity between Ubuntu and the iPhone.
- Configured the application's server address.

Our lab is now ready for mobile application security testing.

We can use Frida, SSH, Python, Burp Suite, and other Linux security tools to investigate the individual challenges.

---

# 🛡️ Responsible Use

iOSCTF is an intentionally vulnerable training application. Perform these exercises only against the lab application, companion server, and devices you own or have explicit authorization to test.

The techniques demonstrated here are useful for understanding mobile application security, reverse engineering, digital forensics, and secure software development.

**The goal isn't simply to find vulnerabilities. It's to understand why they exist, how to reproduce them, and how developers can prevent them.**

---

## 🐧 Fresh Forensics

*Linux gives us the tools. Forensics gives us the evidence. Curiosity drives the investigation.*
