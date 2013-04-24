###  VPN on a Mac

1. Open Network Preferences
2. Click the '+' button to add a new interface

        Interface: VPN
        VPN Type: Cisco IPSec
        Name: 0xdata VPN

3. Click on your newly added interface

        Server Address: 50.0.250.2
        Account Name: <you account name>

4. Click Authentication Settings...

        Shared Secret: xxx
        Group Name: xxx
(see 0xdata team member for this)

5. Click Apply
6. Click Connect
7. You should be prompted for your password, put it in.
8. It should say "connected" at the top and list a connected time and IP address.  Take note of that IP address (for me it is `192.168.1.102`).

At this point you are actually connected to VPN but do not have any routes configured.  You can manually configure those routes that you need with the `route` command:

    fowles@rufus:~$ sudo route add 192.168.1.128/25 192.168.1.102

This will add routes for all IP addresses in the 192.168.1.128 - 192.168.1.255 range to go through the VPN.  You can verify this with `ping` or `ssh`.  You can use `netstat` to list your routing table.

    fowles@rufus:~$ sudo netstat -r