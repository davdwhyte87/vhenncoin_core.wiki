

Concurrency
We need to ensure that the servers can handle multiple writes to database files. Here is our approach. 

1. Data is stored as logs and the latest log contains the latest data. Data is stored as blocks and a wallet contains a chain of these blocks. 
2. server cannot write directly to data file eg. chain.bin
3. every write creates a new file with the new block {Date}-chain.bin
4. a scheduler runs every 10 seconds and merges all the temporary files {Date}-chain.bin into one file chain.bin

scheduler steps :
- get all files in data dir 
- if the filename starts with # get the block in it 
- sort all the fetech blocks in order of their created date 
- get the chain from chain.bin and append the new blocks
- write the new chain to chain.bin


When reading from the DB:
- if there are any files that start with #
- get the one with the latest date 
- return the block 


# Primary DB support 
The primary DB support for kuracoin is now redb, a kv stre written in rust. 
