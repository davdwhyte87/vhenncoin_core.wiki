# Node Syncing 

when a node starts up it gets seed nodes pulls the other nodes that they are connected to and saves them in the server_list.json

## How does a new node become aware of the latest blockchain? 

New nodes are selected from the seed nodes. These seed nodes are stored in the seed_nodes.json file. Anytime the server startup happens, it will connect and download the chain from these servers.

node sync 
- seed_node.json in config or 10% of the network
- read sead 
- send a message to get their wallet list
- do consensus on this wallet list to build an actual truthful wallet list
- for each of the wallets, get the last block 

