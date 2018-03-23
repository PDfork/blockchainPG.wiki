## 1) Architecture of the System
If we consider a chemical plant site with multiple factories, a coordinator is needed to ensure a balance between production and consumption of the shared resources. By introducing the blockchain technology as a mean for the coordination, the general strategy is to use the blockchain itself as a global decentralized coordinator. The global coordination of all factories is done by a code inside of the blockchain which is accessible by all factories individually. The access to the blockchain is done by a local interface which is connected to the global code (the coordinator). Each local interface computes its optimal state for the shared resources w.r.t the current transfer prize. The new values are sent to the coordinator and after a global update the local interface receives the new transfer prize. Therefore we can define following relations:
- Decentralized blockchain code as the coordinator
   - Responsible for the update of the transfer prize
   - Accessible by all local interfaces
- Local interfaces as subsystems or nodes
   - Connected to the coordinator
   - Application for updating the states and receiving the transfer prize

## 2) Optimization Scheme
In the implemented scheme not the real optimization problems are solved but the analytical solutions of the problems are computed (see figure below). This fulfills the purpose of keeping the focus on the realization of the general coordination and keeping the project overseeable.
The following optimization scheme is implemented in the obtained solutions:
1. Initialization of the shared resources and the transfer prize  
2. Local optimization of the subsystems  
   - Getting the transfer prize from the coordinator
   - Calculation of the new states
   - Sending the new states to the coordinator
3. (optional) Check convergence or termination criterion
   - Go on if not met
   - Otherwise, end optimization
4. Update by the coordinator
   - Check if all states are updated
   - If yes, compute the new transfer prize and increase the iteration (go back to step 2)

## 3) Basic Example
As a basic example for the implementation three factories were considered with one shared resource. The coordination algorithm consists of the price-update and the analytical solutions of each optimization problem of the factories. The whole structure can be seen in following figure:

![](https://github.com/PDfork/blockchainPG/blob/master/Ethereum/Schematics/NetworkStructureGeneral.svg)

The implementations in Ethereum and Hyperledger are designed according to this structure. The installations of the ready-to-use examples are explained on the wiki-pages [[3 Ethereum]] and [[4 Hyperledger]].