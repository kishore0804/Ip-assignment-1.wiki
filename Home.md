Welcome to the IP_Lab_Assignment_2!

[1. Understand PING and document it, then answer the following question:](https://kishore0804/IP_Lab_Assignment_2/wiki/IP-Lab-Assignment-2#1-understand-ping-and-document-it-then-answer-the-following-question)


PING Command is used to the reachability of the host, for example, I want to open [www.google.com](http://www.google.com/) before entering the URL in the Browser I want to check whether [www.google.com](http://www.google.com/) is reachable or not. For this Purpose, I can use ping command to check whether [www.google.com](http://www.google.com/) is reachable.In Simple Words, PING Command can be used to check whether the communication between devices happens or not.

[Use ping on google.com and document your results on the output you received. [Find the IP address, Time to live value, and round-trip time value from the results you got].](https://github.com//IP_Lab_Assignment_2/wiki/IP-Lab-Assignment-2#use-ping-on-googlecom-and-document-your-results-on-the-output-you-received-find-the-ip-address-time-to-live-value-and-round-trip-time-value-from-the-results-you-got)

![image](https://github.com/kishore0804/Ip-assignment-1/assets/109405629/733a9df9-7267-4f99-b937-3ac9a1bce592)


By Performing PING Command for the given URL [www.google.com](http://www.google.com/), The Following Values is Obtained:

IP Address([www.google.com](http://www.google.com/)): - 142.250.67.36

Time to live Value (TTL): - 57

TTL in PING Command describes the number of hops the data packets take to reach the destination host in this case [www.google.com](http://www.google.com/). The Default Value of TTL is 255, It gets decremented while traversing through each router, If TTL decrements to 0, The data packets will be dropped.

Round Trip Time Value (in Milliseconds): - Minimum = 8ms, Maximum = 9ms, Average = 8ms. RTT in PING Command is used to measure the time taken by the data packets to reach the destination host. One advantage of measuring this value is that we can check the network latency.

[By default, ping will send 4 packets to check the details, here you must send 8 packets to](https://github.com//IP_Lab_Assignment_2/wiki/IP-Lab-Assignment-2#by-default-ping-will-send-4-packets-to-check-the-details-here-you-must-send-8-packets-to)
check the output over google.com. Explain the purpose of doing it.
![image](https://github.com/kishore0804/Ip-assignment-1/assets/109405629/5cda2729-be27-4fc9-89d3-0f50bb72f768)
 

The purpose of doing ping -n 8 [www.google.com](http://www.google.com/) is that we can analyze more about the network performance and network latency and by sending incremental value of data packets can help us analyze about data packets loss.

[Ping your local host. Explain the purpose of doing it.](https://github.com/6701/IP_Lab_Assignment_2/wiki/IP-Lab-Assignment-2#ping-your-local-host-explain-the-purpose-of-doing-it)
![image](https://github.com/kishore0804/Ip-assignment-1/assets/109405629/cb9c110d-218b-4d8f-8f5b-c079ed10af5a)


The main purpose of performing ping command in our local host is to check whether the TCP/IP Stack is performing well or not. It is Basic network troubleshooting command to check connectivity issues like TCP/IP Performing properly or not whether there is a problem in network software. For example, you detect a network connectivity issue while send a ICMP echo request packets to the destination, first step of troubleshooting is to check whether the local system network connectivity, for this we can use ping command on our local host to check there is a problem in our network before checking the external network connection.

[2. Read the Unix manual page for traceroute OR help for tracert. Experiment with the various options. Describe the three things that you found most useful in the result.](https://github.com//IP_Lab_Assignment_2/wiki/IP-Lab-Assignment-2#2-read-the-unix-manual-page-for-traceroute-or-help-for-tracert-experiment-with-the-various-options-describe-the-three-things-that-you-found-most-useful-in-the-result)
TRACERT Command displays the path that data packets hops from different networks to reach the destination host.

[Try tracert over google.com](https://github.com/6701/IP_Lab_Assignment_2/wiki/IP-Lab-Assignment-2#try-tracert-over-googlecom)
![image](https://github.com/kishore0804/Ip-assignment-1/assets/109405629/89600408-1bc9-46a6-8c2d-19ed6aea521e)


[Type tracert -d google.com](https://github.com/6701/IP_Lab_Assignment_2/wiki/IP-Lab-Assignment-2#type-tracert--d-googlecom)
![image](https://github.com/kishore0804/Ip-assignment-1/assets/109405629/2c86c2cc-a767-43f9-9a59-142bcb21e186)


[How many hops is your machine away from google.com?](https://github.com/6701/IP_Lab_Assignment_2/wiki/IP-Lab-Assignment-2#how-many-hops-is-your-machine-away-from-googlecom)
From the Above Diagram, Data packet makes 10 hops to reach the destination host([www.google.com](http://www.google.com/))

[Wait for a while and execute the same command again. Is the output the same as the first time? Observe and compare the difference and explain the reason.](https://github.com//IP_Lab_Assignment_2/wiki/IP-Lab-Assignment-2#wait-for-a-while-and-execute-the-same-command-again-is-the-output-the-same-as-the-first-time-observe-and-compare-the-difference-and-explain-the-reason)
 
![image](https://github.com/kishore0804/Ip-assignment-1/assets/109405629/ef21abe5-2e34-4234-9cf7-78d05c81c8d2)

The Number of hops that is taken initially is different from current hops, This is because there may be an network latency or hardware issues in the path, so number the hops differ on time to time due to any interferences in the path.

[3. You have to read about NETSTAT from the manual page or help, before answering the below questions:](https://github.com//IP_Lab_Assignment_2/wiki/IP-Lab-Assignment-2#3-you-have-to-read-about-netstat-from-the-manual-page-or-help-before-answering-the-below-questions)
NETSTAT abbreviation is Network Statistics command used to display information regarding network statistics that is it displays All TCP Active Connection, Port in which the computer is listening, Ethernet Statistics that contain number of packets sent and received and the routing table of each protocol like tcp, udp, etc.

[Use netstat to display information about the routing table.](https://github.com//IP_Lab_Assignment_2/wiki/IP-Lab-Assignment-2#use-netstat-to-display-information-about-the-routing-table)
To display information about routing table we can use -r flag (netstat -r). 
![image](https://github.com/kishore0804/Ip-assignment-1/assets/109405629/ddc8ff17-2bb7-4596-bb5d-03fc6e4b1870)


[Use netstat to display about ethernet statistics.](https://github.com/6701/IP_Lab_Assignment_2/wiki/IP-Lab-Assignment-2#use-netstat-to-display-about-ethernet-statistics)
To Display information about ethernetet statistics we can use -e flag in netstat (netstat -e). 
![image](https://github.com/kishore0804/Ip-assignment-1/assets/109405629/2f4dca21-41a4-4a3d-9dda-ab0f1ff85387)


[What is the purpose of NSLOOKUP? Answer the following questions below:](https://github.com//IP_Lab_Assignment_2/wiki/IP-Lab-Assignment-2#what-is-the-purpose-of-nslookup-answer-the-following-questions-below)
NSLOOKUP command is used to resolve Domain name with its corresponding IP address.

[Use nslookup to find out the internet address of the domain amrita.edu.](https://github.com//IP_Lab_Assignment_2/wiki/IP-Lab-Assignment-2#use-nslookup-to-find-out-the-internet-address-of-the-domain-amritaedu)
We can use the following command to find out internet address of the domain amrita.edu (nslookup amrita.edu) 
![image](https://github.com/kishore0804/Ip-assignment-1/assets/109405629/ba06849e-43c0-4803-a91a-7f992349de4c)


[What is the mail exchanger for the domain google.com.](https://github.com/6701/IP_Lab_Assignment_2/wiki/IP-Lab-Assignment-2#what-is-the-mail-exchanger-for-the-domain-googlecom)
To find out the mail exchanger for the domain google.com we can use the following nslookup command with the flag -type=MX (MX abbreviates Mail Exchanger) that is used to find out the mail exchanger for the mentioned domain. 
![image](https://github.com/kishore0804/Ip-assignment-1/assets/109405629/279257d8-c315-4046-a7ca-95d7bd95c66c)


[What is the name server for amrita.edu](https://github.com/6701/IP_Lab_Assignment_2/wiki/IP-Lab-Assignment-2#what-is-the-name-server-for-amritaedu)
To Find the name server for amrita.edu we can use nslookup command with the following flag nslookup -type=NS amrita.edu NS abbreviates for Name Server.

![image](https://github.com/kishore0804/Ip-assignment-1/assets/109405629/d2da470e-1362-4a30-8292-695e45f9a67c)


[What is ARP and RARP? Answer the following questions below:](https://github.com//IP_Lab_Assignment_2/wiki/IP-Lab-Assignment-2#what-is-arp-and-rarp-answer-the-following-questions-below)
ARP (Address Resolution Protocol) is used to map the IP Address with the corresponding MAC address. In the Other hand RARP (Reverse Address Resolution Protocol) is used to map MAC Address with the Corresponding IP Address.

[Use arp command to find the gateway address and host systems hardware address.](https://github.com//IP_Lab_Assignment_2/wiki/IP-Lab-Assignment-2#use-arp-command-to-find-the-gateway-address-and-host-systems-hardware-address)
![image](https://github.com/kishore0804/Ip-assignment-1/assets/109405629/0ce414b8-64ec-4f1d-bd11-27fc65570ada)


From the Above Screenshot Gateway Address is 192.168.1.1

[How do you find the arp entries for a particular interface?](https://github.com//IP_Lab_Assignment_2/wiki/IP-Lab-Assignment-2#how-do-you-find-the-arp-entries-for-a-particular-interface)
!(https://github.com/kishore0804/Ip-assignment-1/assets/109405629/ab85fcde-4577-4819-b96c-a76b0eda64d5)

![image](https://github.com/kishore0804/Ip-assignment-1/assets/109405629/7529efec-98a2-4045-b30e-7432230c417f)


To find the arp entries for a particular interface we can use -a flag along with the IP address arp -a 224.0.0.18

[How do delete an arp entry?](https://github.com//IP_Lab_Assignment_2/wiki/IP-Lab-Assignment-2#how-do-delete-an-arp-entry)
![image](https://github.com/kishore0804/Ip-assignment-1/assets/109405629/ba4dd674-353a-44e9-9b80-74098b9ee3fe)
 To Delete an arp entry we can use -d flag.

arp -d <IP_ADDR>

[How do you add and arp entry in arpcache?](https://github.com/giridharan-6701/IP_Lab_Assignment_2/wiki/IP-Lab-Assignment-2#how-do-you-add-and-arp-entry-in-arpcache)
![image](https://github.com/kishore0804/Ip-assignment-1/assets/109405629/e4ce57a2-3bfb-4dd8-aa13-f6dd8c9c95fb)
 To add an entry in arpcache we can use -s flag along with ip address and the associated MAC address.

arp -s 224.0.0.252 01-00-5e-00-00-fc

[6. Read about TCPDUMP tool [use manual page]. Answer the questions below: (1 marks)](https://github.com//IP_Lab_Assignment_2/wiki/IP-Lab-Assignment-2#6-read-about-tcpdump-tool-use-manual-page-answer-the-questions-below-1-marks)
[a. Using tcpdump, get the information about the general incoming network traffic with domain names.](https://github.com//IP_Lab_Assignment_2/wiki/IP-Lab-Assignment-2#a-using-tcpdump-get-the-information-about-the-general-incoming-network-traffic-with-domain-names)
To get information about the general incoming traffic with domain names we can use the following command: sudo tcpdump -v -i eth0 host bbc.com -v means verbose output -i eth0 specifies the interface in which the incoming traffic need to be captured. host bbc.com specifies the domain name. 
![image](https://github.com/kishore0804/Ip-assignment-1/assets/109405629/ba3040b3-4230-4c5d-8d23-debf57542a1e)


[b. Using tcpdump, get the information about the general incoming network traffic with ip address on specific interface.](https://github.com/6701/IP_Lab_Assignment_2/wiki/IP-Lab-Assignment-2#b-using-tcpdump-get-the-information-about-the-general-incoming-network-traffic-with-ip-address-on-specific-interface)
To get information about the general incoming traffic with ip address on specific interface we can use the following command: sudo tcpdump -v -i eth0 "net 10.0.2.1" -v means verbose output -i eth0 Specifies the interface "net 10.0.2.15" specifies the ip address in which the incoming traffic need to be captured. 
![image](https://github.com/kishore0804/Ip-assignment-1/assets/109405629/c865533c-1342-4f7e-a78c-4e6842f044b6)


[7. Use Wireshark (Latest version) to solve the below scenarios](https://github.com//IP_Lab_Assignment_2/wiki/IP-Lab-Assignment-2#7-use-wireshark-latest-version-to-solve-the-below-scenarios)
[Use Evidence.pcapng as evidence file to answer the below questions.](https://github.com/IP_Lab_Assignment_2/wiki/IP-Lab-Assignment-2#use-evidencepcapng-as-evidence-file-to-answer-the-below-questions)
[1. You, as a SOC analyst noted that someone tried to send information (PING) to unknown IP address, and you are suspecting some malicious information might transferred in it. Analyze the traffic file.](https://github.com//IP_Lab_Assignment_2/wiki/IP-Lab-Assignment-2#1-you-as-a-soc-analyst-noted-that-someone-tried-to-send-information-ping-to-unknown-ip-address-and-you-are-suspecting-some-malicious-information-might-transferred-in-it-analyze-the-traffic-file)
[Find the data transferred.](https://github.com//IP_Lab_Assignment_2/wiki/IP-Lab-Assignment-2#find-the-data-transferred)

![image](https://github.com/kishore0804/Ip-assignment-1/assets/109405629/e48901cf-8ea7-4201-988b-9c50206ceeb5)


To Find the Data transferred, From the Above Statement it is mentioned that Someone tried to send information (PING) to unknown IP Address. PING command sends ICMP Packet, In Filter Column type ICMP to list only the ICMP Packets.

![image](https://github.com/kishore0804/Ip-assignment-1/assets/109405629/849401bf-a8e1-4ed3-978e-54f928ce8336)

[Find the source and destination IP of that log.](https://github.com//IP_Lab_Assignment_2/wiki/IP-Lab-Assignment-2#find-the-source-and-destination-ip-of-that-log)


To Find the source and destination IP Address of the log navigate to bottom left panel, Click the Internet Protocol Version 4.

[Find the Data length (Bytes) and verify the checksum status on destination.](https://github.com//IP_Lab_Assignment_2/wiki/IP-Lab-Assignment-2#find-the-data-length-bytes-and-verify-the-checksum-status-on-destination)
![image](https://github.com/kishore0804/Ip-assignment-1/assets/109405629/7dcda3e1-7b2a-42a3-9b56-79344dee14bc)


In Wireshark, By Default the checksum is disabled, to enable it navigate preferences>advanced Search IP checksum enable it. Now we can be able to check the checksum of the message.

[2. Now you have found that some kind of file has been downloaded by insider in](https://github.com//IP_Lab_Assignment_2/wiki/IP-Lab-Assignment-2#2-now-you-have-found-that-some-kind-of-file-has-been-downloaded-by-insider-in)
unencrypted web traffic. Your task is to

We can verify the unencrypted web traffic we can search for any HTTP packets. 
![image](https://github.com/kishore0804/Ip-assignment-1/assets/109405629/b6d66280-9aa9-463f-9cdb-912bb2c1d720)


[Find the name and type of file.](https://github.com//IP_Lab_Assignment_2/wiki/IP-Lab-Assignment-2#find-the-name-and-type-of-file)
![image](https://github.com/kishore0804/Ip-assignment-1/assets/109405629/076016fa-1bb8-4c5d-97d7-17facbea38db)


File Name: - 1.jpg Type of File: - jpeg

[Export that file from that web traffic, then analyze the file for any secret information.](https://github.com//IP_Lab_Assignment_2/wiki/IP-Lab-Assignment-2#export-that-file-from-that-web-traffic-then-analyze-the-file-for-any-secret-information)
To Export the file click on File in Left top corner->Click Export Objects->HTTP.
A New Box will open HTTP Object List, There we can preview the image and also we can download it. 
![image](https://github.com/kishore0804/Ip-assignment-1/assets/109405629/ed16e6fb-f992-43f6-8eda-69a8d76d19c2)

[Find the hostname in which the file is stored](https://github.com//IP_Lab_Assignment_2/wiki/IP-Lab-Assignment-2#find-the-hostname-in-which-the-file-is-stored)
From the HTTP Object List we can able to see the hostname in which the file is stored. 
![image](https://github.com/kishore0804/Ip-assignment-1/assets/109405629/b2367abf-a76c-49db-b2bc-7bbe4aef4339)


Hostname: 192.168.31.67

[3. Based upon their activities, auditing team has started investigation against them and found that the insider passed some sensitive information via call to someone. The traffic has been captured.](https://github.com/-/IP_Lab_Assignment_2/wiki/IP-Lab-Assignment-2#3-based-upon-their-activities-auditing-team-has-started-investigation-against-them-and-found-that-the-insider-passed-some-sensitive-information-via-call-to-someone-the-traffic-has-been-captured)
[a. Analyze the traffic and find those conversations and extract the sensitive information in it.](https://github.com//IP_Lab_Assignment_2/wiki/IP-Lab-Assignment-2#a-analyze-the-traffic-and-find-those-conversations-and-extract-the-sensitive-information-in-it)
To Analyze traffic in call we can use VOIP CALLS Options in Telephony Column and we can search for SIP Protocol in Filter Column as this protocol is used in voice communication.

Search sip in filter column 
![image](https://github.com/kishore0804/Ip-assignment-1/assets/109405629/18cecf76-0e3e-4c05-9137-7f034eda2e06)

Click Telephony>VOIP CALLS 
![image](https://github.com/kishore0804/Ip-assignment-1/assets/109405629/f6ca3934-c99a-4625-a408-425c14564215)

To play the VoIP Call Uncheck the Limit Display Filter, Click Play Stream. 
![image](https://github.com/kishore0804/Ip-assignment-1/assets/109405629/8232dbd6-7c99-48dd-bdfb-21839323785a)

We can also download the audio using export option.
The information in the Voice call states that "hi customer support this is actually here I would the password to clear this level ok I don't need this password anyone else as in engine Mass Effect beers in Battlefield who is it out thank you alright thank you."
[Find the call-ID when the status of the call is ringing.](https://github.com//IP_Lab_Assignment_2/wiki/IP-Lab-Assignment-2#find-the-call-id-when-the-status-of-the-call-is-ringing)
Call-ID: 01caab9b53b12efe00d3493a67ff695d@192.168.31.8:5060

[4. On further investigation, you have a suspect on some wireless device communications. List out the Bluetooth devices communications from this traffic and find the details about native Bluetooth adapter.](https://github.com//IP_Lab_Assignment_2/wiki/IP-Lab-Assignment-2#4-on-further-investigation-you-have-a-suspect-on-some-wireless-device-communications-list-out-the-bluetooth-devices-communications-from-this-traffic-and-find-the-details-about-native-bluetooth-adapter)
To List out the Bluetooth Device Communication Navigate Wireless> Bluetooth Devices. To Find details about native Bluetooth adapter click on Dropdown and select option other than All interfaces. 
![image](https://github.com/kishore0804/Ip-assignment-1/assets/109405629/4e9bc044-631b-4cdc-b607-27057b675192)


[a. Analyze the captured WPA handshake from this traffic and report in detail about it to your administrator.](https://github.com//IP_Lab_Assignment_2/wiki/IP-Lab-Assignment-2#a-analyze-the-captured-wpa-handshake-from-this-traffic-and-report-in-detail-about-it-to-your-administrator)
![image](https://github.com/kishore0804/Ip-assignment-1/assets/109405629/6969eb24-35f3-47ac-bc10-db4682f90d45)


[b. Geo locate all the endpoint of wireless devices.](https://github.com/-/IP_Lab_Assignment_2/wiki/IP-Lab-Assignment-2#b-geo-locate-all-the-endpoint-of-wireless-devices)
To Locate all the endpoint of wireless devices: -

Download latest Maxmind database Directories. Navigate Edit>Preferences>Name Resolution>Add Downloaded GeoIP File Directory in Maxmind database directories. Navigate>Statistics>Endpoints>Uncheck Limit to Display Filter>IPv4 Column>Map. 
![image](https://github.com/kishore0804/Ip-assignment-1/assets/109405629/30a8763d-c01c-4345-8c46-0d659eb94e39)


[c. Analyze the protocol level information transfer between wireless devices.](https://github.com//IP_Lab_Assignment_2/wiki/IP-Lab-Assignment-2#c-analyze-the-protocol-level-information-transfer-between-wireless-devices)
To Analyze the protocol level information transfer between wireless devices

Open the Statistics > Flow Graph 
![image](https://github.com/kishore0804/Ip-assignment-1/assets/109405629/7d9a26f4-2910-46a7-a05f-300f70690e9d)
