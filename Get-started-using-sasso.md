# Introduction

Sasso is a VPS service. This means that you can request multiple VMs and connect to them to make computations, run scripts or tests.

If it's your first time using Sasso we recommend to read almost all of this page to have a general understanding of all the things that you can manage and how to manage them. If you have already read the page feel free to skip to the section you are interested in.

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

Nets are isolated networks where your VM's interfaces can live. To be able to connect to a VM or for the VM to connect to the internet at least 1 net must be created.

To create a new network use the left panel  

## VLANs

Networks can be vlan aware and isolate traffic coming from [interfaces](Interfaces) with VLAN tags. This can be used to experiment or to isolate different VMs traffic. If you don't know what this means leave the `vlan aware` tag unchecked. 

# VMs

VMs are virtual machines where you can do what ever you want.

VMs can be created by going into the apposi section in the left panel. [BEFORE CREATING A VM, PLEASE ADD AN SSH-KEY.](SSH-Key)

You need to allocate some resources for a VM. The least amount of resources that you can allocate are: 1 core, 512MB of ram and 4GB of disk.

After the VM is correctly created it goes into the stopped state and you can start it with the `start` green button.

## Interfaces

To be able to connect to a VM and for the VM to ve able to reach the internet at least one interface must be added. You can put almost any valid IP in an interface, but if you don't know what are you doing please put an IP in the subnet suggested.

Only IPs in the subnet suggested with the default gateway suggested can reach the internet and can be reached by the VPN.

## Backups

You can create backups of a VMs and restore them later.

Backups are also automatically made by the system during the night. You can't delete this backups.

Backups are also pruned regularly. If you need a backup to not be eliminated please protect it with the right button.

# Groups

# VPN

# SSH Keys

# Port forwards

# Notifications