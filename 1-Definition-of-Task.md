## Using the blockchain for distributed optimization
Many real world challenges can be formulated mathematically as general optimization problems. Optimizing the profits in a chemical parks where interconnected plants are operated by different companies, is an example with the variables being the sizes of the interconnecting streams. Nowadays this problem is typically solved with a single coordinator. This coordinator is a third party which gets information on the consumption/production of the shared resource from the different companies. The coordinator then computes the resulting price for the shared resource and broadcasts it to the companies which then again compute their consumption/production values. Problems of such structure can be solved using distributed optimization techniques such as Lagrangian decomposition, where the joint problem is solved by iterating between local optimization and a coordinated update of the exchange variables. This procedure is well known and depicted in the figure exemplarily with local model predictive controllers.
Due to issues e.g. concerning privacy or security this currently used solution is not favorable. In contrast to that a distributed optimization would solve the given issues. 
The idea in this project is to not have a single coordinator but to do the update of the exchange variables distributedly in all systems by using blockchain technology. Thus, the necessity of a trusted coordinator is removed while the remaining properties of the hierarchical scheme are still valid.
![](https://github.com/PDfork/blockchainPG/blob/master/GeneralProb.png)


### OBJECTIVE:
The objective of the project group is to use the given case study (including a Lagrangian based distributed optimization scheme) and existing blockchain technology to implement the coordinator of the optimization scheme as a smart contract.
### TASKS:
The task of this project group can be divided into the following tasks:
- Getting familiar with the blockchain technology
- Evaluating suitable blockchain frameworks
- Programming of the smart contracts (= code that runs on the blockchain)
- Executing the smart contracts on a test net
- Running the smart contracts on different nodes that simulate the different agents
- Tuning of blockchain properties