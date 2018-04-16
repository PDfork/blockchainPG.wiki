## 1) Architecture of the System
### Price-based Distributed Optimization in The Integrated Chemical Production-Site
If we consider an integrated chemical production site with multiple subsystems (factories), a coordinator is needed to ensure a balance between production and consumption of the shared resources. The technique of price-based coordination has been identified as a promising candidate for realizing of distributed management in process systems.This way the coordinator stimulates (or discourages) the production (or consumption) of the shared resources by individual units.By iterative price setting,the coordinator then steers the individually optimal decisions of the subsystems towards the balance of the shared resources. 
![](https://github.com/PDfork/blockchainPG/blob/master/Ethereum/Schematics/coordinator.JPG)

### Centralized Network in Chemical site
Central device (coordinator) contains all the network resources,so a single point failure leads to make the entire network fall down. furthermore, from the security aspect,it can be way easier to attack a single point which is considered as the coordinator;as a result one possibility to overcome these issues is to apply the decentralized network like blockchain to our site.
### Decentralized Network (blockchain)
By introducing the blockchain technology as a mean for the coordination, the general strategy is to use the blockchain itself as a global decentralized coordinator. The global coordination of all factories is done by a code inside of the blockchain which is accessible by all factories individually. The access to the blockchain is done by a local interface which is connected to the global code (the coordinator). Each local interface computes its optimal state for the shared resources w.r.t the current transfer price. The new values are sent to the coordinator and after a global update the local interface receives the new transfer price. Therefore we can define following relations:
- Decentralized blockchain code as the coordinator
   - Responsible for the update of the transfer price
   - Accessible by all local interfaces
- Local interfaces as subsystems or nodes
   - Connected to the coordinator
   - Application for updating the states and receiving the transferred price

## 2) Optimization Scheme
In the implemented scheme, the objective functions according to each local optimizer for each unit are not solved,but the analytical solutions of the problems are computed and used in each iteration (see figure below). It fulfills the purpose of keeping the focus on the realization of the general coordination and keeping the project overseeable.
The following optimization scheme is implemented in the obtained solutions:
1. Initialization of the shared resources and the transferred price (lambda)
2. Local optimization of the subsystems  
   - Getting the transferred price  from the coordinator
   - Calculation of the new usage of the shared resources
   - Sending the new value to the coordinator
3. (optional) Check convergence or termination criterion
   - Go on if not met
   - Otherwise, end optimization
4. Update by the coordinator
   - Check if all states are updated
   - If yes, compute the new transferred price and go to the next iteration (go back to step 2)

## 3) Basic Example
As a basic example for the implementation three factories were considered with one shared resource. The coordination algorithm consists of the price-update and the analytical solutions of each optimization problem of the factories. The whole structure can be seen in following figure:

![](https://github.com/PDfork/blockchainPG/blob/master/Ethereum/Schematics/NetworkStructureGeneral.svg)

The implementations in Ethereum and Hyperledger are designed according to this structure. The installations of the ready-to-use examples are explained on the wiki-pages [[3 Ethereum]] and [[4 Hyperledger fabric]].