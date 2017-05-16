## Installation

We integrated EthereumJ in our project via a gradle modification. We added EthereumJ as well as the solcJ compiler as dependencies to our gradle project this way : 
```
repositories {
    mavenCentral()
    maven {
        url 'http://www.janus-project.org/maven'
    }
 /*...*/
}

dependencies {
/*...*/
    compile 'org.ethereum:ethereumj-core:1.4.+'
    compile 'org.ethereum:solcJ-all:0.4.+'
/*...*/
}
```

For the whole installation process, see the official repo [here](https://github.com/ethereum/ethereumj).

## Running

You can run your project from your IDE, or from the command line using this :  
```
> cd path/to/your/folder
> ./gradlew run [-PmainClass=<sample class>]
```

## Introduction to the Protocol
### Configuration  

As said before, our goal is to sync the blockchain, add a listener, compile and deploy our contract to the blockchain and then call its inherent functions.  
In order to run our tests we are using the *Ropsten Testnet Blockchain* so we don't need to pay _real_ ether for every transaction we send. In order to synchronize with Ropsten, you need to edit the [configuration file](https://github.com/ethereum/ethereumj/blob/develop/ethereumj-core/src/main/resources/ethereumj.conf) of EthereumJ to your needs. for instance : 
```
peer.discovery = {

     enabled = true;

         ip.list = [
        "94.242.229.4:40404",
        "94.242.229.203:30303",
        "128.199.55.137:30303",
        "52.169.94.142:30303",

        # Geth discovery nodes
        "54.94.239.50:30303",
        "52.16.188.185:30303",
        "52.74.57.123:30303"
        ]
   /*...*/
}

peer.networkId = 3
genesis = ropsten.json

database {
    # place to save physical storage files
    dir = database-ropsten
}
```  
Note that you can adjust everything to your needs, from the type of the synchronization to the folder where you want to store the database (i.e the blockchain).
 
### Synchronization

In order to synchronize with a blockchain, you need to make use of the following function (from [EthereumFactory](https://github.com/ethereum/ethereumj/blob/develop/ethereumj-core/src/main/java/org/ethereum/facade/EthereumFactory.java)) :  
`Ethereum ethereum = EthereumFactory.createEthereum(SampleConfig.class);`  
Note that we pass the configuration as a parameter to the function.  
Once you've successfully began the synchronization, you need to add a "listener" to keep tracking the instance life-cycle from node discovery till the sync completion :  
```
/**
* The main EthereumJ callback.
*/

EthereumListener listener = new EthereumListenerAdapter() {   
       @Override
        public void onSyncDone(SyncState state) {
             synced = true;
       }
/*...*/

        @Override
        public void onBlock(Block block, List<TransactionReceipt> receipts) {
            bestBlock = block;
            txCount += receipts.size();
            for (TransactionReceipt receipt : receipts) {
                gasSpent += ByteUtil.byteArrayToLong(receipt.getGasUsed());
            }
            if (syncComplete) {
                logger.info("New block: " + block.getShortDescr());
            }
        }
/*...*/
};
```
See [here](https://github.com/ethereum/ethereumj/blob/develop/ethereumj-core/src/main/java/org/ethereum/samples/BasicSample.java) for a complete syncing sample with step-by-step tracking of the synchronization.  

### Sending Transactions

Once your sync is fully operational, you want to send a transaction to the blockchain. Tx's are sent using the following method :  
```
private TransactionReceipt sendTxAndWait(byte[] receiveAddress, byte[] data) throws InterruptedException {

        byte[] senderPrivateKey = Hex.decode("");
        byte[] fromAddress = ECKey.fromPrivate(senderPrivateKey).getAddress();
        BigInteger nonce = ethereum.getRepository().getNonce(fromAddress);
        Transaction tx = new Transaction(
                ByteUtil.bigIntegerToBytes(nonce),
                ByteUtil.longToBytesNoLeadZeroes(ethereum.getGasPrice()),
                ByteUtil.longToBytesNoLeadZeroes(200000),
                receiveAddress,
                ByteUtil.bigIntegerToBytes(BigInteger.valueOf(1)),  // 1_000_000_000 gwei, 1_000_000_000_000L szabo, 1_000_000_000_000_000L finney, 1_000_000_000_000_000_000L ether
                data,
                ethereum.getChainIdForNextBlock());

        tx.sign(ECKey.fromPrivate(senderPrivateKey));
        logger.info("<=== Sending transaction: " + tx);
        ethereum.submitTransaction(tx);

        return waitForTx(tx.getHash());
}
```
See [here](https://github.com/ethereum/ethereumj/blob/develop/ethereumj-core/src/main/java/org/ethereum/samples/SendTransaction.java) for a usage of this function.

### Compiling and Deploying a Contract

A contract can be deployed to the blockchain by sending a transaction, where the `byte[] receiveAddress` field is `null`. But before sending the transaction to deploy the contract, you need to compile it. If you wrote your contract within the [SolidityBrowser](https://ethereum.github.io/browser-solidity), you can actually check if it compiles or not. With EthereumJ, the compilation is done using the [solcJ](https://github.com/ether-camp/solcJ) compiler :  
```
        logger.info("Compiling contract...");
        SolidityCompiler.Result result = compiler.compileSrc(contract.getBytes(), true, true,
                SolidityCompiler.Options.ABI, SolidityCompiler.Options.BIN);
        if (result.isFailed()) {
            throw new RuntimeException("Contract compilation failed:\n" + result.errors);
        }
        CompilationResult res = CompilationResult.parse(result.output);
        if (res.contracts.isEmpty()) {
            throw new RuntimeException("Compilation failed, no contracts returned:\n" + result.errors);
        }
        CompilationResult.ContractMetadata metadata = res.contracts.values().iterator().next();
        if (metadata.bin == null || metadata.bin.isEmpty()) {
            throw new RuntimeException("Compilation failed, no binary returned:\n" + result.errors);
}
```

and deploying the compiled contract is done like this :  
```
        logger.info("Sending contract to net and waiting for inclusion");
        TransactionReceipt receipt = sendTxAndWait(new byte[0], Hex.decode(metadata.bin));

        if (!receipt.isSuccessful()) {
            logger.error("Some troubles creating a contract: " + receipt.getError());
            return;
        }

        byte[] contractAddress = receipt.getTransaction().getContractAddress();
        logger.info("Contract created: " + Hex.toHexString(contractAddress));
```
See [here](https://github.com/ethereum/ethereumj/blob/develop/ethereumj-core/src/main/java/org/ethereum/samples/CreateContractSample.java) for the complete sample.

You can see if your Tx's were successfully sent to the blockchain using [Etherscan](https://ropsten.etherscan.io/). Choose the correct blockchain (Ropsten here).

