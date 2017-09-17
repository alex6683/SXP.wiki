## About Ethereum  

So why did we choose Ethereum ? Well, our goal is to deploy and runs SmartContracts between two users, and that is exactly what Ethereum allows us to do. Ethereum enables developers to create markets, store registries of debts or promises, move funds in accordance with instructions given long in the past (like a will or a futures contract) and many other things that have not been invented yet, all without a middle man or counter-party risk. And all of this with a juridical value. In order to run Ethereum you need to use an Ethereum client, and we chose [EthereumJ](https://github.com/alex6683/SXP/wiki/EthereumJ) for integration purposes.

## SmartContract

Our Smartcontract consists in two members defined as a structure, in which we store the address of the member, his item and a field that correspond to the signature of the contract in the form of a boolean. The clauses of the contract are defined as public global variables. We use a function to initialize our members from the given parameters. Note that we could have used a constructor, but constructors are optional in SmartContracts and we encountered issues with the function retrieving the constructor of a contract in EthereumJ. Then comes the signature function. It was made so that only the two members of the contract can sign, and that there is no way to designate which part did not signed if the contract deal is aborted. We then wrote the getters in order to retrieve the values of modified variables and the signature (by both peers) status.  
Our signature function :  
```
function signature() {
    sender = msg.sender;
    if(member1.add == sender)
        member1.signed = true;
     else if(member2.add == sender)
        member2.signed = true;
     else throw;
}
```
Here the `msg.sender` keyword returns the address of the peer who _called_ the function. If the address of the peer isn't one of the two expected (i.e address of the two peers making the exchange), the keyword _throw_ ensure that the currently executing call is stopped and reverted (i.e. all changes to the state and balances are undone) and the exception is also “bubbled up” through Solidity function calls.  

Also note that you need to specify the compiler version at the top of your contract in the form :  
`pragma solidity ^0.4.10;`

In order to fully understand SmartContracts, take a look at the [Solidity Documentation](http://solidity.readthedocs.io/en/develop).

## Blockchain  

See Euthereum blockchain:
* [Etherchain.org](https://etherchain.org/)
* [Etherscan.io](https://etherscan.io/)

## Mining

See [Mining](https://github.com/alex6683/SXP/wiki/Mining)
