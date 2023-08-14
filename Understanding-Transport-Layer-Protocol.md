
                                                                 TCP 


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

![rtt](https://github.com/sabu4947/IP-Lab-Experiment-4-/assets/54542719/89c0f018-b8bc-41f0-b305-d320bd2233f9)



g.) What is the length of each of the first six TCP segments (HTTP POST)?

The length of first 6 TCP packet segments are 565, 1460, 1147,892, 892, 892

![http post length](https://github.com/sabu4947/IP-Lab-Experiment-4-/assets/54542719/701f9ce8-71e8-4db9-9489-4a0d11bb8898)


h) Are there any retransmitted segments in the trace file? What did you check for (in the trace) in order to answer this question?

Once we have the "TCP.ANALYSIS.RETRANSMISSION" filter applied, we can begin to see how many retransmissions we’re seeing in the trace.

![tcp retransmission](https://github.com/sabu4947/IP-Lab-Experiment-4-/assets/54542719/b87d7669-63d1-47e4-90fe-5a44141f3e7a)

![14082023](https://github.com/sabu4947/IP-Lab-Experiment-4-/assets/54542719/435f34e5-f99f-4868-982b-eb29c57ac1bf)

The sequence numbers are increasing, so there is no retransmitted segments



I) What is the throughput (bytes transferred per unit time) for the TCP connection? Explain how you calculated this value.

Throughput = Total amount of data transferred / Total amount of time

The final value of ACK packet is 164091 , so the total amount of data transferred is 164091


![throughput](https://github.com/sabu4947/IP-Lab-Experiment-4-/assets/54542719/c02862ec-9d52-401c-9c55-5a0f32abc322)


Time of first packet since reference is 0.026477000


![time since first packet](https://github.com/sabu4947/IP-Lab-Experiment-4-/assets/54542719/68ed9bdd-127e-427d-b61c-001db8a7d35b)


Time of last packet since reference is 5.455830000


![time since last packet](https://github.com/sabu4947/IP-Lab-Experiment-4-/assets/54542719/71a91c33-45b4-422d-91a6-198a9f7fef73)

Throughput = 164090/(5.455830000 – 0.026477000)
 
           = 302222 bytes => 30 kilobytes per second




                                                                 UDP


j) Select one UDP packet from your trace. From this packet, determine how many fields the are in the UDP header. Name these fields

   There are 4 fields in UDP header


![udp 1](https://github.com/sabu4947/IP-Lab-Experiment-4-/assets/54542719/20781f77-73cb-4e41-bef8-02b91e15785a)


k) By consulting the displayed information in Wireshark’s packet content field for this packet, determine the length (in bytes) of each of the UDP header fields.

To calculate the length(in bytes), Actual Length - UDP payload(in bytes) 58-50 = 8


![Screenshot 2023-08-11 221036](https://github.com/sabu4947/IP-Lab-Experiment-4-/assets/54542719/5092621f-89ce-4b50-8206-971084a9d2ad)


![11-08](https://github.com/sabu4947/IP-Lab-Experiment-4-/assets/54542719/6f3e697c-1c84-41a5-9b7a-b37cf66439b5)



m) What is the protocol number for UDP? Give your answer in both hexadecimal and decimal notation.

   Solution;

   The protocol number for UDP is 17.
   In hexadecimal it is 0x11.

![udp protocol1](https://github.com/sabu4947/IP-Lab-Experiment-4-/assets/54542719/27efe53e-857a-49c0-ba35-ca6271093bdc)


![udp protocol2](https://github.com/sabu4947/IP-Lab-Experiment-4-/assets/54542719/30471e0f-6c41-4972-9cf6-d60a3295fc28)



n) Examine a pair of UDP packets in which your host sends the first UDP packet and the second UDP packet is a reply to this first UDP packet. (Hint: for a second packet to be sent in response to a first packet, the sender of the first packet should be the destination of the second packet). Describe the relationship between the port numbers in the two packets.


When 4334 is the source port, the destination port is 161 in request. To be precise, it is the vice versa.


![port numbers](https://github.com/sabu4947/IP-Lab-Experiment-4-/assets/54542719/3fdcf0db-6324-4ac8-bdbb-7686b9803577)





























