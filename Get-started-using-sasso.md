# Introduction

Sasso is a VPS service. This means that you can request multiple VMs and connect to them to make computations, run scripts or tests.

If it's your first time using Sasso, we recommend reading almost all of this page to have a general understanding of all the things that you can manage and how to manage them. If you have already read the page, feel free to skip to the section you are interested in.

### Index

- [Nets](Nets)
- [VMs](VMs)
    - [Interfaces](Interfaces)
    - [Backups](Backups)
- [Groups](Groups)
- [VPN](VPN)
- [SSH Keys](SSH-Keys)
- [Port forwards](Port-forwards)
- [Notifications](Notifications)
- [Nets](Nets)

# Nets

Nets are isolated networks where your VMs' interfaces can live. To be able to connect to a VM or for the VM to connect to the Internet, at least one Net must be created.

To create a new network, use the left panel.  

## VLANs

Networks can be VLAN-aware and isolate traffic coming from [interfaces](Interfaces) with VLAN tags. This can be used to experiment with or isolate different VMs' traffic. If you don't know what this means, leave the `vlan aware` tag unchecked. 

# VMs

VMs are virtual machines where you can do whatever you want.

VMs can be created by going into the aposit section in the left panel. [BEFORE CREATING A VM, PLEASE ADD AN SSH-KEY.](SSH-Key)

You need to allocate some resources for a VM. The least amount of resources that you can allocate are: 1 core, 512MB of RAM and 4GB of disk.

After the VM is correctly created, it goes into the stopped state, and you can start it with the `start` green button.

## Interfaces

To connect to a VM and for the VM to reach the Internet, at least one interface must be added. You can put almost any valid IP in an interface, but if you don't know what you are doing, please put an IP in the subnet suggested.

Only IPs in the subnet suggested with the default gateway can reach the internet and can be reached by the VPN.

## Backups

You can create backups of a VM and restore them later.

Backups are also automatically made by the system during the night. You can't delete these backups.

Backups are also pruned regularly. If you need a backup to not be eliminated, please protect it with the right button.

# SSH Keys

In order to access a VM, you need to add at least an SSH key. If you don't have an SSH key, we suggest you generate one with the `ssh-keygen -t ed25519` command. After generating the key, you have to upload it to the Sasso web UI.

Every time you add or remove a key from the Sasso web UI, every VM that belongs to you (even the group's VMs) will be updated. To actually make the update apply, you have to reboot the VM. After the reboot, the public key of the VM will probably be different and you'll see a message like the following:
```
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@    WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!     @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
IT IS POSSIBLE THAT SOMEONE IS DOING SOMETHING NASTY!
Someone could be eavesdropping on you right now (man-in-the-middle attack)!
It is also possible that a host key has just been changed.
The fingerprint for the ED25519 key sent by the remote host is
SHA256:IaHPtq9R52S/atvxlrpIBknc2I9crfIBC4CtmkEWBz8.
Please contact your system administrator.
Add correct host key in /home/user/.ssh/known_hosts to get rid of this message.
Offending ECDSA key in /home/user/.ssh/known_hosts:753
Host key for 10.250.0.25 has changed and you have requested strict checking.
Host key verification failed.
user@pc ~/Random/github
```
This is normal, and you just need to delete the old public key of the VM from your known_hosts file. Refer to your specific Linux distribution to know how to do it.

The public SSH key of a VM will also change when a global SSH is added or removed.

# VPN

To access the virtual machines, because they are in a private network, you need a VM.

A profile should already be present in the apposit menu, but you can request more profiles if you need to test your APP with multiple devices at the same time.

# Port forwards

Sometimes you need an open port to the internet to access a service without using the VPN. This is a rare case, but we have provided an option for you to do so.

You can request a port forward in the appropriate section. A random outside port will be chosen, and all the traffic to the port and public IP specified in the port-forwarding section will be forwarded to the private IP and port you choose.

Note that port forwards must be approved by an admin, so when you create one, it will not work until approval.

# Groups

Most of the time, a project must be carried out by a group. You can create a group in the apposit section. Then you can invite other users.

To be able to effectively use a group, you have to share some of your resources with it. In this way, the group can create larger VMs.

After you have created a group, you can create Nets, VMs, port forwards and other resources and assign them to the group.

Every member has access to these resources, but only the owner and the admins can modify and manage them. Simple members can only view them and access VMs with SSH.

# Notifications

There are different types of notifications in Sasso. You can choose which one you want to receive in the settings. You can also add multiple Telegram Bots to receive notifications on Telegram!
