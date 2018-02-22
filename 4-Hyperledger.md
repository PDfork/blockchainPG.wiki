https://www.ibm.com/developerworks/cloud/library/cl-top-technical-advantages-of-hyperledger-fabric-for-blockchain-networks/fig1.png


Hyperledger Fabric…

Or just Fabric is a flagship implementation of a Hyperledger blockhain framework and was a first project that changed the status from Incubation to Active. It is an open-source initiative, it is under active development and has a very good support. There is no secret that Hyperledger Fabric targets enterprises, so it actually started and contributed by such big player as IBM. I encourage you to check the Fabric architecture document — they provide really good overview.
Distributed ledger

Fabric lives under the umbrella of Hyperledger project, which support collaborative development of distributed ledgers.

Distributed ledger is a peer-to-peer network, where each node maintains a copy of a ledger state. Ledger state is a storage of all transaction that took place in the network. A transaction cannot be modified later, therefore we often talk about immutability of the distributed ledger.

For consistency support (each node in the network must store same transaction in the same order) we need a special mechanism called consensus. It keeps transactions synchronous in the network.
Fabric specialties

Hyperledeger Fabric is a private and permissioned blockchain and has no crypto-currency, so nobody pays for any transaction. In public blockchain everybody can join the network, in Fabric, in opposite, members enrolled through a Membership Service Provider.

Instead of using Proof-Of-Work to ensure consensus, Fabric offers a pluggable architecture, where you can define consensus algorithm yourself. Below we will use most simple implementation — SOLO, where we have only one consenter for a chain that receives transactions, orders them and forms blocks to write into the ledger.

You can have several channels in one blockchain network, allowing a group of participants creation of a separate ledger of transactions that are not visible to other members of the network.

For support of the consistent and automated update of the ledger state Hyperledger Fabric introduces Smart Contracts. They can be written, theoretically, in any language and allow changing of certain aspects of transactions automatically. For the moment only Go is well supported to program the contracts. Such program is called chaincode.

Note: Hypeledger association just announced an official release of Fabric version 1.0, which brings significant improvements.
Endorsement

One special thing about Fabric is the endorsement process. Any transaction, initiated by a client application, must be endorsed. A client application generates a transaction proposal and send it for validation to endorsement peer(s) of its choice.

The endorsing peers verify (1) that the transaction proposal is well formed, (2) it has not been submitted already in the past, (3) the signature is valid, and (4) that the submitter is properly authorized to perform the proposed operation on that channel (e.g. writing into the channel). The endorsing peers take the transaction proposal inputs as arguments to the invoked chaincode’s function. The chaincode is executed against the current ledger state to produce transaction results including a response value, read and write sets. No updates are made to the ledger at this point. The set of these values, along with the endorsing peer’s signature and a YES/NO endorsement statement is passed back as a “proposal response” to the client application.

The client application check whether the validation was successful, check the signature of endorsing peer(s) and only then a transaction goes for execution. Here is a graphical explanation (taken from IBM site) of the process: