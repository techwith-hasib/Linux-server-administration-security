SSH Remote Administration & Security

1. Project Overview

Configured and secured an OpenSSH server on Ubuntu Server 24.04.4 LTS running inside VirtualBox. Established remote administration from a Windows 10 host using SSH key-based authentication.

2. Lab Environment

- Server OS: Ubuntu Server 24.04.4 LTS
- Client OS: Windows 10
- Virtualization: Oracle VirtualBox
- Network Mode: NAT
- SSH Server: OpenSSH
- SSH Protocol: TCP
- Guest SSH Port: 22
- Host Forwarded Port: 2222
- SSH Key Type: Ed25519

3. OpenSSH Installation

Installed the OpenSSH server:

sudo apt update
sudo apt install openssh-server -y

Enabled and started the SSH service:

sudo systemctl enable --now ssh

Verified the service:

sudo systemctl status ssh --no-pager

Verified the listening port:

sudo ss -tulpn | grep :22

4. VirtualBox NAT Port Forwarding

Configured port forwarding to allow the Windows host to access the Ubuntu virtual machine.

| Setting |                 | Value |

 Protocol                      TCP 

 Host IP                    127.0.0.1
 
 Host Port                    2222
 
 Guest IP                   10.0.2.15
 
 Guest Port                    22 

Connected from Windows PowerShell:

ssh hasib@127.0.0.1 -p 2222

5. SSH Key-Based Authentication

Generated an Ed25519 SSH key pair on Windows:

ssh-keygen -t ed25519

Transferred the public key to Ubuntu:

type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh hasib@127.0.0.1 -p 2222 "umask 077; mkdir -p ~/.ssh; cat >> ~/.ssh/authorized_keys"

Tested key-based authentication and confirmed successful login without entering the account password.

6. SSH Security Hardening

Edited the SSH server configuration:

sudo nano /etc/ssh/sshd_config

Updated the following settings:

PubkeyAuthentication yes
PasswordAuthentication no

Validated the SSH configuration:

sudo sshd -t

Verified effective authentication settings:

sudo sshd -T | grep -E 'passwordauthentication|pubkeyauthentication'

Expected result:

pubkeyauthentication yes
passwordauthentication no

Restarted the SSH service:

sudo systemctl restart ssh

7. Security Testing

- Verified SSH key-based login from Windows PowerShell.
- Opened a second SSH session to verify access after configuration changes.
- Tested password-only authentication using:

  ssh -o PubkeyAuthentication=no hasib@127.0.0.1 -p 2222

- Confirmed that password-only authentication was rejected with:

  Permission denied (publickey).

8. Remote Administration Verification

Verified remote server identity and resource information using:

 hostname
 whoami
 ip -br addr
 uptime
 df -h

9. Troubleshooting

 Issue                                            Resolution

 SSH service not found                            Installed OpenSSH server 
 SSH connection unavailable through NAT           Configured VirtualBox port forwarding 
 Incorrect server IP identification               Used `ip -br addr` 
 Password authentication still enabled initially  Updated SSH server configuration
 Password-only login rejected                     Confirmed key-only authentication 

10. Evidence

Screenshots are stored in the `screenshots/` directory:

- `ssh-remote-login-security.png`
- `ssh-password-blocked.png`

11. Skills Demonstrated

- Linux service management
- OpenSSH server installation and configuration
- SSH remote administration
- VirtualBox NAT port forwarding
- Ed25519 SSH key management
- Public key authentication
- SSH security hardening
- Configuration validation and troubleshooting

12. Conclusion

Successfully configured an Ubuntu SSH server and established secure remote administration from a Windows 10 host. Implemented key-based authentication and disabled password-based SSH authentication to improve remote access security.
