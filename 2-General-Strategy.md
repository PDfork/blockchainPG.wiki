In this project we use blockchain technology to omit the third-party coordinator and therefore realize distributed coordination among the participants of the network.
A program code which is stored on the blockchain is used to perform the key computations of the network. The adherence of the correctness and of the coherency of the results of these computations are the main tasks fulfilled by the blockchain.
The blockchain technology ensures that the results cannot be changed by any individual party to their favor. Furthermore the data security and the anonymity of the participants is guaranteed since no individual institution holds sensitive data which could be exploited to someone's advantage.

In the following the general strategy will be stated which is used to utilize the blockchain technology for solving the tasks of price-based distributed optimization in integrated chemical production sites. Furthermore two technologies will be introduced which can be used to realize the desired functionalities in the scope of this project. 

## 2.1) Optimization Scheme
The overall goal of this optimization scheme is to find a method which can be used to realize the functionalities of [price-based coordination](https://github.com/PDfork/blockchainPG/wiki/1-Motivation) within blockchain technology.
In this use case of an integrated chemical production site with multiple subsystems (factories), a coordinating unit is needed to ensure a balance between production and consumption of the shared resources. 

By introducing the blockchain technology as a mean for the coordination, the general strategy is to use the blockchain itself as a global decentralized coordinator. The global coordination of all factories is done by a code inside the blockchain which is accessible by all factories individually. The access to the blockchain is done by a local interface which is connected to the global code. Each local interface computes its optimal state for the shared resources w.r.t the current transfer price. The new values are sent to the global code on the blockchain and after a global price computation the local interface receives the new transfer price. Therefore we can define following relations:

- Decentralized blockchain code as the coordinating entity
   - Responsible for the update of the transfer price
   - Accessible by all local interfaces
- Local interfaces as subsystems or nodes
   - Connected to the blockchain
   - Application for updating the states and receiving the transferred price

In the implemented scheme, the objective functions of each local optimizer are not solved in every update step but the values of the analytical solutions of the problems are computed and used in each iteration (see figure below). This fulfills the purpose of keeping the focus on the realization of the general coordination and keeping the project overseeable. The following optimization scheme is implemented in the obtained solutions:

1. Initialization of the shared resources and the transfer price λ
2. Computation of the analytical solution of the optimization problem of the subsystems
   - Getting the transfer price from the blockchain
   - Calculation of the new usage of the shared resources
   - Sending the new value to the blockchain
3. (optional) Check convergence or termination criterion
   - Go on if not met
   - Otherwise, end optimization scheme
4. Update by the optimization code on the blockchain
   - Check if all states are updated
   - If yes, compute the new transfer price and go to the next iteration (go back to step 2)

In the figure below a basic example for the implementation with three subsystems (nodes) and one shared resource is illustrated. The coordination algorithm consists of the price-update and the analytical solutions of each optimization problem of the factories.

![](https://github.com/PDfork/blockchainPG/blob/master/Ethereum/Schematics/NetworkStructureGeneral.svg)


## 2.2) Used Technologies

Although a huge variety of blockchain technologies is accessible by the general public, not all of them can be used to accomplish the tasks specified in 2.1).
The technologies which will be used in this project need to have the following specifications:
- The technology must be usable in an experimental and developmental environment without connection to any global network
- A high level of customizability is desired. The blockchain itself and the participants need to be modulated to fit to the needs of the project
- An appropriate documentation of the blockchain technology is favorable. Technical support and a large internet community working on the technology is preferable
- The use of the technology for developmental purposes needs to be free of charge

Taking these requirements into consideration, for the scope of this project the technologies [Ethereum](https://www.ethereum.org) and [Hyperledger](https://www.hyperledger.org) are chosen. The optimization scheme will be implemented in both technologies.

While Ethereum is a blockchain technology that gained a lot of attention due to becoming the second most popular blockchain behind Bitcoin, Hyperledger is a framework which was developed to enable the development of open-source blockchains.
In this project two approaches will be used to work on the task using Hyperledger: [Hyperledger Fabric](https://www.hyperledger.org/projects/fabric) and [Hyperledger Composer](https://www.hyperledger.org/projects/composer).

The variety of approaches to realize the price-based distributed optimization using blockchain technology enables examination of a huge realm of the blockchain landscape and avoids running into a decisive dead end during the conduct of the project.

