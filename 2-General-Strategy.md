In this project we use blockchain technology to omit the third-party coordinator and therefore realize distr


By introducing the blockchain technology as a mean for the coordination, the general strategy is to use the blockchain itself as a global decentralized coordinator. The global coordination of all factories is done by a code inside of the blockchain which is accessible by all factories individually. The access to the blockchain is done by a local interface which is connected to the global code (the coordinator). Each local interface computes its optimal state for the shared resources w.r.t the current transfer price. The new values are sent to the coordinator and after a global update the local interface receives the new transfer price. Therefore we can define following relations:

Decentralized blockchain code as the coordinator
Responsible for the update of the transfer price
Accessible by all local interfaces
Local interfaces as subsystems or nodes
Connected to the coordinator
Application for updating the states and receiving the transferred price
## 1) Optimization Scheme


## 2) Implementation in Ethereum


## 3) Implementation in Hyperledger