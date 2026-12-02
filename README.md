🌐 **Language:** English | [Français](README.fr.md)

# 🖥️ My Proxmox Homelab

A Proxmox VE homelab hosted on a Lenovo ThinkCentre Tiny, with private remote access through Tailscale and HTTPS.

## :mag: Project Overview

**Status:** Completed

I built this homelab to manage my Lenovo ThinkCentre from home or remotely through the Proxmox web interface.
An Ubuntu Server VM runs Tailscale as a subnet router and NGINX as a reverse proxy. A custom subdomain provides HTTPS access to the Proxmox dashboard without having to enter its port number.
Remote devices connect through Tailscale. No router port forwarding was configured.
Hosting a WordPress website on a separate Ubuntu Server VM will be a separate project.

## Hardware and Software

| Component | Setup |
| --- | --- |
| Host | Lenovo ThinkCentre Tiny |
| Processor | Intel Core i5-7400T |
| Memory | DDR4 RAM |
| Storage | 256 GB SSD |
| Network | Wired Gigabit Ethernet |
| Hypervisor | Proxmox VE |
| Remote-access VM | Ubuntu Server |
| VPN | Tailscale |
| Reverse proxy | NGINX |
| Domain registrar and DNS | Porkbun |
| HTTPS certificate | Let's Encrypt, configured through Proxmox ACME |

## Network Layout

The ThinkCentre connects to my home network over Ethernet. Proxmox VE runs on the ThinkCentre, and an Ubuntu Server VM runs on Proxmox.

The Ubuntu VM has two roles:

- **Tailscale subnet router:** allows authorized devices on my tailnet to reach the advertised Proxmox LAN address remotely.
- **NGINX reverse proxy:** receives HTTPS connections on port `443` and forwards them to the Proxmox web interface on port `8006`.

The NGINX configuration uses **TLS passthrough**. Proxmox presents and manages the Let's Encrypt certificate, while NGINX forwards the encrypted connection.
The management subdomain resolves to the Ubuntu VM's Tailscale IP. Devices need to be connected to my tailnet to access the subdomain, including when they are on my home network.
Proxmox can also be reached directly through its LAN IP and port `8006` from the home network or through the approved Tailscale route.

## Installation and Configuration

### Proxmox VE

- Created a bootable Proxmox VE USB installer using Rufus.
- Installed Proxmox VE on the ThinkCentre SSD using the ext4 filesystem.
- Configured the root account and node hostname.
- Opened the Proxmox web interface from my main PC using the server's LAN IP and port `8006`.
- Updated Proxmox VE.

### SSH Access

- Generated SSH key pairs on my Windows computers.
- Added the public keys to the Proxmox host's `authorized_keys` file.
- Connected to the Proxmox host through SSH.
- Configured key-only SSH authentication on the Ubuntu VM.

### Ubuntu VM and Tailscale

- Uploaded the Ubuntu Server ISO to Proxmox and created an Ubuntu VM.
- Installed Ubuntu Server, updated packages, and installed the QEMU Guest Agent and `curl`.
- Configured a static LAN IP and OpenSSH access on the VM.
- Installed Tailscale on my client devices and the Ubuntu VM.
- Enabled IPv4 forwarding on Ubuntu and configured it as a Tailscale subnet router.
- Advertised and approved routes for homelab access.
- Tested remote access from a phone using mobile data.

### Domain and HTTPS

- Registered a domain with Porkbun and configured a management subdomain.
- Created Porkbun API credentials with DNS and read permissions for certificate validation.
- Registered a Let's Encrypt ACME account in Proxmox.
- Configured a Porkbun DNS challenge plugin in Proxmox.
- Ordered a certificate and verified that it was issued by Let's Encrypt.
The certificate viewer confirms that the certificate was issued by Let's Encrypt:

<img width="540" height="626" alt="image" src="https://github.com/user-attachments/assets/f2c6b388-5c63-40d0-a8ed-6d2c719e8585" />


### NGINX Reverse Proxy

- Installed NGINX and its stream module on the Ubuntu Tailscale VM.
- Backed up the original NGINX configuration.
- Configured NGINX to listen on port `443` and forward connections to Proxmox on port `8006`.
- Tested the NGINX configuration and enabled the service.
- Updated the management subdomain's DNS record and tested name resolution.
- Verified access to the Proxmox dashboard through the domain.

## Testing and Results

| Test | Expected result | Result |
| --- | --- | --- |
| Local Proxmox access | Open the Proxmox web interface from the home network. | Passed |
| SSH access | Connect to the Proxmox host from a configured Windows PC using an SSH key. | Passed |
| Ubuntu SSH access | Connect to Ubuntu using an authorized SSH key. | Passed |
| Remote Proxmox access | Reach the Proxmox LAN IP on port `8006` from a device connected to Tailscale outside the home network. | Passed |
| HTTPS certificate | Open the management domain over HTTPS with a certificate issued by Let's Encrypt. | Passed |
| Remote domain access | Open the management domain without specifying a port from a laptop and phone connected to Tailscale. | Passed |

## Troubleshooting

### ACME Registration Timed Out

While registering the Let's Encrypt ACME account, Proxmox initially reported a name-resolution error and then connection timeouts.

I checked DNS resolution:

```bash
getent hosts acme-v02.api.letsencrypt.org
```

I tested the ACME directory using IPv4:

```bash
curl -4 --connect-timeout 10 --max-time 20 https://acme-v02.api.letsencrypt.org/directory
```

The IPv4 request returned the ACME directory successfully. A connection test using the other IP protocol timed out.
I adjusted the address preference in `/etc/gai.conf` so the system preferred IPv4, then retried the ACME account registration. Registration and the subsequent certificate order succeeded.

### NGINX Pointed to the Wrong IP

The reverse proxy initially pointed to the Ubuntu VM's own LAN IP instead of the Proxmox host's LAN IP. I corrected the `proxy_pass` address, tested the configuration and reloaded NGINX:

```bash
sudo nginx -t && sudo systemctl reload nginx
```

The proxy could then forward connections to Proxmox.

### Remote Domain Access

The management domain worked on my home network, but it could not reach the Proxmox interface remotely through the reverse proxy.
The DNS record initially pointed to the Ubuntu VM's LAN IP. A test that sent the request to Ubuntu's Tailscale IP confirmed that NGINX could forward it to Proxmox remotely.
I changed the Porkbun A record to point to Ubuntu's Tailscale IP and verified remote access from my laptop and phone.
The following screenshot shows the DNS record **before** the change, when it still pointed to Ubuntu's LAN IP:


## References

- [Proxmox VE ISO Installer — official download](https://www.proxmox.com/en/downloads/proxmox-virtual-environment/iso)
- [Proxmox VE installation guide](https://www.proxmox.com/en/products/proxmox-virtual-environment/get-started)
- [Tailscale and Proxmox documentation](https://tailscale.com/docs/integrations/proxmox)
- [Homelab tutorial playlist on YouTube](https://www.youtube.com/playlist?list=PLSuzYIVSEUT4Vcb1DHW6xGvGcm5zci13N)
