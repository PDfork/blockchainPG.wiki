## 1) Distributed Optimization
Distributed Optimization Introduction

Large number of units with flexible power consumption are expected to be part of the future power system. Integration of a large number of flexible consumers in a smart contract requires a scalable power balancing strategy. We formulate the problem as an optimization problem to be solved repeatedly by the aggregator. To solve the large-scale control problem in real-time requires decomposition methods, because at some point the centralized problem can get too big which would make it harder to solve in real time, as controlling a large number of units in real-time requires fast evaluation of the control algorithm that coordinates the power consumption. Thus methods for solving this large-scale optimization problem in real-time must be developed. Needles to say that this centralized approach has other obvious drawbacks, like the confidentiality of the information of all the participants being at risk when kept at one place. This can lead to corruption and other forms of injustice. One form of this decomposition gives rise to what is known as distributed optimization. The method decomposes the problem into smaller sub-problems that can be solved in parallel, e.g., locally by each unit connected to an aggregator. The total power consumption is controlled through a negotiation procedure between all cooperating units and an aggregator that coordinates the over- all objective. For large-scale systems, this method is faster than solving the original problem and can be distributed to include an arbitrary number of units.

Each participating unit can communicate with a central entity to achieve the performance of the centralized  algorithm, i.e., a network-wide objective while keeping flexibility. The optimal value returned by the distributed optimization algorithm coincides with the optimal value of the minimization problem. The distributed optimization algorithm is based on the same cost function that is to be solved in the centralized case. Instead of solving one minimization problem, several iterations are performed at every time step, in which every participant minimizes only over its own control variables. The central entity communicates the aggregated performance output between the systems which can be thought of as prices given to each participant, and mathematically these would be the Lagrange multipliers that are used by the central entity to weight each central optimization for each participant. These prices would be updated until the optimum weights are reached, and these weights should then be used as prices for each participant in the smart contract 

### References:
[ (1) R. Halvgaard, L. Vandenberghe, N.K. Poulsen, H. Madsen and J. B. Jørgensen, “Distributed Model Predictive Control for Smart Energy Systems,” IEEE TRANSACTIONS ON SMART GRID, VOL. 7, NO. 3, pp.1675-1682, MAY 2016 ]
[ (2) P. Braun, L. Grüne, C. M. Kellett, S. R. Weller, and K. Worthmann,  “ Predictive Control of a Smart Grid: A Distributed Optimization Algorithm with Centralized Performance Properties,” IEEE 54th Annual Conference on Decision and Control (CDC), pp.5593-5598, December 15-18, 2015. Osaka, Japan ]




## 2) Blockchain




## 3) Case Study
Consider an industrial production complex where each individual plant exchanges the resources which can be Electricity,Fuel gas, steam and intermediates via networks;besides,the units keep their autonomy and each has its own model and constraints and also the economic performance indicator.
In the process industries,energy and also resource efficiency because of the economic reasons and the Carbon footprint are the central concern. In order to overcome these issues,the design of the plants is important, but the way that plants are operated can influence our network significantly as well,so a central entity that coordinates the individual decisions by issuing some global reference signals can be a solution.In our case study,the technique which is referred to as price-based method based on the Lagrangian decomposition is suggested
### 3.1) price-based Coordination.
In the price-based scheme the different units take part which can have the role of producers or consumers and there exists an auctioneer with the goal of finding the equilibrium price in different iterations dynamically based on the demand and supply responses of the units,so the coordinator evaluates the demand and supply of all the units for the certain price and if the supply of a certain good exceeds the demand, the coordinator will decrease the price of this good so by this way it provides the incentive to demand more and to supply less.Vice versa, if the demand is higher than the supply, the price is increased to encourage the units to increase supply or to demand less.

### 3.2) Price-based Coordination in Chemical Production Site
The different production plants(which belong to different companies) are combined to the production site which is set up with a central coordinator.Each plant is optimized by its own optimizer, and are strongly connected to the network of shared resources,which link the plants on the site.Because of the limited resources or no storage capacity, it is necessary to balance the quantities that are fed to or taken from the network. The central site management has only limited influence about the individual units and their local optimizers but it has this ability to adjust the transfer prices in each iteration for the shared resources in this distributed production site, so while the plants keep their autonomy,the central management can give incentives to change the individual operation in order to contribute to balanced networks in the production site.
In order to realize the price-based coordination, the optimization scheme is introduced in the [next part](https://github.com/PDfork/blockchainPG/wiki/2-General-Strategy) Furthermore,for obtaining further information and the reference [ S. Wenzel, R. Paulen, G. Stojanovski, S. Krämer, B. Beisheim, and S.
Engell, "Optimal resource allocation in industrial complexes by distributed
optimization and dynamic pricing," - Autom., vol. 64, no. 6, pp. 428-442, Jan. 2016.](https://www.degruyter.com/downloadpdf/j/auto.2016.64.issue-6/auto-2016-0003/auto-2016-0003.pdf)




