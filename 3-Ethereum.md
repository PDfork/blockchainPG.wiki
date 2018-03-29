In simple words, [Ethereum](https://www.ethereum.org/) is an open software platform based on blockchain technology that enables developers to build and deploy decentralized applications.

In this chapter, the explanation will be given on how to realize the optimization scheme explained in [General Strategy](https://github.com/PDfork/blockchainPG/wiki/2-General-Strategy) using Ethereum technology in a developmental environment.

## 1) Explanation of the used Frameworks and Applications


### **What is a smart contract?**
[Smart contract](https://blockgeeks.com/guides/smart-contracts/) is just a phrase used to describe computer code that can facilitate the exchange of money, content, property, shares or anything of value. When running on the blockchain a smart contract becomes like a self-operating computer program that automatically is  executed when specific conditions are met. Since smart contracts are stored on the blockchain they run exactly as programmed without any possibility of censorship, downtime, fraud or third party interference.
1. A contract which is written as a piece of code into the blockchain. Individuals are anonymous and the contract is the ledger.
2. If a triggering event like an expiration date or strike price is hit the contract executes itself according to the coded terms.
3. Regulators can use the blockchain to understand the activity in the market while the privacy of individual participants is ensured.
### What is a private testnet?
Typically, if one wants to trade assets using the Ethereum blockchain it is necessary to connect to the global Ethereum network. Since the nature of this project is purely developmental it is crucial to create an own private network which is independent of any outer influence. This is very useful if it is not needed to use public smart contracts and if the main focus is to develop an own project on the technology. Since the creator of the private network is the only one accessing the network the creator is responsible of validating all transactions and doing all the computational work. This makes development cheaper and easier as the ability is given to flexibly and individually control the execution of transactions on the blockchain.
### Why using Nodejs, Truffle, Puppeth and Geth?
First of all we want to deploy a private test network with Ethereum and currently the best option is to use Go-Ethereum (geth). For deploying a network with geth, a configuration file (also called genesis file) in JSON format is needed which can be created easily with the Puppeth command-line interface wizard. If the network is running and some nodes are created, the smart contract needs to be deployed on the blockchain which is a tedious work if done manually. For that reason [Truffle](http://truffleframework.com/) simplifies the process of deploying a contract. Also it delivers a structure to create easily a DApp or webinterface. The webpack of Truffle creates a structure for the project for almost automatically deploy the contract and run the webinterface with simple commands. With the webinterface [Nodejs](https://nodejs.org/en/) comes into play. It's a javascript runtime which contains open source libraries that are needed for the connection to the blockchain and the smart contract. With these tools the implementation of the basic example explained before gets easier. In the following section the specific steps to install everything are explained.


## 2) Technical Requirements
### General Requirements
* [Ubuntu 16.04](https://www.ubuntu.com/download/desktop)
* A sufficiently powerful computer
* Internet access
### Installation of NodeJS
* `sudo apt-get -y update && sudo apt-get -y upgrade`
* `sudo apt-get -y install git curl npm nodejs`
Update to the latest version [here](https://askubuntu.com/questions/426750/how-can-i-update-my-nodejs-to-the-latest-version)
### Installation of Solidity and Geth
1. Install necessary packages:
* `sudo apt-get install software-properties-common`
* `sudo add-apt-repository -y ppa:ethereum/ethereum`
* `sudo apt-get update`
* `sudo apt-get install ethereum solc`

### Installation of Truffle and TestRPC
Truffle Installation [here](http://www.techtonet.com/how-to-install-and-execute-truffle-on-an-ubuntu-16-04/) 

## 3) Network Creation
### Account Creation
1. Choose a folder to set up your network and nodes, in the following denoted as `{gethdir} `
2. Make the desired amount of node folders `{node#}` before configuring the network 
3. Add accounts to the nodes by executing following command line in `{gethdir}`:
`geth --datadir {node#} account new`

### Genesis File Creation
The genesis block is the start of the blockchain and the genesis.json is the file that defines it. It is like the “settings” of the blockchain. For example, the chain configuration, level of difficulty to mine blocks, etc.
Here, a new genesis file is created with puppeth (which comes automatically with Geth1.6):

$ puppeth
Please specify a network name to administer (no spaces, please)
> TestNet

What would you like to do? (default = stats)
1. Show network stats
2. Configure new genesis
3. Track new remote server
4. Deploy network components
> 2

Which consensus engine to use? (default = clique)
1. Ethash - proof-of-work
2. Clique - proof-of-authority
> 2

How many seconds should blocks take? (default = 15)
> 10

Which accounts are allowed to seal? (mandatory at least one)

(addresses from the account creation above, replace with your own)
* > 0x{ADDR1}
* > 0x{ADDR2}
* > 0x{ADDR3}
* > 0x(ENTER)

Which accounts should be pre-funded? (advisable at least one)
* > 0x{ADDR1}
* > 0x{ADDR2}
* > 0x{ADDR3}
* > 0x(ENTER)

Specify your chain/network ID if you want an explicit one (default = random)
> (>ENTER)

Anything fun to embed into the genesis block? (max 32 bytes)
> (>ENTER)

What would you like to do? (default = stats)
1. Show network stats
2. Save existing genesis
3. Track new remote server
4. Deploy network components
> 2

Which file to save the genesis into? (default = TestNet.json)
> (>ENTER)

What would you like to do? (default = stats)
1. Show network stats
2. Save existing genesis
3. Track new remote server
4. Deploy network components
> (>CTRL-C)

### Node Creation
1. Init your nodes with your` {TestNet}.json` by typing for each node:
* `geth --datadir {node#} init {TestNet}.json`
Following flags should be added:` --networkid #` for specifying the network ID, `--port # `for specifying the port, `--nodiscover` disables automatic adding, `--maxpeers #` to limit the number of peers,` --rpc` enables the RPC interface and `--rpcport #` specifies the RPC port.
Note that the RPC flag is important for connecting to the web interface!
2. (optional) Check if the system is functional by trying to run it:
* `geth [flags]`: Starts the Geth server and displays information.
* `geth [flags] console`: Starts the server with a Javascript console, information will be displayed in between the commands.
* `geth [flags] attach ipc:{node#}/geth.ipc`: Attaches a console to an already running server.

## 4) Web Application with Truffle
For the web application the webpack from Truffle is used. It can be installed in any directory via the command `truffle unbox webpack`.   
The structure of the directories is following:   
- `/app`: Location for the webinterface (Javascript application and HTML/CSS webpage)   
- `/contracts`: Location for the Solidity smart contracts   
- `/migrations`: Skripts for the deployment of the contracts   
- `/test`: Location for scripts testing the contracts

For further knowlegde please visit the site of the [Truffle Framework](http://truffleframework.com). To use our ready-to-use example, please download it [here](https://github.com/PDfork/blockchainPG/raw/master/Ethereum/EthCoord/EthCoord.zip) and unzip it somewhere.
### Deploying a smart contract
Before the contract can be deployed, one must assure that the parameters of the network connection are right. They can be edited in the file `truffle.js`. There must be created a connection, now called `ethcoord`, to specify the correct settings. The `truffle.js`-file should look like this:   
```
module.exports = {
  networks: {
    ethcoord: {
      host: 'localhost', // Host of your network (Either 'localhost' or some IP address)
      port: 8545, // Port through which the network can be accessed
      network_id: '*' // Match any network ID with '*' or enter the ID of the network specifically
    }
  }
}
```
If the contract is ready for the deployment and the network is running then run following command in the base directory of the Truffle webpack: `truffle deploy --live ethcoord`
### Programming the Webinterface
The structure of the `app.js`-file is divided into following parts:
- Import of the libraries needed
- Declaration of the contract instances and variables
- The `window.App` structure that is devided into functions in which the logic of the application is programmed
- The `window.addEventListener` which can handle several events, the default is the loading of the page which ensures a connection to the Ethereum network over a specified port
### Running the Application
To run the application each node needs to start their webapplications which is done by following command in the according base directory: `npm run dev`   
This will pack your application together and run the webpage under the specified settings. The webpage can then be accessed by the default link http://localhost:8080 or by its increments 8081, 8082 and so on, if you run multiple webpacks on one machine. But this will be also displayed in each console where you run the command.


## 5) Ready-To-Use Examples
### Auxiliary Scripts
Initialize and set up a network with 3 nodes by using the two **init** and **start** shell scripts. These scripts can be executed by typing:   
- `bash init.sh`   
Initializes the network and for reinitialization just delete the directories **chaindata** and **lightchaindata**, make sure that the previous accounts are kept and rerun the **init.sh** script.    
- `bash start.sh`   
Starts the networks in different consoles. Check the bootnode information, if the nodes are not connected properly.
### SumWebApp
This application shows how to call a function of the smart contract via the webinterface with a simple summation example.
1. Download it [here](https://github.com/PDfork/blockchainPG/raw/master/Ethereum/Additional/SumWebApp/Summation.tar.gz) and unzip the Summation.tar.gz with `tar -zxvf Summation.tar.gz`
2. Run first the development network of truffle with `truffle develop` inside of the Summation folder.
3. Run in another terminal the web server with `npm run dev` also inside of the Summation folder.
4. Deploy the contracts by typing in the development terminal of truffle `deploy`
5. Now you can access the webinterface at http://localhost:8080

### The Closed Loop of Distributed Optimization
This examples is the final result of the realization of the distributed optimization in Ethereum.
It can be downloaded here (add a link).

1. Create a network with 3 nodes as explained above and start it up using the **start.sh** script. 3 consoles will open.
2. Enter the passwords defined for the nodes (alternatively: What about the password script?)
3. Open a terminal in the Node1 folder and type `truffle deploy`. The smart contracts will be compiled and written onto the blockchain.
4. Open 3 terminals in the Node# folders and type `npm run dev` in each of them. Now the HTML-Interfaces will be accessible.
5. Open a webbrowser and open the following webpages:   
http://localhost:8080   
http://localhost:8081   
http://localhost:8082
6. Now the system is fully functional and can be used.


## 6) Troubleshooting
1. Issue: *Block exceeds Gas Limit*   
Reinitialize the geth network by deleting from each node the chaindata directories and initialize it again by the `init.sh` script.
2. Issue: *Connection to the Smart Contract is not working*   
Check your port settings and make sure that the smart contract is deployed and that enough gas is given for calling the smart contract functions.
3. Issue: *Truffle and/or NPM commands are not working*   
Install again NPM and/or Truffle in the used directory.
