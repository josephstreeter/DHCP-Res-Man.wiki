### Description ###
The intended infrastructure is outlined below. The locations of different components for the script are configurable in the configuration file. The infrastructure listed here is specific to a particular operating environment. Through editing the configuration file the components could easily be combined on much simpler infrastructure. 

### Server Hosts ###
Terminal Server - The host from which the script is executed <br>
Utility Server - Hosts the script, required files, and the IIS root directory where the list files are created <br>
DHCP Servers - Two server hosts with the DHCP role installed and configured for failover <br>

### Networking ###
There are no special networking requirements other than RPC access between all of the hosts and SMB access to the file shares that are created for hosting the file components. 