## Description

Our Establisher Protocol consists in the complete signature process, by retrieving the establisher contract defined by the users wanting to make a trade and the corresponding user. The contract in SXP is defined as an Entity, which you could see as a pre-filled contract template. We then generate the blockchain contract from the Entity. While doing this our SmartContract is compiled. once done, the user who is at the origin of the trade will deploy our SmartContract and initialize it in the Blockchain via a transaction. the two users can now sign the trade. Finally we process to a bunch of verifications to ensure the contract was signed or not by the two users and that the Entity was updated in acquaintance.

### Initialization

We begin by retrieving the users and updating the Entity accordingly. the initialization is made by a user deploying or not the contract. We retrieve the blockchain contract and we set the parties accordingly. if the user want to deploy the contract we add a listener and we check that the contract has not already been deployed. if not, we launch the deploying process.

```
public void initialize(BlockChainContract bcContract, boolean deploy) {
        this.initialize(bcContract);

        establisherService.addListener(new ServiceListener() {
            @Override
            public void notify(Messages messages) {
                BigInteger otherPart = ByteUtil.bytesToBigInteger(Hex.decode(messages.getMessage("sourceId"))) ;
                String addrContract = messages.getMessage("contract") ;
                if(!ethContract.isDeployed()) {
                    ethContract.setContractAdr(Hex.decode(addrContract)) ;
                }
            }
        }, establisherUser.getEthKeys().toString())  ;

        if(deploy && !ethContract.isDeployed()) {
            new DeployContract(sync, ethContract, establisherUser.getEthKeys()).run();
            new SolidityConstructor(
                    sync,
                    ethContract,
                    ByteUtil.bigIntegerToBytes(establisherUser.getEthKeys().getPublicKey()),
                    ByteUtil.bigIntegerToBytes(othersParties.get(0).getPublicKey()),
                    "",
                    "",
                    contract.getClauses().get(0),
                    contract.getClauses().get(1)
            ).run() ;
        }
}
```
We have another [constructor](https://github.com/alex6683/SXP/blob/develop/src/main/java/protocol/impl/BlockChainEstablisher.java) for the case the user does not want to deploy.