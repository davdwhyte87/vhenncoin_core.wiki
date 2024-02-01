
# Networking 
The primary network layer is TCP. Messages should be sent as text 

Message format:
1. Action name eg "CreateWallet"
2. Message
3. Message signature 
4. Sender Public key 
5. IsBroadcasted switch (0 or 1)

These messages are separated with a new line "\n"
 Example message : "CreateWallet \n {"WalletName":"Kile"} \n "Huuidnnfxxxxxx" \n "MMuixXxxxxxx" \n 0"

## The need for HTTP interface 
Some hosting platforms will not give validators an IP address, so they need to have an HTTP server 
When a node is started, an HTTP network is setup and listening for requests but this runs on another thread. 
This behavior can be configured "HTTP_SERVER" 

