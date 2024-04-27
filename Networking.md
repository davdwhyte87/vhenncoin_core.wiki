
# Networking 
The primary network layer is TCP. Messages should be sent as text. We have added support for HTTP connections. 


- 0 = **Action name**(GetWalletBalance etc..)
- 1 =  **Data** ( {"address":"xxxxxxxx", "wallet_type":"0"}  for example or "UIOJNDJNKABA 988 u#*udCAHOUI Y (&*Y@YFIHudhjkdssdkjsb yt8uygbshbdf" for encrypted data)
- 2= **Message Signature**
- 3 =**Sender Node public key** 
- 4 = is_broadcasted? This is either 0 or 1 string. It lets the server know if this is a client request or broadcast. 

**Message format for response**
- 0 - Response code
- 1 - Message
- 2 - Data 


**Response codes**
0 = Error
1 = Success
2 = Background exchange message

These messages are separated with a new line "\n"
 Example message : "CreateWallet \n {"WalletName":"Kile"} \n "Huuidnnfxxxxxx" \n "MMuixXxxxxxx" \n 0"

## The need for HTTP interface 
Some hosting platforms will not give validators an IP address, so they need to have an HTTP server 
When a node is started, an HTTP network is setup and listening for requests but this runs on another thread. 
This behavior can be configured as "HTTP_SERVER" 

