Ping: I used the command prompt to ping Champlain and it gave me the IP address of Champlain. It also showed me the ping statistics such as how many packets were sent and if any were lost. Then after increasing the number of bytes used for the ping to 9999, Google refused it and all the packets were lost. 

Tracert: This was used to identify the route that was taken from my own network to another. I used this command to trace both UVM and the University of Kiev which came back with an interesting comparison to see the vast difference in the paths of the two networks. I was able to identify other countries too from the path that the University of Kiev took, such as The United Kingdom, Germany, and Poland. 

Getmac: This tool was able to show me the MAC address of network interfaces which gave me the physical address and transport name. 

Hostname: This command shows the name of the computer which it's running from and when I input the command "echo %COMPUTERNAME%.%USERDNSDOMAIN%", I was able to view the full name of the computer. 

Netstat: This displays active TCP connections, ports on which the computer is listening, Ethernet statistics, the IP routing table, and other useful statistics. And when inputting a similar command, I was able to view protocol specific statistics. So with this command, I was able to view only TCP stats and had the foreign address displayed in FQDN format. In another example of another similar command, "netstat -e -t 5", I got it to show basic network interface stats and that these statistics are being continuously updated in the command window every 5 seconds. 

Ipconfig: Ipconfig Displays all current TCP/IP network configuration values and refreshes Dynamic Host Configuration Protocol (DHCP) and Domain Name System (DNS) settings. Used without parameters, ipconfig displays Internet Protocol version 4 (IPv4) and IPv6 addresses, subnet mask, and default gateway for all adapters. I was able to view all this information using that command, including the IPv4 address which I used to ping myself. 


