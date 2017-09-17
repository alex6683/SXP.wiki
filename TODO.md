## Multi-Party Contract

The goal here is to allow the creation of a contract which could be signed and edited by more than 2 users. Making this brings a new reasoning on how to ensure a great consensus between each members of the contract. This means reflecting on the best way to keep the consensus on the contract between all the members as simple as posssible. This also means considering the fact that they all should have the same rights, and more than anything keep the contract, its signature and the resulting transactions as secured as they currently are for two people.

## Deployer of the Contract

At some point, it will become necessary to reflect on whom should be the deployer of the contract, i.e the member that will initiate the process of deploying the contract on the Blockchain. Potential choices are : 
* Choose a random member between the active participants of the contract.
* Choose the member who initiated the contract as responsible for the deployment.
* Let the members of the contract reach a consensus on whom should be the one to deploy.
* Other great ideas are welcome

## Key Generation 

Ethereum works with a pair of asymmetric keys, one public and the other private. These are a necessity to send Transactions to the Blockchain and ensure the authenticity of the sender. In our implementation, due to time limitations and compatibility issues, we made it so that our user possess an EthereumKey, which consists in the asymmetric key pair for Ethereum. The issue is that the key are generated as BigInteger values, and this choice is questionable under multiple aspects (storage, security, compatibility..). A solution to this issue would be to use hexadecimal form, or a byte tab. 

## Signature Time-Limit

An issue with the current signature protocol is that there is no time limitation to the process. Or, it seems necessary to ensure that the signature of the contract is not possible anymore after a certain amount of time. So first, a limit should be fixed from when the signature is not possible anymore. This limit could be a certain amount of time since the last signature, or a delay described in the contract on which each member agree. Next thing to do could be to implement a timer in the form of a numeric counter : by declaring an integer variable which would correspond to the numbers of blocks which have passed since the last signature. Once a certain amount of block is reached, the signature is not possible anymore.

## Nameless Signature

Last but not least, one of the biggest question is how to ensure a total anonymisation for the signature in a way it would be strictly impossible to tell who have or not have signed the contract. Since the whole process relies on information about wether a member have signed or not to continue 'till complete validation of the contract, this is a tricky matter and maybe there is no way to ensure complete and total anonymisation for all the members. In all case, a constructive reflection should be brought on that subject, maybe by taking a look at some contract samples written in solidity which allows secured transactions and signatures thanks to specific functions.