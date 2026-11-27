# 📱 Mobile Security Framework (MobSF) with a Jailbroken iPhone on Ubuntu

A practical walkthrough for deploying **Mobile Security Framework (MobSF)** on Ubuntu Linux with Docker and connecting it to a physical, jailbroken iPhone for iOS application security testing and dynamic analysis.

This setup combines MobSF, SSH, and Frida to provide a local environment for examining iOS applications.

> ⚠️ **Authorized testing only:** Use this workflow only with devices and applications you own or have explicit permission to assess. Jailbreaking changes the device's security posture. Keep SSH and the MobSF dashboard restricted to trusted networks.

## 📋 Table of Contents

- [Environment and Requirements](#-environment-and-requirements)
- [Network Layout](#-network-layout)
- [Prepare Ubuntu](#-prepare-ubuntu)
- [Install and Verify Docker](#-install-and-verify-docker)
- [Download the MobSF Image](#-download-the-mobsf-docker-image)
- [Prepare the Jailbroken iPhone](#-prepare-the-jailbroken-iphone)
- [Install and Verify Frida Server](#-install-and-verify-frida-server)
- [Verify iPhone Connectivity](#-verify-iphone-connectivity-from-ubuntu)
- [Start MobSF](#-start-mobsf-with-ios-analyzer-configuration)
- [Access the MobSF Web Interface](#-access-the-mobsf-web-interface)
- [Verify the Container](#-verify-mobsf-is-running)
- [Test Connectivity from Docker](#-verify-connectivity-from-inside-docker)
- [Optional iPhone Proxy Configuration](#-configure-the-iphone-proxy-optional)
- [Troubleshooting](#-troubleshooting)
- [Stop and Restart MobSF](#-stopping-and-restarting-mobsf)
- [Final Verification Checklist](#-final-verification-checklist)
- [Working Configuration](#-final-working-configuration)
- [References](#-references)

## 🧰 Environment and Requirements

The following is the working configuration documented in this walkthrough.

| Component | Configuration |
|---|---|
| Host OS | Ubuntu Linux |
| Container runtime | Docker |
| Security framework | MobSF |
| MobSF version observed | 4.6.9 |
| Docker image | `opensecurity/mobile-security-framework-mobsf:latest` |
| Target device | Jailbroken iPhone |
| Example iPhone IP | `192.168.1.234` |
| SSH port | `22` |
| SSH username | `root` |
| Frida Server | `17.23.3` |
| MobSF web port | `8000` |
| iOS analyzer port | `1337` |

Versions and interfaces can change. Confirm compatibility with the current MobSF, Frida, jailbreak, and iOS documentation before reproducing the setup.

## 🌐 Network Layout

Ubuntu and the iPhone must be able to communicate over the local network. In this example, the iPhone uses `192.168.1.234`; replace that address with the current address assigned to your device.

```text
                       Local Network
                            |
                 +----------+----------+
                 |                     |
           Ubuntu Linux          Jailbroken iPhone
           192.168.1.X             192.168.1.234
                 |                     |
               Docker                OpenSSH
                 |                     |
                MobSF <------------- SSH
                 |
             Web Interface
             localhost:8000
```

Find the iPhone's current IP address under:

**Settings → Wi-Fi → tap the information icon beside the connected network → IP Address**

## 🐧 Prepare Ubuntu

Update the package repositories and installed packages:

```bash
sudo apt update
sudo apt upgrade -y
```

Install useful networking utilities:

```bash
sudo apt install -y \
    curl \
    wget \
    git \
    net-tools \
    iputils-ping \
    openssh-client \
    netcat-openbsd
```

Check the Ubuntu network interfaces:

```bash
ip addr
```

Or display assigned IP addresses:

```bash
hostname -I
```

Identify the address associated with the interface connected to the same network as the iPhone.

## 🐳 Install and Verify Docker

If Docker is already installed, skip to the verification commands.

Check the installed version:

```bash
docker --version
```

Check whether the Docker service is running:

```bash
sudo systemctl status docker
```

If Docker is not installed, follow the official [Docker Engine installation instructions for Ubuntu](https://docs.docker.com/engine/install/ubuntu/).

Test Docker:

```bash
sudo docker run hello-world
```

### Run Docker without `sudo` (optional)

You can add your account to the Docker group:

```bash
sudo usermod -aG docker "$USER"
```

Log out and back in for the group membership change to take effect.

> ⚠️ **Security note:** Membership in the `docker` group effectively grants root-level privileges on the host. Only add trusted accounts.

## 📦 Download the MobSF Docker Image

Pull the MobSF image:

```bash
docker pull opensecurity/mobile-security-framework-mobsf:latest
```

Verify that it is available locally:

```bash
docker images
```

The image may occupy several hundred megabytes when compressed and multiple gigabytes after extraction.

## 📱 Prepare the Jailbroken iPhone

MobSF needs SSH connectivity to communicate with the physical iOS device.

On the jailbroken iPhone, install **OpenSSH** using the package manager available for your jailbreak, such as:

- Sileo
- Zebra
- Cydia

Package names and installation steps may vary by jailbreak.

### Verify SSH access

From Ubuntu, connect to the iPhone:

```bash
ssh root@192.168.1.234
```

Replace the example IP address with the iPhone's actual address. Enter the root password when prompted.

A successful connection should provide a shell on the iPhone, for example:

```text
root@iPhone:~#
```

Exit the SSH session:

```bash
exit
```

### 🔐 Change the default root password

If the root account still uses a default or known password, change it:

```bash
passwd
```

Use a strong, unique password. Do not expose it in livestreams, screenshots, shell history, or public repositories. Keep SSH on a trusted network and do not forward port 22 from your router to the public internet.

## 🧪 Install and Verify Frida Server

Frida provides dynamic instrumentation capabilities for inspecting application behavior at runtime.

A compatible Frida Server must be installed and running on the jailbroken iPhone.

### Check the installed Frida version

SSH into the iPhone:

```bash
ssh root@192.168.1.234
```

Then run:

```bash
frida-server --version
```

The working configuration used in this walkthrough returned:

```text
17.23.3
```

### Verify that Frida Server is running

Run:

```bash
ps aux | grep '[f]rida-server'
```

You should see the Frida Server process. If it is not running, start it using the procedure appropriate for your jailbreak and Frida installation.

Frida Server must remain running while performing dynamic analysis.

> **Compatibility note:** Ensure that the Frida Server version on the iPhone is compatible with the Frida tooling used by MobSF. Version mismatches can prevent instrumentation.

## 🔌 Verify iPhone Connectivity from Ubuntu

Before configuring MobSF, confirm that Ubuntu can reach the iPhone's SSH service.

Test TCP connectivity to port 22:

```bash
nc -vz 192.168.1.234 22
```

Expected output resembles:

```text
Connection to 192.168.1.234 22 port [tcp/ssh] succeeded!
```

You can also test with Python:

```bash
python3 -c "
import socket

s = socket.create_connection(('192.168.1.234', 22), 5)
print('SSH reachable')
s.close()
"
```

Expected output:

```text
SSH reachable
```

This confirms that Ubuntu can establish a TCP connection to the iPhone's SSH port. It does not, by itself, verify SSH authentication or Frida functionality.

## 🐳 Start MobSF with iOS Analyzer Configuration

MobSF needs the iPhone's address and SSH credentials to connect to the physical device.

Run the container with the iOS analyzer environment variables:

```bash
docker run -it --rm \
    -p 8000:8000 \
    -p 1337:1337 \
    -e MOBSF_IOS_ANALYZER_IDENTIFIERS=192.168.1.234:22 \
    -e MOBSF_IOS_SSH_USER=root \
    -e MOBSF_IOS_SSH_PASSWORD='YOUR_IPHONE_ROOT_PASSWORD' \
    opensecurity/mobile-security-framework-mobsf:latest
```

Replace:

```text
YOUR_IPHONE_ROOT_PASSWORD
```

with the root password configured on your iPhone. Replace the example IP address if necessary.

### Docker parameter reference

| Parameter | Description |
|---|---|
| `-it` | Run interactively with a terminal |
| `--rm` | Remove the container when it stops |
| `-p 8000:8000` | Publish the MobSF web interface port |
| `-p 1337:1337` | Publish the iOS analyzer port |
| `MOBSF_IOS_ANALYZER_IDENTIFIERS` | iPhone address and SSH port |
| `MOBSF_IOS_SSH_USER` | SSH username |
| `MOBSF_IOS_SSH_PASSWORD` | SSH password |
| `opensecurity/mobile-security-framework-mobsf:latest` | MobSF Docker image |

### ⚠️ Docker command formatting

Every continued line must end with a backslash (`\`), except the final line.

Incorrect formatting can cause Docker to interpret an environment variable as an image argument.

Use separate `-e` arguments:

```bash
-e MOBSF_IOS_SSH_USER=root \
-e MOBSF_IOS_SSH_PASSWORD='YOUR_PASSWORD' \
```

> 🔐 **Credential handling:** Passing a password directly in a command can expose it through shell history, process inspection, or container metadata. For a more secure deployment, use a protected environment file and restrict its permissions. Do not commit credentials or environment files containing secrets to Git.

## 🌐 Access the MobSF Web Interface

Once the container starts, open a browser on Ubuntu and navigate to:

```text
http://localhost:8000
```

To access MobSF from another machine on the local network, use the Ubuntu host's LAN address:

```text
http://YOUR_UBUNTU_IP:8000
```

For example:

```text
http://192.168.1.100:8000
```

### Default credentials

The startup output may display default credentials similar to:

```text
Username: mobsf
Password: mobsf
```

Change the default credentials where supported. Keep the dashboard restricted to trusted networks; do not expose it directly to the public internet.

## 🔍 Verify MobSF Is Running

Open another Ubuntu terminal and list running containers:

```bash
docker ps
```

The running container should show the MobSF image. In the working setup, the container reported a healthy status, similar to:

```text
Up 9 minutes (healthy)
```

### Verify port mappings

The container should publish the configured ports. Example output:

```text
0.0.0.0:1337->1337/tcp
0.0.0.0:8000->8000/tcp
```

| Port | Purpose |
|---|---|
| `8000` | MobSF web interface |
| `1337` | iOS analyzer functionality |

### Inspect container logs

Get the container ID:

```bash
docker ps
```

Then inspect its logs:

```bash
docker logs CONTAINER_ID
```

For example:

```bash
docker logs f1f9e27f529f
```

A successful startup may include output similar to:

```text
Mobile Security Framework v4.6.9

REST API Key: [REDACTED]

Default Credentials: mobsf/mobsf

OS Environment: Linux (debian 12 bookworm)

MobSF Basic Environment Check

No changes detected

No updates available.
```

Do not publish API keys or other secrets shown in container logs.

## 🧪 Verify Connectivity from Inside Docker

Ubuntu may be able to reach the iPhone while the MobSF container cannot. Test from inside a temporary container to distinguish host connectivity from container networking.

Start a temporary shell:

```bash
docker run --rm -it \
    --entrypoint /bin/sh \
    opensecurity/mobile-security-framework-mobsf:latest
```

Inside the container, test the iPhone's SSH port:

```bash
python3 -c "
import socket

s = socket.create_connection(('192.168.1.234', 22), 5)
print('SSH reachable')
s.close()
"
```

Expected output:

```text
SSH reachable
```

Exit the temporary container:

```bash
exit
```

> **Important:** This test verifies TCP connectivity only. It does not prove that SSH authentication succeeds or that MobSF can communicate with Frida.

## 📱 Configure the iPhone Proxy (Optional)

If your intended MobSF workflow requires the iPhone to send traffic through a proxy, configure the Wi-Fi proxy settings on the device as directed by the documentation for that specific MobSF version and feature.

On the iPhone:

1. Open **Settings**.
2. Select **Wi-Fi**.
3. Tap the information icon beside the connected network.
4. Scroll to **Configure Proxy**.
5. Select **Manual**.
6. Enter the Ubuntu machine's LAN IP address.
7. Enter the proxy port specified by the MobSF workflow.
8. Save the configuration.

Example values from the original setup notes:

```text
Server: 192.168.1.100
Port:   1337
```

> ⚠️ **Do not assume port 1337 is a general-purpose HTTP/HTTPS proxy.** In this setup, it is identified as the iOS analyzer port. Configure it as the iPhone's Wi-Fi proxy only if the MobSF version and specific analyzer workflow explicitly require that. The iOS analyzer listener and an HTTP/HTTPS interception proxy are not automatically interchangeable.

For HTTPS traffic inspection, the workflow may also require installing and trusting an appropriate CA certificate. Only install certificates you control and understand.

## 🛠️ Troubleshooting

### Problem 1: Docker returns `invalid reference format`

Example:

```text
docker: invalid reference format:
repository name must be lowercase
```

**Likely cause:** A missing backslash at the end of a continued Docker command line.

Make sure every line except the final image name ends with `\`:

```bash
-e MOBSF_IOS_SSH_USER=root \
-e MOBSF_IOS_SSH_PASSWORD='YOUR_PASSWORD' \
opensecurity/mobile-security-framework-mobsf:latest
```

### Problem 2: SSH connection refused

Example:

```text
ssh: connect to host 192.168.1.234 port 22: Connection refused
```

Possible causes:

- OpenSSH is not installed.
- The SSH service is not running.
- The iPhone IP address is incorrect.
- SSH is listening on a different port.

Test from Ubuntu:

```bash
nc -vz 192.168.1.234 22
```

If the connection is refused, verify OpenSSH installation and service status on the iPhone.

### Problem 3: SSH connection timed out

Example:

```text
Connection timed out
```

Possible causes:

- Ubuntu and the iPhone are on different networks.
- The iPhone IP address is incorrect or has changed.
- Firewall rules are blocking traffic.
- Wi-Fi client isolation is enabled.
- VPN or routing configuration is interfering.

Check basic connectivity:

```bash
ping 192.168.1.234
```

Then test the SSH port:

```bash
nc -vz 192.168.1.234 22
```

A failed ping does not necessarily mean SSH is unavailable; ICMP traffic may be blocked while TCP connections are permitted.

### Problem 4: Ubuntu can SSH, but Docker cannot

**Likely cause:** Docker networking, host firewall rules, or routing is preventing the container from reaching the iPhone.

Start a temporary container:

```bash
docker run --rm -it \
    --entrypoint /bin/sh \
    opensecurity/mobile-security-framework-mobsf:latest
```

Test connectivity inside it:

```bash
python3 -c "
import socket

s = socket.create_connection(('192.168.1.234', 22), 5)
print('SSH reachable')
s.close()
"
```

If the test fails, investigate Docker bridge networking, host firewall rules, and routing.

Do not switch to host networking automatically. First identify the specific connectivity problem and understand the security implications of any networking change.

### Problem 5: MobSF dashboard does not load

Check running containers:

```bash
docker ps
```

Check published ports:

```bash
docker port CONTAINER_ID
```

Inspect logs:

```bash
docker logs CONTAINER_ID
```

Check whether Ubuntu is listening on port 8000:

```bash
sudo ss -lntp | grep 8000
```

Then open:

```text
http://localhost:8000
```

### Problem 6: Frida Server is not detected

On the iPhone, check the Frida Server version:

```bash
frida-server --version
```

Check whether the process is running:

```bash
ps aux | grep '[f]rida-server'
```

Verify that:

- Frida Server is running.
- The iPhone jailbreak is active.
- The Frida Server build is compatible with the device.
- The Frida client and server versions are compatible.
- MobSF can authenticate to the device over SSH.

A successful SSH connection does not guarantee successful Frida instrumentation.

### Problem 7: iPhone does not appear in MobSF

Check each part of the connection:

- Is the iPhone's IP address correct?
- Is SSH running on port 22?
- Can Ubuntu authenticate over SSH?
- Can the Docker container reach the iPhone?
- Is Frida Server running?
- Is the MobSF container healthy?
- Are the iOS analyzer environment variables configured correctly?

Inspect MobSF logs:

```bash
docker logs CONTAINER_ID
```

After correcting the configuration, restart MobSF if necessary.

## 🔄 Stopping and Restarting MobSF

If MobSF was started with:

```bash
docker run -it --rm ...
```

Press:

```text
CTRL+C
```

This stops the container. Because `--rm` was specified, Docker removes the container after it stops.

Run the Docker command from the MobSF setup section to start it again.

### List containers

```bash
docker ps -a
```

### List downloaded images

```bash
docker images
```

### Remove the MobSF image (optional)

Only do this if you intentionally want to remove the downloaded image:

```bash
docker rmi opensecurity/mobile-security-framework-mobsf:latest
```

## ✅ Final Verification Checklist

Before performing iOS application security testing, verify the following:

- [ ] Ubuntu is updated.
- [ ] Docker is installed and running.
- [ ] The MobSF Docker image is downloaded.
- [ ] The jailbroken iPhone is connected to the same reachable network.
- [ ] OpenSSH is installed on the iPhone.
- [ ] SSH authentication works from Ubuntu.
- [ ] Frida Server is installed.
- [ ] Frida Server is running.
- [ ] Frida client and server versions are compatible.
- [ ] Docker can connect to the iPhone's SSH port 22.
- [ ] MobSF environment variables are configured.
- [ ] The MobSF container reports a healthy status.
- [ ] The MobSF web interface loads at `http://localhost:8000`.

## 🎯 Final Working Configuration

The following values document the working environment described in the original walkthrough. Replace device-specific values with those from your own lab.

### Docker image

```text
opensecurity/mobile-security-framework-mobsf:latest
```

### MobSF version

```text
4.6.9
```

### iPhone configuration

```text
IP Address: 192.168.1.234
SSH Port:   22
SSH User:   root
Frida:      17.23.3
```

### MobSF environment

```text
MOBSF_IOS_ANALYZER_IDENTIFIERS=192.168.1.234:22
MOBSF_IOS_SSH_USER=root
MOBSF_IOS_SSH_PASSWORD=<YOUR_PASSWORD>
```

### Web interface

```text
http://localhost:8000
```

### Docker ports

```text
8000 = MobSF Web Interface
1337 = iOS Analyzer
```

## 📚 References

- [MobSF GitHub repository](https://github.com/MobSF/Mobile-Security-Framework-MobSF)
- [MobSF documentation](https://mobsf.github.io/docs/)
- [Docker documentation](https://docs.docker.com/)
- [Frida documentation](https://frida.re/docs/home/)

## 🏁 Conclusion

With Ubuntu, Docker, MobSF, SSH, and Frida configured correctly, you have the foundation for performing iOS mobile application security assessments against a physical, jailbroken iPhone.

This environment brings together static analysis, dynamic analysis, runtime instrumentation, and mobile application security testing in a local lab.

**Happy Hunting!** 🔬📱🐧
