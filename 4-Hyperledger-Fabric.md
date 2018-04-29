## Hyperledger
Hyperledger is an open-source collaborative effort created to advance cross-industry blockchain technologies. It is a global collaboration, hosted by The Linux Foundation, including leaders in finance, banking, Internet of Things, supply chain, manufacturing, and technology. These 185+ members and 8 ongoing projects, including [Hyperledger Fabric](https://www.hyperledger.org/hyperledger-fabric-1-0) and [Hyperledger Composer](https://www.hyperledger.org/projects/composer), work in concert to create an open, standardized and enterprise-grade distributed ledger framework and code base.

In this chapter, the explanation will be given on how to realize the optimization scheme explained in [General Strate](https://github.com/PDfork/blockchainPG/wiki/2-General-Strategy) using Hyperledger Fabric technology in a developmental environment.

### 4.1) Key concept

#### Anchor Peer
A peer node on a channel that all other peers can discover and communicate with. Each Member on a channel has an anchor peer (or multiple anchor peers to prevent a single point of failure), allowing for peers belonging to different Members to discover all existing peers on a channel.

#### Chaincode
Chaincode is the term for smart contracts for the hyperledger framework, running on a ledger, to encode assets and the transaction instructions (business logic) for modifying the assets.

#### Channel
A channel is a private blockchain overlay on a Fabric network, allowing for data isolation and confidentiality. A channel-specific ledger is shared across the peers in the channel, and transacting parties must be properly authenticated to a channel in order to interact with it. Channels are defined by a Configuration-Block.

#### Concurrency Control Version Check(CCVC)
Concurrency Control Version Check is a method of keeping state(i.e. more data on the blockchain) in sync across peers on a channel. Peers execute transactions in parallel, and before committing to the ledger, peers check that the data read at execution time has not changed. If the data read for the transaction has changed between execution time and commitment time, then a Concurrency Control Version Check violation has occurred, and the transaction is marked as invalid on the ledger and values are not updated in the state database.

#### Consensus
A broader term overarching the entire transactional flow, which serves to generate an agreement on the order and to confirm the correctness of the set of transactions constituting a block.

#### Current State
The current state of the ledger represents the latest values for all keys ever included in its chain transaction log. Peers commit the latest values to ledger current state for each valid transaction included in a processed block. Since current state represents all latest key values known to the channel, it is sometimes referred to as World State. Chaincode executes transaction proposals against current state data.

#### Fabric-ca
Fabric-ca is the default Certificate Authority component, which issues certificates to network member organizations and their users. The CA issues one root certificate (rootCert) to each member, one enrollment certificate (eCert) to each authorized user, and a number of transaction certificates (tCerts) for each eCert.

#### Leading Peer
Each member can own multiple peers on each channel that it subscribes to. One of these peers serves as the leading peer for the channel, in order to communicate with the network ordering service on behalf of the member. The ordering service “delivers” blocks to the leading peer(s) on a channel, who then distribute them to other peers within the same member cluster.

More details recommended to read:

[Fabric Sample Network](https://github.com/PDfork/blockchainPG/blob/master/Hyperledger/Fabric/Fabric%201.0%20Sample%20network.md)

[Structure of Fabric](https://github.com/PDfork/blockchainPG/blob/master/Hyperledger/Fabric/Structure%20of%20Fabric.md)


### 4.2) Technical Prerequisite 
According to the official website of Fabric, the followings are prerequisites for installing the required development tools:

    Operating Systems: Ubuntu Linux 14.04 / 16.04 LTS (both 64-bit), or Mac OS 10.12
    Docker Engine: Version 17.03 or higher
    Docker-Compose: Version 1.8 or higher
    Node: 8.9 or higher (note version 9 is not supported)
    npm: v5.x
    git: 2.9.x or higher
    Python: 2.7.x
    Go 1.9+ installation
    A code editor of your choice, we recommend VSCode

[Short introduction about Docker](https://github.com/PDfork/blockchainPG/blob/master/Hyperledger/Fabric/Docker.md)
    
#### 4.2.1) Curl

##### Step 1：Check which version is the latest

[Official Website for curl](https://curl.haxx.se/download.html)

##### Step 2: Change the 7.52.1 to the latest version number 

```
$ wget https://curl.haxx.se/download/curl-7.52.1.tar.gz

$ tar -xvf curl-7.52.1.tar.gz

$ cd curl-7*

$ ./configure --with-ssl

$ make

$ sudo make install

```

#### 4.2.2) Docker-ce && Docker-Compose

##### Step 1: Install Docker

[Official Website for Docker installed in Ubuntu](https://docs.docker.com/engine/installation/linux/docker-ce/ubuntu/#prerequisites)

##### Step 2: Check the version if it is the required

```
$ docker --version

$ docker-compose --version
```

#### 4.2.3) Install Go

##### Step 1: Install go

```
$ sudo add-apt-repository ppa:gophers/archive

$ sudo apt update

$ sudo apt-get install golang-1.9-go

This will give you the latest version of go
$ snap install --classic go
```

##### Step2: Check the version if it is the required

```
$ go version
```
the newest is 1.9.2

##### Step 3: Set the correct gopath

```
$ sudo gedit ~/.profile
```

Then add the following lines in the end of the file:

```
export PATH=$PATH:/usr/local/go/bin
export GOPATH=/opt/gopath
```

To get the path useful, you need to run the following command as well:

```
$ source ~/.profile
```

To check if the path really work:

```
$ echo $PATH
```

#### 4.2.4）Node.js Runtime and NPM

##### Step 1: Install nodejs & npm

```
$ curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -

$ sudo apt-get install -y nodejs

$ sudo apt-get install -y build-essential
```

##### Step 2: Check the version if it is the required

```
$ node -v

$ npm -v
```

 ## Installation of Hyperledger Fabric V1.0
   Now that we have installed all Technical Prerequisite, we can compile and install fabric. First, clone fabric repo.
```
$ mkdir -p $GOPATH/src/github.com/hyperledger/

$ cd $GOPATH/src/github.com/hyperledger/ 

$ git clone https://github.com/hyperledger/fabric.git
```
```
$ cd fabric

$ git reset --hard 5fb31ddd24d6441b0d499b9bb211632800044512

```
   Compile and install fabric
```
$ make
```
   Verification by running end to end test
```
$ cd examples/e2e_cli/ && ./network_setup.sh up
```
   On successful installation of fabric, we should see the following output as a result of above command execution.

       All GOOD, End-2-End execution completed 

```
 _____   _   _   ____            _____   ____    _____
| ____| | \ | | |  _ \          | ____| |___ \  | ____|
|  _|   |  \| | | | | |  _____  |  _|     __) | |  _|
| |___  | |\  | | |_| | |_____| | |___   / __/  | |___
|_____| |_| \_| |____/          |_____| |_____| |_____|

```
### 4) Development Environment Using Hyperledger Fabric 

 To start a development environment, we need to perform the following tasks:
1. Create genesis block for the orderer. 
2. Start the orderer. 
3. Start the peer. 
4. Create channel configuration transaction and create a channel on orderer. 
5. Join the peer to the created channel. 
6. Compile the chaincode and start executing. 
7. Install and Instantiate the chaincode on the peer and invoke the chaincode
#### Note: Run all commands for above tasks from 
`$GOPATH/src/github.com/hyperledger/fabric/`
First: Install Technical Prerequisite
Before we begin, if you haven’t already done so, you may wish to check that you have all the Prerequisites installed on the platform(s) on which you’ll be developing blockchain applications and/or operating Hyperledger Fabric.
[Download the demo here](https://github.com/PDfork/blockchainPG/raw/master/Hyperledger/Local%20Optim.tar.gz).
### Start the network
We want to go through the commands manually in order to expose the syntax and functionality of each call.
#### Step1:
Open a Terminal: 
run the following command:
```
docker-compose -f docker-compose-cli.yaml up -d
```
#### Environment variables
For the following CLI commands against peer0.org1.example.com to work, we need to preface our commands with the four environment variables given below. These variables for peer0.org1.example.com are baked into the CLI container, therefore we can operate without passing them. However, if you want to send calls to other peers or the orderer, then you will need to provide these values accordingly. Inspect the docker-compose-base.yaml for the specific paths:
#### Step2 

 Environment variables for PEER0

run the following commands:
```
CORE_PEER_MSPCONFIGPATH=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/users/Admin@org1.example.com/msp
```
```
CORE_PEER_ADDRESS=peer0.org1.example.com:7051
```
```
CORE_PEER_LOCALMSPID="Org1MSP"
```
```
CORE_PEER_TLS_ROOTCERT_FILE=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/ca.crt
```
####  Step3
 Create & Join Channel

We will enter the CLI container using the docker exec command

Run the following commands:
```
 docker exec -it cli bash
```
If successful you should see the following

root@0d78bb69300d:/opt/gopath/src/github.com/hyperledger/fabric/peer#
### Next
 we are going to pass in the generated channel configuration transaction artifact that we created in the Create a Channel Configuration Transaction section (we called it channal.tx) to the orderer as part of the create channel request

-the channel.tx file is mounted in the channel-artifacts directory within your CLI container
-as a result, we pass the full path for the file
-we also pass the path for the orderer ca-cert in order to verify the TLS handshake
-be sure to export or replace the $CHANNEL_NAME variable appropriately

Run the following commands:
```
 export CHANNEL_NAME=ch1
```
```
peer channel create -o orderer.example.com:7050 -c ch1 -f ./channel-artifacts/Channel.tx --tls --cafile /opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/ordererOrganizations/example.com/orderers/orderer.example.com/msp/tlscacerts/tlsca.example.com-cert.pem
```
This command returns a genesis block - <ch1.block> - which we will use to join the channel. It contains the configuration information specified in channel.tx If you have not made any modifications to the default channel name, then the command will return you a proto titled ch1.block.
```
  Let’s join peer0.org1.example.com to the channel
- By default, this joins ``peer0.org1.example.com`` only
- The <channel-ID.block> was returned by the previous command
- If you have not modified the channel name, you will join with mychannel.block
- If you have created a different channel name, then pass in the appropriately named block.
```
Run the following commands:
```
 peer channel join -b ch1.block
```
 You can make other peers join the channel as necessary by making appropriate changes in the four environment variables we used in the Environment variables section, above.
### Install & Instantiate Chaincode
 First, install the chaincode onto one of the three peer nodes. These commands place the specified source code flavor onto our peer’s filesystem.

Run the following command to installs the chaincode:
```
 peer chaincode install -n mycc -v 1.0 -p github.com/chaincode/chain
```
###  Instantiate the chaincode on the channel
 This will initialize the chaincode on the channel, set the endorsement policy for the chaincode, and launch a chaincode container for the targeted peer. Take note of the -P argument. This is our policy where we specify the required level of endorsement for a transaction against this chaincode to be validated.
- be sure to replace the $CHANNEL_NAME environment variable if you have not exported it
- if you did not install your chaincode with a name of mycc, then modify that argument as well

 Run the following commands:
```
peer chaincode instantiate -o orderer.example.com:7050 --tls --cafile /opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/ordererOrganizations/example.com/orderers/orderer.example.com/msp/tlscacerts/tlsca.example.com-cert.pem -C $CHANNEL_NAME -n mycc -v 1.0 -c '{"Args":["init"]}' -P 
```
##### Now issue an invoke 
- be sure to set the -C and -n flags appropriately

Run the following commands:
```
peer chaincode invoke -o orderer.example.com:7050  --tls --cafile /opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/ordererOrganizations/example.com/orderers/orderer.example.com/msp/tlscacerts/tlsca.example.com-cert.pem  -C ch1 -n mycc -c '{"Args":["writeX_1","x_1","25"]}'
```
```
peer chaincode invoke -o orderer.example.com:7050  --tls --cafile /opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/ordererOrganizations/example.com/orderers/orderer.example.com/msp/tlscacerts/tlsca.example.com-cert.pem  -C ch1 -n mycc -c '{"Args":["writeX_2","x_2","-20"]}'
```
```
peer chaincode invoke -o orderer.example.com:7050  --tls --cafile /opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/ordererOrganizations/example.com/orderers/orderer.example.com/msp/tlscacerts/tlsca.example.com-cert.pem  -C ch1 -n mycc -c '{"Args":["writeX_3","x_3","25"]}'
```

Now run the following commands to get Newlamda:
```
peer chaincode invoke -o orderer.example.com:7050  --tls --cafile /opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/ordererOrganizations/example.com/orderers/orderer.example.com/msp/tlscacerts/tlsca.example.com-cert.pem  -C ch1 -n mycc -c '{"Args":["ComputLamb"]}'
```
 To query Lambda run the following commmand:
```
peer chaincode query -n mycc -c '{"Args":["query","Lambda"]}' -C myc
```
## Troubleshooting
Always start your network fresh. Use the following command to remove artifacts, crypto, containers and chaincode images
```
./byfn.sh -m down
```
### Note
You will see errors if you do not remove old containers and images.
If you see docker errors, first check your docker version (Prerequisites), and then try restarting your docker process. Problems with docker are oftentimes not immediately recognizable. For example, you may see errors resulting from an inability to access crypto material mounted within a container.
If they persist remove your images and start from scratch

Run the following commands:
```
  docker stop $(docker ps -aq)

  docker rm -f $(docker ps -aq)

  docker rmi -f $(docker images -q)
 ```
Go back to the home Page [click here](https://github.com/PDfork/blockchainPG/wiki)