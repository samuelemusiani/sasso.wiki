To install sasso a number of steps must be performed.

1. An LDAP server must be installed. Sasso only has an `admin` user and all the other users are taken from external realms (for now only ldap is supported). A simple ldap server to install could be [lldap](https://github.com/lldap/lldap). We now assume the lldap server is ready and could be reached at `ldap://ldap.example.com`.

2. Sasso is potentially written to be deployed in a generic context, but it has been tested only with a specific deploy. In particular a Proxmox Cluster where the `server`, the `router` and the `vpn` are all separated VMs.

3. Before creating the VMs a token must be issued to enable sasso to access the Proxmox APIs. Go to `Datacenter->Permissions->API Tokens` and issue a new token with all the required permissions (for now I suggest giving all the permissions possible)

4. Create a dedicated SDN Zone for sasso in `Datacenter->SDN->Zones`. The zone must be of type `VXLAN`. You can leave almost all fields as default, but the `Peer address list` must be a list of all the IPs of your PVE nodes. We suggest the name `sasso` for the zone.
>[!IMPORTANT]
>If the Proxmox firewall is enable the VXLAN traffic must be enable in all the nodes. To do this create a new `IPSet` under `Cluster->Firewall-IPSet` and add all the IPs of the PVEs in the cluster. Then add new firewall rule in `Datacenter->Firewall` from the IPSet to the IPSet where the action is ACCEPT, the protocol UDP and the destination port is 4789.

5. Sasso has a fronted, we suggest to use a reverse proxy to handle SSL/TSL certificates.

6. Deploy a new VM for the Sasso `server`. 1G or RAM, 8GB of disk and 2 cores should be enough (if the compilation is done outside the VM). The VM must be able to reach the Proxmox APIs in some way. Install PostgreSQL on the VM. Copy the `server` binary and the config file.