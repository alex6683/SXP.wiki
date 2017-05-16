## Description

Our Establisher Protocol consists in the complete signature process, by retrieving the establisher contract defined by the users wanting to make a trade and the corresponding user. The contract in SXP is defined as an Entity, which you could see as a pre-filled contract template. We then generate the blockchain contract from the Entity. While doing this our SmartContract is compiled. once done, the user who is at the origin of the trade will deploy our SmartContract and initialize it in the Blockchain via a transaction. the two users can now sign the trade. Finally we process to a bunch of verifications to ensure the contract was signed or not by the two users and that the Entity was updated in acquaintance.

### Initialization

We begin by retrieving the users and updating the Entity accordingly. the initialization is made by a user deploying or not the contract. We retrieve the blockchain contract and we set the parties accordingly. if the user want to deploy the contract we add a listener and we check that the contract has not already been deployed. if not, we launch the deploying process.

We have another [constructor](https://github.com/alex6683/SXP/blob/develop/src/main/java/protocol/impl/BlockChainEstablisher.java) for the case the user does not want to deploy.

### Signature

Once the initialization is done, the address of the contract (if deployed) is shared with the other user and then the users are able to sign the contract by calling the signature method. Verifications are made on each steps of the process, and the Entity of each user is updated accordingly to what is happening.

### Verifications

The verifications are made via the use of getters, and ensure that the contract is finalized only if the two users have signed. If not, the protocol is aborted and the trade canceled.