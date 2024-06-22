# Node Syncing 

when a node starts up it gets seed nodes pulls the other nodes that they are connected to and saves them in the server_list.json

## How does a new node become aware of the latest blockchain? 

New nodes are selected from the seed nodes. These seed nodes are stored in the seed_nodes.json file. Anytime the server startup happens, it will connect and download the chain from these servers.

node sync 
- fetch all nodes in server_list.json
- send a message informing them about the new node 
- remote nodes broadcast the message 
- nodes have API to download chain 
- user can get chains from a trusted node 

## How does a new node know about the new wallets it's not aware of? 
The problem 
We have 10 nodes in a network, and there is about to be a new node
the new node gets the chains from node 4 because it trusts it. 
What if new wallets have been created within the period of downloading the chain
and when the new node spins up. This could be a 10-minute interval.
If this happens then Node 11 will not have the new wallet XXX that has been created, node 1-10 however, 
will have it.

Solution
every time a node broadcasts a transaction and the executing node does not have the wallet, we create the wallet and then get its network balance. We can assume the wallet exists because a broadcasting node will not 
broadcast non existing wallet. 


## Network discovery. How do new nodes tell the network about itself
- New node sends a message to its initial seed node in server_list.json
- receiving nodes take this info, save it and broadcast to other nodes
- receiving nodes that already have this new node kills the function and does not broadcast 

