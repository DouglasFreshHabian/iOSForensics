📱 Mobile Security Framework (MobSF) + Jailbroken iPhone on Ubuntu

A step-by-step guide to configuring Mobile Security Framework (MobSF) on Ubuntu Linux and connecting a jailbroken iPhone for iOS mobile application security testing and dynamic analysis.

This walkthrough covers:

🐧 Ubuntu Linux setup
🐳 Docker installation and MobSF deployment
📱 Jailbroken iPhone configuration
🔐 SSH connectivity between Ubuntu and iPhone
🧪 Frida Server installation and verification
🔌 Connecting MobSF to the physical iPhone
🌐 Accessing the MobSF web interface
🔍 Connectivity verification
🛠️ Troubleshooting common problems
📋 1. Environment and Requirements

This guide uses the following working configuration.

Component	Configuration
Host OS	Ubuntu Linux
Container Runtime	Docker
Security Framework	MobSF
MobSF Version	4.6.9
Docker Image	opensecurity/mobile-security-framework-mobsf:latest
Target Device	Jailbroken iPhone
iPhone IP	192.168.1.234
SSH Port	22
SSH Username	root
Frida Server	17.23.3
MobSF Web Port	8000
iOS Analyzer Port	1337
Network Requirements

Both Ubuntu and the iPhone must be connected to the same local network.

Example network configuration:

text
                  Local Network
                       |
          +------------+------------+
          |                         |
     Ubuntu Linux               Jailbroken iPhone
     192.168.1.X                192.168.1.234
          |                         |
       Docker                    OpenSSH
          |                         |
       MobSF <-------------------- SSH
          |
     Web Interface
     localhost:8000


Make sure you know your iPhone's current IP address before proceeding.

On the iPhone, you can find it under:

Settings → Wi-Fi → Connected Network → IP Address

🐧 2. Prepare Ubuntu

Update the Ubuntu package repositories:

bash
sudo apt update
sudo apt upgrade -y


Install some useful networking utilities:

bash
sudo apt install -y \
    curl \
    wget \
    git \
    net-tools \
    iputils-ping \
    openssh-client \
    netcat-openbsd


Verify your Ubuntu IP address:

bash
ip addr


Alternatively:

bash
hostname -I


Identify the IP address associated with your wireless or Ethernet interface.

🐳 3. Install and Verify Docker

If Docker is already installed, skip to the verification commands.

Check the Docker version:

bash
docker --version


Check that Docker is running:

bash
sudo systemctl status docker


If Docker is not installed, follow the official Docker installation instructions:

https://docs.docker.com/engine/install/ubuntu/

Verify Docker functionality:

bash
sudo docker run hello-world


If you want to run Docker without sudo, add your account to the Docker group:

bash
sudo usermod -aG docker $USER


Log out and back in for the group change to take effect.

⚠️ Security note: Membership in the Docker group effectively grants root-level privileges on the host.

📦 4. Download the MobSF Docker Image

Pull the official MobSF Docker image:

bash
docker pull opensecurity/mobile-security-framework-mobsf:latest


Verify that the image downloaded successfully:

bash
docker images


Expected output will look similar to:

text
IMAGE                                                 ID
opensecurity/mobile-security-framework-mobsf:latest   815bb96de3c7


The image is several hundred megabytes compressed and can consume multiple gigabytes after extraction.

📱 5. Prepare the Jailbroken iPhone

MobSF requires SSH connectivity to communicate with the physical iOS device.

On your jailbroken iPhone, make sure OpenSSH is installed.

Depending on your jailbreak package manager, install the OpenSSH package through:

Sileo
Zebra
Cydia

Package names and installation procedures may vary depending on the jailbreak.

Verify SSH is running

From Ubuntu, connect to the iPhone:

bash
ssh root@192.168.1.234


Replace the IP address with your iPhone's actual IP address.

Enter the root password when prompted.

If successful, you should receive an SSH shell on your iPhone.

Example:

text
root@iPhone:~#


Exit the SSH session:

bash
exit

🔐 Security recommendation

Change the default root password if it is still configured:

bash
passwd


Use a strong password and avoid exposing SSH to untrusted networks.

🧪 6. Install and Verify Frida Server

Frida is used for dynamic instrumentation and runtime analysis of iOS applications.

A compatible Frida Server must be installed and running on the jailbroken iPhone.

Check the installed Frida version

SSH into the iPhone:

bash
ssh root@192.168.1.234


Run:

bash
frida-server --version


Our working configuration returned:

text
17.23.3

Verify that Frida Server is running

Run:

bash
ps aux | grep frida-server


You should see a Frida Server process.

If Frida Server is not running, start it using the appropriate procedure for your jailbreak and installation.

Important: Frida Server must remain running while performing dynamic analysis.

Frida compatibility

Make sure the Frida Server version is compatible with the Frida tooling bundled with or used by your MobSF environment.

Version mismatches can prevent successful instrumentation.

🔌 7. Verify iPhone Connectivity from Ubuntu

Before configuring MobSF, verify that Ubuntu can reach the iPhone over SSH.

Run:

bash
nc -vz 192.168.1.234 22


Expected output:

text
Connection to 192.168.1.234 22 port [tcp/ssh] succeeded!


You can also test using Python:

bash
python3 -c "
import socket

s = socket.create_connection(('192.168.1.234', 22), 5)
print('SSH reachable')
s.close()
"


Expected output:

text
SSH reachable


At this point, Ubuntu can communicate with the iPhone over SSH.

🐳 8. Start MobSF with iOS Analyzer Configuration

This is the most important configuration step.

MobSF needs to know the IP address and SSH credentials of the physical iPhone.

Run the following Docker command:

bash
docker run -it --rm \
    -p 8000:8000 \
    -p 1337:1337 \
    -e MOBSF_IOS_ANALYZER_IDENTIFIERS=192.168.1.234:22 \
    -e MOBSF_IOS_SSH_USER=root \
    -e MOBSF_IOS_SSH_PASSWORD='YOUR_IPHONE_ROOT_PASSWORD' \
    opensecurity/mobile-security-framework-mobsf:latest


Replace:

text
YOUR_IPHONE_ROOT_PASSWORD


with the actual root password configured on your iPhone.

🔍 Understanding the Docker parameters
Parameter	Description
-it	Interactive terminal
--rm	Remove container when stopped
-p 8000:8000	Expose MobSF web interface
-p 1337:1337	Expose iOS analyzer port
MOBSF_IOS_ANALYZER_IDENTIFIERS	iPhone IP and SSH port
MOBSF_IOS_SSH_USER	SSH username
MOBSF_IOS_SSH_PASSWORD	SSH password
opensecurity/mobile-security-framework-mobsf:latest	MobSF Docker image
⚠️ Important: Docker command formatting

Every line must end with a backslash (\) except the final line.

For example, this is incorrect:

bash
-e MOBSF_IOS_SSH_USER="root" MOBSF_IOS_SSH_PASSWORD="password"


Docker interprets the second variable as an image argument.

Instead, use separate environment variable arguments:

bash
-e MOBSF_IOS_SSH_USER=root \
-e MOBSF_IOS_SSH_PASSWORD='password' \


Security note: Passing passwords through command-line environment variables can expose them through process inspection or container metadata. For a more secure setup, use a protected environment file and restrict its permissions.

🌐 9. Access the MobSF Web Interface

Once the Docker container starts successfully, open your browser on Ubuntu.

Navigate to:

text
http://localhost:8000


You should see the MobSF web interface.

If accessing MobSF from another machine on your local network, use:

text
http://YOUR_UBUNTU_IP:8000


For example:

text
http://192.168.1.100:8000

Default credentials

The startup logs may display:

text
Username: mobsf
Password: mobsf


Change default credentials where supported and avoid exposing the dashboard to untrusted networks.

🔍 10. Verify MobSF Is Running

Open another Ubuntu terminal.

List running Docker containers:

bash
docker ps


Our working container returned:

text
CONTAINER ID   IMAGE
f1f9e27f529f   opensecurity/mobile-security-framework-mobsf:latest


The status showed:

text
Up 9 minutes (healthy)

Verify port mappings

The container should expose:

text
0.0.0.0:1337->1337/tcp
0.0.0.0:8000->8000/tcp


Port descriptions:

Port	Purpose
8000	MobSF web interface
1337	iOS analyzer functionality
Check container logs

Get the container ID:

bash
docker ps


View the logs:

bash
docker logs CONTAINER_ID


For example:

bash
docker logs f1f9e27f529f


A successful startup should include output similar to:

text
Mobile Security Framework v4.6.9

REST API Key: [REDACTED]

Default Credentials: mobsf/mobsf

OS Environment: Linux (debian 12 bookworm)

MobSF Basic Environment Check

No changes detected

No updates available.


The Docker container should also report:

text
Up (healthy)

🧪 11. Verify Connectivity from Inside Docker

This is an important troubleshooting step.

Even if Ubuntu can connect to the iPhone, we need to verify that the Docker container can also reach it.

Start a temporary shell inside the MobSF image:

bash
docker run --rm -it \
    --entrypoint /bin/sh \
    opensecurity/mobile-security-framework-mobsf:latest


Inside the container, execute:

bash
python3 -c "
import socket

s = socket.create_connection(('192.168.1.234', 22), 5)
print('SSH reachable')
s.close()
"


Expected result:

text
SSH reachable


This confirms that the Docker container can establish a TCP connection to the iPhone's SSH service.

Exit the temporary container:

bash
exit


Note: This verifies TCP connectivity, not successful SSH authentication or Frida functionality.

📱 12. Configure the iPhone Proxy (Optional)

If you intend to inspect application network traffic through MobSF, you may need to configure the iPhone's Wi-Fi proxy.

On your iPhone:

Open Settings.
Select Wi-Fi.
Tap the information icon next to your connected network.
Scroll to Configure Proxy.
Select Manual.
Enter your Ubuntu machine's LAN IP address.
Set the port to 1337.
Save the configuration.

Example:

text
Server: 192.168.1.100
Port:   1337


Important: Proxy configuration is separate from SSH connectivity and Frida. Port 1337 should only be configured as a device proxy if your MobSF version and analyzer workflow explicitly require it. Do not assume that the iOS analyzer listener is automatically a general-purpose HTTP/HTTPS proxy.

For HTTPS traffic inspection, you may also need to configure the appropriate CA certificate and trust settings.

🛠️ 13. Troubleshooting
Problem 1: Docker returns invalid reference format

Example:

text
docker: invalid reference format:
repository name must be lowercase


Cause:

A missing backslash at the end of a Docker command line.

Solution:

Make sure every line except the final image name ends with \.

Correct:

bash
-e MOBSF_IOS_SSH_USER=root \
-e MOBSF_IOS_SSH_PASSWORD='YOUR_PASSWORD' \
opensecurity/mobile-security-framework-mobsf:latest

Problem 2: SSH connection refused

Example:

text
ssh: connect to host 192.168.1.234 port 22: Connection refused


Possible causes:

OpenSSH is not installed.
SSH service is not running.
Incorrect iPhone IP address.
SSH is listening on a different port.

Troubleshooting:

On the iPhone, verify the SSH service.

From Ubuntu:

bash
nc -vz 192.168.1.234 22


If the connection is refused, check OpenSSH installation and service status on the iPhone.

Problem 3: SSH connection timed out

Example:

text
Connection timed out


Possible causes:

Ubuntu and iPhone are on different networks.
Incorrect IP address.
Firewall restrictions.
Wi-Fi client isolation.
VPN or routing configuration.

Troubleshooting:

Check connectivity:

bash
ping 192.168.1.234


Then:

bash
nc -vz 192.168.1.234 22


Remember that a failed ping does not necessarily mean SSH is unavailable because ICMP traffic may be blocked.

Problem 4: Ubuntu can SSH, but Docker cannot

Cause:

Docker networking may be preventing the container from reaching the local network device.

Troubleshooting:

Start a temporary container:

bash
docker run --rm -it \
    --entrypoint /bin/sh \
    opensecurity/mobile-security-framework-mobsf:latest


Test:

bash
python3 -c "
import socket
s = socket.create_connection(('192.168.1.234',22),5)
print('SSH reachable')
s.close()
"


If the test fails, investigate Docker bridge networking, host firewall rules, and routing.

Do not change to host networking automatically; first identify the specific connectivity problem.

Problem 5: MobSF dashboard does not load

Check running containers:

bash
docker ps


Check port mappings:

bash
docker port CONTAINER_ID


Check logs:

bash
docker logs CONTAINER_ID


Check whether Ubuntu is listening on port 8000:

bash
sudo ss -lntp | grep 8000


Then open:

text
http://localhost:8000

Problem 6: Frida Server is not detected

Check the iPhone:

bash
frida-server --version


Check whether the process is running:

bash
ps aux | grep frida-server


Make sure:

Frida Server is actually running.
The iPhone is jailbroken correctly.
The Frida Server architecture is compatible with the device.
The Frida tooling and server versions are compatible.
MobSF can authenticate to the device over SSH.

A successful SSH connection does not guarantee successful Frida instrumentation.

Problem 7: iPhone does not appear in MobSF

Check the following:

Is the iPhone's IP address correct?
Is SSH running on port 22?
Can Ubuntu authenticate over SSH?
Can Docker reach the iPhone?
Is Frida Server running?
Is the MobSF container healthy?
Are the iOS analyzer environment variables correctly configured?

Inspect MobSF logs:

bash
docker logs CONTAINER_ID


If necessary, restart MobSF after correcting the configuration.

🔄 14. Stopping and Restarting MobSF

If you started MobSF with:

bash
docker run -it --rm ...


Press:

text
CTRL+C


This stops the container and removes it because of --rm.

To start it again, execute the Docker command from Section 8.

List containers
bash
docker ps -a

List Docker images
bash
docker images

Remove the MobSF image (optional)

Only do this if you want to remove the downloaded image:

bash
docker rmi opensecurity/mobile-security-framework-mobsf:latest

✅ 15. Final Verification Checklist

Before performing iOS application security testing, verify the following:

Ubuntu is updated.
Docker is installed and running.
MobSF Docker image is downloaded.
Jailbroken iPhone is connected to the same network.
OpenSSH is installed on the iPhone.
SSH authentication works from Ubuntu.
Frida Server is installed.
Frida Server is running.
Frida versions are compatible.
Docker can connect to iPhone SSH port 22.
MobSF environment variables are configured.
MobSF container reports healthy.
MobSF web interface loads at http://localhost:8000.
🎯 16. Final Working Configuration

This is the configuration used successfully in my environment.

Docker Image
text
opensecurity/mobile-security-framework-mobsf:latest

MobSF Version
text
4.6.9

iPhone Configuration
text
IP Address: 192.168.1.234
SSH Port:   22
SSH User:   root
Frida:      17.23.3

MobSF Configuration
text
MOBSF_IOS_ANALYZER_IDENTIFIERS=192.168.1.234:22
MOBSF_IOS_SSH_USER=root
MOBSF_IOS_SSH_PASSWORD=<YOUR_PASSWORD>

Web Interface
text
http://localhost:8000

Docker Ports
text
8000 = MobSF Web Interface
1337 = iOS Analyzer

📚 References
MobSF GitHub: https://github.com/MobSF/Mobile-Security-Framework-MobSF
MobSF Documentation: https://mobsf.github.io/docs/
Docker Documentation: https://docs.docker.com/
Frida Documentation: https://frida.re/docs/home/
🏁 Conclusion

With Ubuntu, Docker, MobSF, SSH, and Frida configured correctly, you have the foundation for performing iOS mobile application security assessments against a physical jailbroken iPhone.

This setup provides a local environment for static analysis, dynamic analysis, runtime instrumentation, and mobile application security testing.

Happy Hunting! 🔬📱🐧
