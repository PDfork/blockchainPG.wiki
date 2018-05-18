# 1) Introduction

Hyperledger Composer is the blockchain industrial solution developed by the Linux Foundations in conjuction with IBM. Composer is a software that runs over an instantiation of Fabric. In the following parts the application interface Composer is further described, the deployment of the network and the implementation of the application is given step by step.

## 1.1) Description of Hyperledger Composer

Fabric is the Hyperledger version created to serve as a base for development of industrial and trading solutions. IBM, a supporter and developer of the system, created Composer which is intended to make the deployment of blockchain systems easy and fast by providing a REST API that can be accessed by HTTP commands such as POST or GET and JSON objects. This allows more possibilities to interact with the blockchain, such as mobile and web applications.

## 1.2) Structure of Hyperledger Composer

Hyperledger Composer is installed over a Hyperledger Fabric network instance. This means that from the point of view of Fabric, Composer is a chaincode (a piece of software routine installed over the Fabric Network).  Also, Hyperledger Fabric is installed over a Docker Network, which in turns means, that for Docker, Hyperledger Fabric is just a running service or application. Docker is a network of interconnected “containers”. A container is a piece of  software installed over the kernel of the Host operating system (OS) that allows to install and run applications without interfering or depending on the Host OS. A container can be understood as a Virtual Machine of small size. Also a fundamental concept of containers are images. An image is a template that defines the functions and thus, the behavior of the container. These images can be downloaded from the open repository or they can be constructed to meet specific needs. 

# 2) Description of the developed system

The Docker network is based in `docker-composer.yaml` files where every participant with their specific roles and functions are described. Three files are needed to deploy the Composer network:  

## 2.1) Architecture of the network

A file with CTO extension where the structure of the database (blockchain) is described in terms of templates of the all participants of the system. A participant can be a user, an industry, a commodity, a currency or another entity. 

## 2.2) Permissions for each participant

A file with ACL extension where the permissions to access, read, write or erase values to the blockchain are specified.  Only participants that have certain characteristics can be assigned a permission (i.e. commodities cannot be assigned). 

## 2.3) Logic of operation

How the blockchain system is going to operate is established in a Javascript file. This is a top application, that in fact is a chaincode running by Composer.

Related to the original three factories optimization circuit: the system takes every time a production update from a factory that change its current value of production X0 to X1. Since the equation for global regulation states Lambda = ½ (Update production 1 +  Update production 2 +  Update production 3) is a linear function of the updates, it is valid to update the productions sequentially. Then, when one factory changes its current production value, the new Lambda equals the half of that update. This is set in the file `logic.js`.

The value of lambda (the transfer-price) is published in the chain so that every peer participant can read that value to run their own local optimization which in turn will produce another value for production that once again will change the transfer-price. This process of iterations will continue until the local optimizer for each factory stops updating their productions, i.e. locally and globally optima are reached.

To perform the last step, the chain is read form each peer through a Python program and the algorithm of the local optimization can write back the updates of production to the chain.

# 3) Sequence to deploy and test the system

## 3.1) Installing all the requirements

The web site of Hyperledger Github enlist the following as requirements needed:

• Operating Systems: Ubuntu Linux 14.04 / 16.04 LTS (both 64-bit), or Mac OS 10.12   
• Docker Engine: Version 17.03 or higher   
• Docker-Compose: Version 1.8 or higher   
• Node: 8.9 or higher (note version 9 is not supported)   
• npm: v5.x • git: 2.9.x or higher   
• Python: 2.7.x • VSCode or other text editor  

### Sequence of installation
```
npm install -g composer-cli   
npm install -g generator-hyperledger-composer   
npm install -g composer-rest-server   
npm install -g yo
```

For Ubuntu users, to download the requirements the next commands can be used:   
```
curl -O https://hyperledger.github.io/composer/prereqs-ubuntu.sh   
chmod u+x prereqs-ubuntu.sh      
./prereqs-ubuntu.sh
```

To download the fabric tools, sample scripts and other needed material:   
```
mkdir ~/fabric-tools && cd ~/fabric-tools   
curl -O https://raw.githubusercontent.com/hyperledger/composertools/master/packages/fabric-dev-servers/fabric-dev-servers.zip unzip fabric-dev-servers.zip
```

After executing the previous script, a folder fabric-tools will be downloaded in the home folder. Inside that folder, some scripts will be found:   
```
TeardownAllDocker.sh 
downloadFabric.sh 
teardownFabric.sh 
startFabric.sh 
stopFabric.sh 
createPeerAdminCard.sh
```

The architecture of Fabric defines the existence of a Certification Authority (CA) which contains the encryption algorithm to provide the public and private keys of the users, a database (CouchDB) where the match between public and private keys is stored, an Orderer who is going to manage the writings back to the ledger, and peers, who are going to store the blockchain.

The first time to run the system there is needed to run following scripts:

- The `./startFabric.sh` script creates a basic instantiation of a Fabric network composed of:
   - One peer: `peer0.org1.example.com`
   - Database: `couchdb`
   - CA: `ca.org1.example.com`
   - Orderer: `orderer.example.com`
   - Network: `composer_default`

The script takes care of providing the correct images and services to each component. It is important to mention that the members enlisted before are DOCKER CONTAINERS that belongs to a Docker Network that runs locally in the host machine. Following script establishes the network by starting the services inside each container:   
`./createComposerProfile.sh`

The identities of the participants are managed by cards. Each card contains the crypto credentials composed of the pubic key, stored in a `.pem` file and the private key, marked by `_sk`. The keys are created for the participant by the encrypting binaries. It is important to notice, that every Composer sample has to run inside the fabric-tools folder to be able to use the tools and then to run. In the location `fabric-tools/fabricsamples/bin` you can find the standard binaries usde by fabric to create the crypto credentials. The following script creates a folder with the credentials for this user and builds an admin card, since an administrator for the network is needed.
`./createPeerAdminCard.sh`

Once the card is created, it has to be included in the cards registry of the system. This registration is needed every time from the start of the services on. If a system is already running before or another Fabric network was deployed previously, the following two files should be executed to avoid conflicts caused by duplication of names among containers or networks:   
`./teardownFabric.sh`   
`./teardownAllDocker.sh`

After these all containers and images are eliminated and a clean start up can be made. 

## 3.2) Sequence of starting up the services 

### Download the files

The network is now running, therefore the system needs to be deployed in the network. First, the folder `production-network` should be downloaded and unzipped inside the `fabric-tools`-folder. The final result after compiling the composer definition is a file with a `.bna` (business network archive) extension. This file has to be downloaded from the git repository and placed inside the `production-network` folder. 

### Sequence to start the system

From inside the `fabric-tools` folder, open a terminal an run the following:   
`./startFabric.sh`   
`./createComposerProfile.sh` 

Again, if another Fabric network was previously created, clear everything with following:
`./teardownFabric.sh`   
`./teardownAllDocker.sh`

Run the last commands from inside the unzipped folder and choose option 1 when asked.   
```
composer runtime install --card PeerAdmin@production-network --businessNetworkName production-network
composer network start --card PeerAdmin@production-network --networkAdmin admin --networkAdminEnrollSecret adminpw --archiveFile production-network@0.1.11.bna
```

To include the `admin@production-network.card` in the directory of cards, the following command should be executed:   
`composer card import --file admin@production-network.card`

At this point, the system should be running without problems. To test if it is ok, make a ping from the admin user:   
`composer network ping --card admin@production-network`

Create the rest API by executing:   
`composer-rest-server`

By launching the REST API, the system will ask for a credential. Provide the `admin@production-network.card` with password (if needed) like "adminpw". At the end of the deployment, the REST API should be running. This terminal should not be closed or the REST API will stop. The address http://localhost:3000/explorer can be used to access and interact with the server. If the host can be accessed by other computers in a defined network, by replacing “localhost” with the IP-address of the host.   
**CAUTION!** After completing all previous steps, the host will work as a web server instantiated in the terminal where all the commands were executed. That terminal must never get closed, at least for the time the system should work.

# 4) Definition of the Blockchain Database

The definition of the blockchain can be founded in the `.cto` file. The system consists of:
1. Producers, defined by the following json object:   
`{"$class": "org.production.auction.Producer", "product": "X1", "factory": "F1"}`
2. Production, defined by the following json object:   
`{"$class": "org.production.auction.Producttion", "comodity": "X1", "owner": "org.production.auction.Producer#F1"}`
3. An optimization network, defined by producers and their products, within the following json object:   
`{"$class": "org.production.auction.ProductionListing", "listingId": "opt1", "LAMBDA": 0, "description":"first optimization", "production":"org.production.auction.Producttion#X1"}`   
To define the network, there is only needed to include one of the participants factories.
4. Updates of production from the different participants. To make an uptade, the following structure should be provided:   
`{"$class": "org.production.auction.Update", "updateproduction": 10, "listing": "org.production.auction.ProductionListing#opt1", "producer": "org.production.auction.Producer#F1"}`   
Whenever a participant updates its production they have to specify to which optimization he wants to interact. In this case the only optimization network is opt1. After updating the production, the system computes a new value for lambda which is made public so other users of the network can access to it to compute their local optima.

Finally, through Python scripts each machine can locally interact with the database to read or write back
data in order to implement the local optimization for each participant. The files are executed asynchronously.

Open the python scripts `f1.py`, `f2.py`, `f3.py` and `sf1.py` in a text editor. In parallel open a terminal and type:   
`ifconfig`

Then proceed to check the IP-address of the host computer. The IP displayed in the python scripts must be the same as the host. Change the IP if needed and open a terminal where the python scripts were stored and execute:   
`python sf1.py`

This script will deploy all the definitions of participants and assests. From here on, the system can be interacted by the scripts `f1.py`, `f2.py` or `f3.py`, in any desired order. To run any of these files type in the terminal python and then the name of the file to execute.