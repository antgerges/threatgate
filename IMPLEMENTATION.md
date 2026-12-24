# Development of ThreatGate

## 1. Setting up the lab environment 
A VM lab environment was created to develop and test ThreatGate independently of the operating system. The following were used to set up the environment:

- Virtualization: A VM was created and maintained with Oracle VirtualBox. 
- Operating System: Ubuntu Server was chosen because of its low resource usage and ability to host web and network services. 
- Storage: The VM was stored on an external SSD to make it more portable across devices. 
- Networking: Establish connectivity between the host and the virtual machine for remote administration and web application testing.

## 2. Secure Shell (SSH) Configuration
SSH was configured to enable remote access to Ubuntu Server over an encrypted connection, eliminating the need to interact with the VM console during routine development directly.

### Key-Based Authentication
Public-key authentication was configured as a more secure alternative to conventional password-based authentication. 
- The public key was installed on Ubuntu Server to authorize remote access.
- The corresponding private key was retained on the host machine. 
- The private key is protected with a passphrase to provide additional protection. 

This authentication reduces exposure to password-guessing and brute-force attacks when password-based authentication is disabled. 

### SSH Server Hardening
The SSH daemon configuration (sshd_config) was modified to disable password authentication in favour of key-based authentication, reducing exposure to brute-force attacks and unauthorized access to the server. 

The server was rebooted to verify that the configuration persisted and key-based authentication remained functional.

## 3. Remote Development Environment
Integrated VS Code with Ubuntu Server using Microsoft’s Remote SSH extension, which allows the host machine to access, edit and manage files and configuration directly within the VM. With Remote Development, you get a more efficient workflow, while ensuring that implementation and testing only take place in the Linux environment. 

Remote connectivity was tested successfully with key authentication with passphrase protection after a system reboot.
