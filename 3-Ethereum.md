# Ethereum
In simple words, [Ethereum](https://www.ethereum.org/) is an open software platform based on blockchain technology that enables developers to build and deploy decentralized applications.

In this chapter, the explanation will be given on how to realize the optimization scheme explained in [2- General Strategy](https://github.com/PDfork/blockchainPG/wiki/2-General-Strategy) using Ethereum technology in a developmental environment.

## 1) Explanation of the used Frameworks and Applications


## **What is a smart contract?**
[Smart contract](https://blockgeeks.com/guides/smart-contracts/) is just a phrase used to describe computer code that can facilitate the exchange of money, content, property, shares or anything of value. When running on the blockchain a smart contract becomes like a self-operating computer program that automatically is  executed when specific conditions are met. Since smart contracts are stored on the blockchain they run exactly as programmed without any possibility of censorship, downtime, fraud or third party interference.
1. A contract which is written as a piece of code into the blockchain. Individuals are anonymous and the contract is the ledger.
2. If a triggering event like an expiration date or strike price is hit the contract executes itself according to the coded terms.
3. Regulators can use the blockchain to understand the activity in the market while the privacy of individual participants is ensured.
## What is a private testnet?
Typically, if one wants to trade assets using the Ethereum blockchain it is necessary to connect to the global Ethereum network. Since the nature of this project is purely developmental it is crucial to create an own private network which is independent of any outer influence. This is very useful if it is not needed to use public smart contracts and if the main focus is to develop an own project on the technology. Since the creator of the private network is the only one accessing the network the creator is responsible of validating all transactions and doing all the computational work. This makes development cheaper and easier as the ability is given to flexibly and individually control the execution of transactions on the blockchain.
## Some explanation of Nodejs, Truffle, TestRPC
...


## 2) Technical Requirements
### General Requirements
* [Ubuntu 16.04](https://www.ubuntu.com/download/desktop)
* A sufficiently powerful computer
* Internet access
### Install NodeJS
* `sudo apt-get -y update && sudo apt-get -y upgrade`
* `sudo apt-get -y install git curl npm nodejs`
Update to the latest version [here](https://askubuntu.com/questions/426750/how-can-i-update-my-nodejs-to-the-latest-version)
### Install Geth
1. Install necessary packages:
* `sudo apt-get install software-properties-common`
* `sudo add-apt-repository -y ppa:ethereum/ethereum`
* `sudo apt-get update`
* `sudo apt-get install ethereum solc`

### Installation of Truffle and TestRPC
Truffle Installation [here](http://www.techtonet.com/how-to-install-and-execute-truffle-on-an-ubuntu-16-04/) 

## 4) How to create a Network
### Node and Account Creation
2. Choose a folder to set up your network and nodes, in the following denoted as `{gethdir} `
3. Make some node folders `{node#}` before configuring the network 
4. Add accounts to the nodes by executing following command line in `{gethdir}`:
`geth --datadir {node#} account new`
5. Configure your network with Puppeth (comes with Geth >= 1.6)
* Referring to: https://modalduality.org/posts/puppeth/
6. Init your nodes with your` {testnet}.json` by typing foreach node:
* `geth --datadir {node#} init {testnet}.json`
Following flags could be added:` --networkid #` for specifying the network ID, `--port # `for specifying the port, `--nodiscover` disables automatic adding, `--maxpeers #` to limit the number of peers,` --rpc` enables the RPC interface and `--rpcport #` specifies the RPC port.
Note that the RPC flag is important for connecting to the web interface!
7. Once the nodes are initialized the servers can be started:
* `geth [flags]`: Starts the Geth server and displays information.
* `geth [flags] console`: Starts the server with a Javascript console, information will be displayed in between the commands.
* `geth [flags] attach ipc:{node#}/geth.ipc`: Attaches a console to an already running server.


Create the following directory structure and enter the EthereumTestNet directory.
EthereumTestNet
|-- node1
|-- node2
|-- node3

Create two accounts on different nodes. Passwords are not necessary for a local network.
$ geth --datadir node1 account new
$ geth --datadir node2 account new
$ geth --datadir node3 account new

geth will print out the address for each user, which is like an identifier. 


### Genesis File Creation
The genesis block is the start of the blockchain and the genesis.json is the file that defines it. It is like the “settings” of the blockchain. For example, the chain configuration, level of difficulty to mine blocks, etc.
Here, a new genesis file is created with puppeth.

$ puppeth
Please specify a network name to administer (no spaces, please)
> EthereumTestNet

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
> 0x{ADDR1}
> 0x{ADDR2}
> 0x{ADDR3}
> 0x<ENTER>

Which accounts should be pre-funded? (advisable at least one)
> 0x{ADDR1}
> 0x{ADDR2}
> 0x{ADDR3}
> 0x<ENTER>

Specify your chain/network ID if you want an explicit one (default = random)
> <ENTER>

Anything fun to embed into the genesis block? (max 32 bytes)
> <ENTER>

What would you like to do? (default = stats)
1. Show network stats
2. Save existing genesis
3. Track new remote server
4. Deploy network components
> 2

Which file to save the genesis into? (default = EthereumTestNet.json)
> <ENTER>

What would you like to do? (default = stats)
1. Show network stats
2. Save existing genesis
3. Track new remote server
4. Deploy network components
> <CTRL-C>


### Network Creation using Truffle
sth here

## 5) How to Deploy a new SmartContract
(maybe:) General Structure of smart contracts
while files need to be changed in the truffle folder structure

***


## 3) Ready-To-Use Examples
### Auxiliary Scripts
* Initialize and set up the network by using the two **init** and **start** shell scripts:
* `bash init.sh`
* `bash start.sh`
### SumWebApp
**Step by step**:
1. Download with wget https://github.com/PDfork/blockchainPG/blob/master/Ethereum/SumWebApp/Summation.tar.gz and unzip the Summation.tar.gz with tar -zxvf Summation.tar.gz
2. Run first the development network of truffle with `truffle develop` inside of the Summation folder.
3. Run in another terminal the web server with `npm run dev` also inside of the Summation folder.
4. Deploy the contracts by typing in the development terminal of truffle `deploy`
5. Now you can access the webinterface at http://localhost:8080

### The Closed Loop of Distributed Optimization
sth here



