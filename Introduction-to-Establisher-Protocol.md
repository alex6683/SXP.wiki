## Introduction  

The Establisher protocol consists in allowing two users of SXP to sign a contract in the idea of trading objects. One user can create a contract defined as an entity and share it with a second user. If the second user agrees with the terms of the entity, the first user can generate a SmartContract that consists in the signature of the entity. He compiles it and then deploys it to the blockchain, allowing the second user to consult the contract and sign it via a transaction if he still wants to make the trade defined in the contract. The second user can check if the SmartContract deployed on the blockchain is valid (i.e correspond to the entity from which it was generated). The protocol is made so that only the two users can sign the contract, and that there is no way to know by whom the deal was canceled if one of the two parties didn't signed.
  
## Our Contract, Signature Protocol

Our SmartContract was written in Solidity, and consists of a signature of the trade by the two users. The SmartContract contains the clauses written in the "SXP contract" refereed to as an entity, and allows the two peers to ensure the clauses did not changed during the process of deployment and signature. Only one of the two users bonded by the contract can call the signature of the SmartContract and if one of the users doesn't sign for some reason, the trade is canceled and all the funds and the corresponding items are returned to their respective owners (since they have not been traded).  
  
## Integration of EthereumJ API  

In order to interact with the blockchain and deploy a contract, we chose to make use of the [EthereumJ client](https://github.com/alex6683/SXP/wiki/Introduction-to-EthereumJ), which is written in Java. We imported the client in the SXP project so that all its functions are usable.