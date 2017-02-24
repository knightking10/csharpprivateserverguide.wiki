
***
## A Supercell game private server is like a normal server. So here is its structure:  

`Server is a tcp socket server.`                   
`When a client connects, it sends some data to the server.That data is byte[] of packet.`              
`Server read that packet and responds some data to the server (another packet).`              
`That progress continues till client disconnects.`        
`Packets are like our communication. For example:`           
Client : Hello. Can i go in? (client sends login packet)  
Server : Yes. You have met our requirement (server responds with LoginOk packet)  
_or_ Server : Sorry. You can't go in because.... (server responds with LoginFailed packet)  
   
##How to write a private server in c#?  
WIP