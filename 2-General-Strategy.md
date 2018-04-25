In this project we use blockchain technology to omit the third-party coordinator and therefore realize distributed coordination among the participants of the network.
A program code which is stored on the blockchain is used to perform the key computations of the network. The adherence of the correctness and of the coherency of the results of these computations are the main tasks fulfilled by the blockchain.
The blockchain technology ensures that the results cannot be changed by any individual party to their favor. Furthermore the data security and the anonymity of the participants is guaranteed since no individual institution holds sensitive data which could be exploited to someone's advantage.

In the following the general strategy will be stated which is used to utilize the blockchain technology for solving the tasks of price-based distributed optimization in integrated chemical production sites. Furthermore two technologies will be introduced which can be used to realize the desired functionalities in the scope of this project. 

## 1) Optimization Scheme
The global coordination of all factories is done by a code inside of the blockchain which is accessible by all factories individually. The access to the blockchain is done by a local interface which is connected to the global code (the coordinator). Each local interface computes its optimal state for the shared resources w.r.t the current transfer price. The new values are sent to the coordinator and after a global update the local interface receives the new transfer price. Therefore we can define following relations:

Decentralized blockchain code as the coordinator
Responsible for the update of the transfer price
Accessible by all local interfaces
Local interfaces as subsystems or nodes
Connected to the coordinator
Application for updating the states and receiving the transferred price


## 2) Used Technologies