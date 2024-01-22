# Tranasfer 

Transfer handler takes in any request from external sources and calls on the Transfer code impl in the blockchain module


- get the last block of sender S and receiver R
- check if S has the right balance 
- Create a new block for S and R 
- Start transaction for the new blocks 

Balance 
- get last block 
- read balance value 


Transactions
transactions are nested saves to the kv store. 

S(a,b,c) 
loop through the saves and write a b and c, if any fails, delete the write
Writes are new blocks and happen in new files. This is the rollback mechanism


