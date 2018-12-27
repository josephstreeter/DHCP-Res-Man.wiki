# DHCP Reservation Management
### Concept
All hosts in the environment are configured with a static IP address or assigned a DHCP reservation. Firewall rules for DHCP configured hosts are provisioned from separate lists of IP addresses that are consumed by the firewall. Hosts are grouped by type of host and entered into a list so that the firewall assigns the IPs to the appropriate set of rules. 

The IP lists are created by enumerating the DHCP reservations and grouping them by the data provided in the Description field. Because of the importance of having accurate description information the script will provide the consistency required for proper grouping. Through automating the creating, updating, deleting, and exporting of the DHCP reservations the possibility of human error is significantly reduced. 

### Releases
Download the current stable release for production or future development releases for testing
[[Releases Page|https://github.com/josephstreeter/DHCP-Res-Man/releases]]