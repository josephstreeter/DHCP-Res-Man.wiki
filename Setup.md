
### File Shares<br>
Two SNB shares are required. The first share represents the root directory served by the web server. This share provides a location for the script to export the list files to so that they can be served by the web server. The other share provides remote access the script, configuration file, logs, archive files, and other required files. 

Example:<br>
\\\server\scripts\ <br>
\\\server\www <br>

Within the scripts share several sub-directories are required for archive,
logs, script modules, and the groups file. The script itself can be located
anywhere as long as it is in the same directory as the XML configuration 
file. Its would be recommended to leave the script and configuration file in 
the root of the scripts share.

~~~ xml
\\\server\scripts\          <-- Script and configuration file<br>
\\\server\scripts\Archive\  <-- Contains archived list files<br> 
\\\server\scripts\Groups\   <-- Contains text file for group name validation<br>
\\\server\scripts\Logs\     <-- Contains log files created by script<br>
						
\\\Server\www\	            <-- Contains the list files and is the root dir for IIS<br>
~~~

These locations can be changed as long as the configuration file is updated.

## Configuration File
The DHCPServer option tells the script what the primary DHCP server is. The replication between the primary and secondary DHCP Server(s) is determined through the failover configuration. It is important to specify the primary DHCP server because otherwise changes made on one host could be overwritten by the other. 

The configuration file will point the script to a number of locations it requires for reading and writing files. These locations can be together, or in different shares on different hosts. The paths can also be local paths if the everything is run from a single host. 

~~~ xml
<?xml version="1.0"?>
<Script>
  <Config>
     <DHCPServer>dhcp-01</DHCPServer>
     <Lists>\\web-01\www</Lists>
     <Groups>\\util\scripts\groups</Groups>
     <Logs>\\util\scripts\logs</Logs>
     <Archive>\\util\scripts\archive</Archive>
   </Config>
 </Script>
~~~