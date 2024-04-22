# Node Syncing 

when a node starts up it gets seed nodes pulls the other nodes that they are connected to and saves them in the server_list.json

## How does a new node become aware of the latest blockchain? 

New nodes are selected from the seed nodes. These seed nodes are stored in the seed_nodes.json file. Anytime the server startup happens, it will connect and download the chain from these servers.

- Get servers in seed_nodes.json
- Pull the wallets and blockchain data from these nodes
- Store these blocks on the database for each seed node
