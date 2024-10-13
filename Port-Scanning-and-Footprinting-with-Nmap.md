**Task:** Check for open and closed ports on a local device to ensure security baselines are enforced.

**Skills Learned:**

* Nmap
* Port scanning
* Passive footprinting
* Vulnerability management

# Check for commonly open ports that pose as a security risk.

First, we can check to see if the port for HTTP is closed using the `nmap -p 80 127.0.0.1` command.

![nmap 2](https://github.com/user-attachments/assets/f56368ec-88a5-4598-890f-81b6ff6e61f7)

Next, we can check to see if the port for Remote Desktop is closed using the `nmap -p 3389 127.0.0.1` command.

![nmap 3](https://github.com/user-attachments/assets/512e6aab-4e9e-48d7-b362-8764a3802e80)

Conversely, we can scan hosts on a network to see which ports are open that we are unaware of. In this example, we will be scanning the local host's loopback address. This can be done using the `nmap --open 127.0.0.1` command.

![nmap 4](https://github.com/user-attachments/assets/d3a1c3c8-6c32-44e4-be63-7a00ddcb0553)

# Device enumeration using Nmap

To obtain information on a network host such as operating system and version, use the `nmap -A 127.0.0.1` command.

![nmap 1 6](https://github.com/user-attachments/assets/e01f4e46-1b84-432f-a046-fd093f6f446a)

In this case, we can see the device is running the Windows 10/11 operating system.

# Conclusion

Nmap is a powerful tool that allows for quick information gathering of hosts on a network. Port scanning is a great way to ensure security baselines are met, as well as identifying risks associated with third-party applications and services opening ports.