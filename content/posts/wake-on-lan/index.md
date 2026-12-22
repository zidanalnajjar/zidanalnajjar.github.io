+++
date = "2026-10-28"
draft = false
title = "Remote Boot PC with Raspberry Pi and Wake on LAN"
summary = "The goal of this project was to be able to wake up my second PC from anywhere using a Raspberry Pi and Tailscale."
tags = ["networking", "raspberry-pi", "tailscale", "bash", "powershell"]
toc = true
+++

I needed a way to remotely wake my homebound ThinkPad. I constantly found myself needing to access it, but would forget to turn it on before leaving for the day. And I definitely did not want to leave it running 24/7.

With a Raspberry Pi, Tailscale, and Wake-on-LAN, I solved this problem.  

## Final Result

![Dock-pi](IMG_1087.jpg)

As you can see, the Pi is connected directly to my ThinkPad's dock via the Ethernet cord. 

## Theory 

### Wake-on-LAN (WoL)
*Wake-on-LAN* (WoL) is a networking standard used for turning on a target device from another device on the same local network.

Clicking "Shut down" seemingly cuts all power to a computer, but that's not entirely true. The computer still draws a small amount of power when it's off, existing in a low-power state. The power button is a great example of why this power is needed: a particular component on the motherboard relies on it to anticipate when the power button is pushed, subsequently initiating the boot sequence.

Likewise, the network interface card (NIC) draws from this source, in a low-power state, anticipating *magic packets*. The NIC will wake the computer when it recognizes one.

A magic packet is a frame with a very specific payload, consisting of six bytes of `0xFF`      `(FF:FF:FF:FF:FF:FF)`, followed by sixteen repetitions of the target computer's MAC address.

This raises the first question: What is going to send the magic packet? The answer to that is the Pi.

### Raspberry Pi

Raspberry Pis are relatively cheap, low-power computers. As of writing this, rising RAM costs have pushed their prices up, though I believe they're still affordable. I bought a [Raspberry Pi 3 Model B+](https://www.raspberrypi.com/raspberry-pi-3-model-b-plus/) for about $50. For the purpose of this project, any model with an Ethernet port will suffice. 

Since the Pi draws very little power, I can leave it running 24/7, plugged directly into my dock via Ethernet. It must stay on to send the magic packet whenever I need it. 

Second question: How do I access the Pi remotely? That's where Tailscale comes in.

### Tailscale

Where conventional VPN clients connect to a central server (hub-and-spoke architecture), Tailscale creates a mesh VPN between all of your devices, referred to as a tailnet. It's built on WireGuard, which is known for reliably creating secure, encrypted tunnels that protect your data in transit.

Tailscale can be split into two parts: the control plane and the data plane. In the control plane, a coordination server handles authentication and public key exchange between devices.  In the data plane, your actual traffic travels peer-to-peer between devices.

#### Why Tailscale?

I found Tailscale extremely easy to set up and intuitive to understand. The alternative approach I found online was to use port forwarding, but there's a multitude of different issues with that. 

## Setup

### Planned Setup
![Diagram](WoL-diagram.jpg)

There are three parts to how this will work:
1. A client device establishes an SSH connection into the Pi over Tailscale
2. The Pi sends a magic packet to the ThinkPad (target device)
3. The ThinkPad's NIC receives the packet and initiates the boot sequence

### Preliminary

A [Tailscale](https://tailscale.com/docs/install) account needed to be created and the app needed to be installed on the client device.

### ThinkPad configuration

Devices typically aren't configured to listen for magic packets by default, so this had to be set up manually.

#### UEFI

In the UEFI settings, I did the following:

- `Config > Network > Wake on LAN` | Set to **AC and Battery**
- `Config > Network > Wake on LAN from Dock` | Set to **Enabled**

#### Identifying the network adapter

The network adapter also has to be configured. But because I didn't know the adapter's name, I used the following PowerShell command to identify it:

```powershell
Get-NetAdapter -Physical | Where-Object Status -ne "Not Present" | Format-Table Name,InterfaceDescription, Status
```
![NetAdapter-Ps1](NetAdapter-ps1.png)

#### Device Manager

`Network adapters > Lenovo USB Ethernet > Properties > Advanced > Wake on Magic Packet` -> **Enabled**

#### Noting the MAC address

Now that I had the right adapter, I also needed to note down its MAC address for later. That way, the Pi knows where exactly to send the packet.

```powershell
Get-NetAdapter -InterfaceDescription "Lenovo USB Ethernet" | Format-List Name, InterfaceDescription, MacAddress
```

### Raspberry Pi configuration

#### Flashing the Pi

I flashed Raspberry Pi OS Lite onto the microSD card. It's purely a CLI, which fit my use case perfectly.

![IMAGERSETTINGS](WRITE_TO_DRIVE_COMPLETE.png)

After I flashed it, I inserted the microSD card into the Pi.

#### Connecting to the Pi

```bash
ssh [USERNAME]@[HOSTNAME]
```

#### Installations

##### Etherwake

[Etherwake](https://manpages.ubuntu.com/manpages/trusty/man8/etherwake.8.html) is the tool that I installed on the Pi. It creates the magic packet and sends it out to the target device.

```bash
sudo apt install etherwake
```

##### Tailscale
```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

After the install, Tailscale provides a link to connect the Pi to the tailnet. I made a note of the Pi's tailnet IP address.

### Waking up the ThinkPad

Now, from the client on the tailnet, I ran the following command:

```bash
ssh [USERNAME]@[100.***.***.***] "sudo /usr/sbin/etherwake -i eth0 AA:BB:CC:DD:EE:FF"
```

Here, I connected to the Pi over Tailscale and ran etherwake, sending the magic packet out the Ethernet interface (eth0) on the Pi to the target device's MAC address. Notably, etherwake requires elevated privileges to execute. I ran into this error on my first attempt:

```
sudo: a terminal is required to read the password; either use the -S option to read from standard input or configure an askpass helper
sudo: a password is required
```

From my research on the issue, this behavior falls under something called pseudo-terminal allocation (PTY allocation). By default, running 

```bash
ssh [USERNAME]@[HOST]
```

allocates a virtual interactive terminal to handle interactive input on the remote host. For example, after authenticating into the Pi, running a command with sudo led me to being prompted to enter the Pi's password. But running

```bash
ssh [USERNAME]@[HOST] <COMMAND>
```

skips allocating the pseudo-terminal because SSH assumes the command isn't interactive. Then, when it comes time to run the sudo part of the command, it cannot prompt the user for the password, which sudo needs before granting elevated privileges.

The simple fix I did was to make an exception to the password requirement for etherwake:

```bash 
sudo visudo -f /etc/sudoers.d/etherwake
```

Here, I created a new sudoers file, which controls who can run commands with elevated privileges. 

```
[USERNAME] ALL=(ALL) NOPASSWD: /usr/sbin/etherwake
```

Then I added this line to create the exception to run etherwake without entering a password. 


When you rerun the command, the target device boots.





