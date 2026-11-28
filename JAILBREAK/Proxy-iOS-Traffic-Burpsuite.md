# 🕵️ iOSCTF — Configuring Burp Suite on Ubuntu to Intercept iPhone Traffic

## 📱 Introduction

Now that we have iOSCTF installed on our jailbroken iPhone and the companion server running on Ubuntu, it's time to introduce another important tool into our mobile application security lab: **Burp Suite**.

Burp Suite is an interception proxy that allows us to inspect, capture, modify, and replay HTTP and HTTPS requests between an application and its server.

In this walkthrough, we'll configure Burp Suite on Ubuntu and route network traffic from our physical iPhone through it.

We'll cover:

- Configuring Burp Suite's proxy listener.
- Binding the listener to the Ubuntu network interface.
- Configuring Ubuntu's UFW firewall.
- Setting up a manual Wi-Fi proxy on the iPhone.
- Exporting and installing Burp's CA certificate.
- Enabling certificate trust on iOS.
- Testing the connection using iOSCTF.
- Viewing captured requests in Burp's HTTP history.
- Understanding TLS errors and certificate pinning.

### 🧰 Lab Environment

| Component | Configuration |
|---|---|
| Workstation | Ubuntu Linux |
| Mobile device | iPhone 13 Pro Max |
| iOS version | 16.3.1 |
| Jailbreak | Dopamine |
| Application | iOSCTF |
| Proxy | Burp Suite |
| Proxy port | TCP 8080 |
| Ubuntu LAN IP | `192.168.1.216` |
| HTTP companion server | TCP 8000 |
| HTTPS companion server | TCP 8443 |
| Firewall | UFW |

Your Ubuntu IP address may be different. Substitute your actual LAN address wherever necessary.

---

# 1. 🐧 Start Burp Suite on Ubuntu

First, launch Burp Suite on your Ubuntu workstation.

For this lab, the Community Edition is sufficient.

Open Burp Suite and select:

1. Temporary project.
2. Use Burp defaults.
3. Start Burp.

Once Burp is running, navigate to:

**Proxy → Proxy settings → Proxy listeners**

You should see a default proxy listener.

It may initially be configured as:

```text
127.0.0.1:8080
```

This is a problem because `127.0.0.1` only accepts connections originating from the Ubuntu workstation itself.

Our iPhone is a separate device, so it needs to be able to reach Burp over the local network.

### Configure the proxy listener

Edit the existing listener.

Set the following:

| Setting | Value |
|---|---|
| Bind to address | All interfaces |
| Port | 8080 |

The listener should now be configured to accept connections on:

```text
0.0.0.0:8080
```

This tells Burp to listen on all available network interfaces.

**Important:** This exposes the proxy to devices that can reach your Ubuntu workstation. Keep it restricted to your trusted lab network.

---

# 2. 🔥 Configure Ubuntu UFW

This is an important step.

Even when Burp is configured correctly, Ubuntu's firewall can prevent the iPhone from connecting to it.

We already opened ports 8000 and 8443 for the iOSCTF companion server.

Now we need to allow Burp's proxy port.

Run:

```bash
ufw allow 8080/tcp
```

Check the firewall rules:

```bash
ufw status numbered
```

You should see rules allowing:

```text
8000/tcp
8443/tcp
8080/tcp
```

The purpose of each port:

| Port | Purpose |
|---|---|
| 8000 | iOSCTF HTTP companion server |
| 8443 | iOSCTF HTTPS companion server |
| 8080 | Burp Suite interception proxy |

The iPhone will connect to Ubuntu on port 8080 when using Burp as its proxy.

---

# 3. 🌐 Verify the Ubuntu Network Address

We need the LAN address of our Ubuntu workstation.

Run:

```bash
ip -br addr
```

Alternatively:

```bash
hostname -I
```

Our workstation was assigned:

```text
192.168.1.216
```

This is the address we'll use when configuring the iPhone.

Make sure the iPhone and Ubuntu workstation are connected to the same reachable local network.

### Important: Disconnect Mullvad VPN

During our initial lab setup, we discovered that Mullvad VPN interfered with local network connectivity.

For this lab, disconnect Mullvad while configuring and testing the connection between the iPhone and Ubuntu.

The goal is to allow the iPhone to communicate directly with the Ubuntu workstation over the LAN.

---

# 4. 📱 Configure the iPhone Wi-Fi Proxy

Now we'll configure the iPhone to route its Wi-Fi HTTP and HTTPS traffic through Burp.

On the iPhone:

1. Open Settings.
2. Select Wi-Fi.
3. Tap the information icon next to your connected Wi-Fi network.
4. Scroll down to Configure Proxy.
5. Select Manual.

Enter the following:

| Setting | Value |
|---|---|
| Configure Proxy | Manual |
| Server | `192.168.1.216` |
| Port | `8080` |
| Authentication | Off |

Remember to replace `192.168.1.216` with your actual Ubuntu LAN address.

Tap Save.

Your iPhone is now configured to use Burp as its Wi-Fi HTTP proxy.

### What happens now?

When an application uses the iOS system HTTP proxy settings, its network traffic can be routed through Burp.

Instead of communicating directly with a remote HTTP or HTTPS server, the application establishes a connection through our Ubuntu workstation.

Burp can then inspect the requests and responses it successfully intercepts.

---

# 5. 🔐 Install the Burp CA Certificate on the iPhone

This is one of the most important parts of configuring HTTPS interception.

When Burp intercepts an HTTPS connection, it presents a certificate generated by its own Certificate Authority.

For iOS to trust that certificate, we need to install Burp's CA certificate on the iPhone.

**The certificate is installed on the iPhone, not Ubuntu.**

Ubuntu runs Burp and generates the certificate. The iPhone needs to trust it.

### Access Burp's certificate download page

With the iPhone's Wi-Fi proxy enabled, open Safari.

Navigate to:

```text
http://burp
```

This should display Burp's built-in page.

Select the option to download the CA certificate.

The certificate will be downloaded to the iPhone.

### Install the certificate profile

Open:

**Settings → General → VPN & Device Management**

Find the downloaded Burp certificate profile and install it.

Follow the prompts.

### Enable full certificate trust

Installing the certificate profile is not enough.

We also need to explicitly enable full trust.

Navigate to:

**Settings → General → About → Certificate Trust Settings**

Find the Burp CA certificate and enable full trust.

This allows iOS to trust certificates issued by Burp's CA.

**Important:** This does not automatically defeat certificate pinning. Applications that implement their own certificate or public-key validation can still reject Burp's interception certificate.

---

# 6. 🧪 Test the Burp Connection

Before testing individual challenges, let's verify that the iPhone can communicate with Burp.

On Ubuntu, open Burp and navigate to:

**Proxy → HTTP history**

Make sure HTTP history is available.

You do not need to enable Intercept to collect requests in HTTP history. Intercept controls whether requests are paused for manual inspection.

### Test using iOSCTF

Open iOSCTF on the iPhone.

Navigate to its server configuration or connection test.

Use the Ubuntu LAN address:

```text
192.168.1.216
```

Run the connectivity test.

Watch Burp's HTTP history.

We successfully confirmed that the iOSCTF connectivity test appeared in HTTP history.

This demonstrated that:

- The iPhone could reach Ubuntu.
- Burp was listening on the correct interface.
- UFW allowed connections on port 8080.
- The iPhone was routing the application's request through Burp.
- Burp was successfully capturing that request.

This is the confirmation we wanted.

---

# 7. 🔎 Understanding Burp's HTTP History

Once traffic begins flowing through Burp, navigate to:

**Proxy → HTTP history**

You can inspect individual requests and responses.

Important information includes:

- HTTP method.
- Request URL.
- Destination host.
- Request headers.
- Request body.
- Response status.
- Response headers.
- Response body.

Select a request to inspect its contents.

Burp allows you to switch between different views of the request and response, making it easier to examine parameters, JSON payloads, headers, and returned data.

This is particularly useful when investigating insecure authentication, sensitive information exposure, and poorly implemented APIs.

---

# 8. ⚠️ Understanding TLS Negotiation Errors

During our initial setup, Burp displayed repeated messages in its Event log indicating that a client had failed to negotiate a TLS connection.

This is worth understanding because it is easy to misinterpret these messages.

A TLS negotiation failure means that the client and proxy did not successfully establish the encrypted connection.

Possible causes include:

- The client does not trust the certificate presented by Burp.
- The Burp CA certificate has not been installed or fully trusted.
- The application implements certificate pinning.
- The application uses custom certificate validation.
- The client and server cannot agree on TLS parameters.

A TLS error does not automatically mean certificate pinning is responsible.

### Certificate trust versus certificate pinning

These are two different security mechanisms.

**Certificate trust**

The operating system verifies that a certificate chains to a trusted Certificate Authority.

Installing and trusting Burp's CA allows iOS to accept certificates generated by Burp.

**Certificate pinning**

An application performs additional validation against an expected certificate or public key.

Even if iOS trusts Burp's CA, the application may reject the intercepted connection because the certificate does not match its pinned value.

This distinction is particularly important for iOSCTF.

The project includes a dedicated challenge:

```text
N3 — Pinning? What Pinning?
```

That challenge is specifically designed to demonstrate certificate pinning and runtime analysis.

We'll investigate that separately rather than assuming every TLS error is a pinning issue.

---

# 9. 🕵️ Start Intercepting iOSCTF Network Challenges

With Burp configured, we can start investigating the application's network behavior.

The first challenge I'd recommend is:

## N1 — Cleartext Credentials

According to the iOSCTF challenge description, the application sends a login request over unencrypted HTTP.

The endpoint is:

```text
POST /api/network/login
```

The companion server listens on:

```text
http://192.168.1.216:8000
```

Open iOSCTF and navigate to N1.

Submit the challenge request.

Then return to Burp:

**Proxy → HTTP history**

Find the request and inspect its:

- Request method.
- Destination URL.
- Headers.
- Submitted credentials.
- Request body.
- Server response.

This provides a practical demonstration of why transmitting credentials over unencrypted HTTP is dangerous.

Other challenges introduce HTTPS, certificate validation, WebSockets, JWT authentication, and OAuth.

---

# 10. 🧹 Restore Your Network Settings

When you're finished with the lab, remember to restore your normal network configuration.

On the iPhone:

1. Open Settings.
2. Select Wi-Fi.
3. Tap the information icon next to your network.
4. Open Configure Proxy.
5. Select Off.

You can also disable the Burp proxy listener when it is no longer needed.

The Burp CA certificate can remain installed for future lab work, but remove it when you no longer need to trust it.

Keep the proxy restricted to your trusted network.

---

# 🧠 Final Lab Checklist

Before starting a mobile application security exercise, verify the following:

- [ ] Burp Suite is running on Ubuntu.
- [ ] Burp listener is bound to all interfaces.
- [ ] Burp is listening on TCP port 8080.
- [ ] UFW allows TCP port 8080.
- [ ] Mullvad VPN is disconnected during local lab testing.
- [ ] iPhone and Ubuntu can communicate over the LAN.
- [ ] iPhone Wi-Fi proxy is configured manually.
- [ ] Burp CA certificate is installed on the iPhone.
- [ ] Full certificate trust is enabled.
- [ ] iOSCTF connectivity test appears in Burp HTTP history.

Once these checks are complete, we're ready to investigate the application's network traffic.

---

## 🐧 Fresh Forensics

*The network tells a story. Burp lets us read it. Forensics helps us understand what happened.*
