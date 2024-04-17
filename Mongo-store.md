Mongo Store

We have alternative storage, aside from the default kv store where we store all blocks and chaines. The reason for this is to make sure that we allow users who cannot run dedicated servers can participate in the network. Some users want to use a shared platform which is mostly free. 
We do not change anything other than the place our block chain data is stored.

We have a MONGODB_ON switch which takes 0 or 1 string in the .env config file. This helps the node know what to use to store data. Currently these are the two ways to persist a chain. (Mongo, and our in built KV). We may add other options later. 


In the model's module, db.rs, we have a static variable that holds the db connection data
static DB_SERVICE:OnceCell<MongoService> = OnceCell::new();
We use one cell to make sure we handle null instances. 


In the blockchain module we have Wallet service in mongo_store.rs file.This acts as a repository to communicate with the MongoDB database. 
