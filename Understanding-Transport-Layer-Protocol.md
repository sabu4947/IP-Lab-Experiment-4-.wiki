1. Open the pcap file “tcp” in Wireshark to answer the following questions.

a. What is the IP address and TCP port number used by the client computer (source) that is transferring the file to gaia.cs.umass.edu?

As per the screenshot given below, it is found that the
* ip address - 192.168.1.102
* Tcp port number - 1161

![ip address port](https://github.com/sabu4947/IP-Lab-Experiment-4-/assets/54542719/bd9e9d05-bdf0-415b-9af9-f885e8ec7e8b)

b. What is the IP address of gaia.cs.umass.edu? On what port number is it sending and receiving TCP segments for this connection?

As per the screenshot given below, it is found that the
* ip address - 192.168.1.102
* Tcp port number - 1161


As per the screenshot given below, it is found that the
* ip address - 192.168.1.102
* Tcp port number - 80


![dest ip address port](https://github.com/sabu4947/IP-Lab-Experiment-4-/assets/54542719/0cced055-a2fb-4e58-9110-abef4f0a5c24)

c. What is the sequence number of the TCP SYN segment that is used to initiate the TCP connection between the client computer and gaia.cs.umass.edu? What is it in the segment that identifies the segment as a SYN segment?

As per the screenshot given below, it is found that the
* sequence number - 0
* SYN segment  - 1


![syn seq](https://github.com/sabu4947/IP-Lab-Experiment-4-/assets/54542719/9920ee2b-c401-424a-ae1a-6fe18aa3949f)

d) What is the sequence number of the SYNACK segment sent by gaia.cs.umass.edu to the client computer in reply to the SYN? What is the value of the Acknowledgement field in the SYNACK segment? How did gaia.cs.umass.edu determine that value? What is it in the segment that identifies the segment as a SYNACK segment?

The sequence number of the SYNACK segment sent is 0.
The value of ACK in SYNACK segment is 1.


![seq ack](https://github.com/sabu4947/IP-Lab-Experiment-4-/assets/54542719/b8a3e17c-0cd6-40b8-961e-01778ac15d55)


If SYN & ACK packets have been sent then in the SYNACK segment both the SYN & ACK flags will be set to 1
The SYN,ACK flag identifies it is a SYNACK segment


![syn ack](https://github.com/sabu4947/IP-Lab-Experiment-4-/assets/54542719/a6511d98-c048-4768-990f-e30c9541c3eb)


e) What is the sequence number of the TCP segment containing the HTTP POST command? Note that in order to find the POST command, you’ll need to dig into the packet content field at the bottom of the Wireshark window, looking for a segment with a “POST” within its DATA field.

In order to find the SEQ number of the POST command , we need to see the SEQ number of the first transferred packet which had the data .


![seq](https://github.com/sabu4947/IP-Lab-Experiment-4-/assets/54542719/91841e53-f3d8-4f1a-89bd-68de9387e524)


f) Plot the RTT graph using Wireshark.


![Graph](https://github.com/sabu4947/IP-Lab-Experiment-4-/assets/54542719/b6f598ae-7841-40a1-95f1-beb123d8af27)


g). What is the length of each of the first six TCP segments (HTTP POST)?



















