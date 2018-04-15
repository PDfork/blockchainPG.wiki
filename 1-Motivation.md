## 1) Distributed Optimization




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




