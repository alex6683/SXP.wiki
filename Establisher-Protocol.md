## Description

Our Establisher Protocol consists in the complete signature process, by retrieving the establisher contract defined by the users wanting to make a trade and the corresponding user. The contract in SXP is defined as an Entity, which you could see as a pre-filled contract template. We then generate the blockchain contract from the Entity. While doing this our SmartContract is compiled. once done, the user who is at the origin of the trade will deploy our SmartContract and initialize it in the Blockchain via a transaction. the two users can now sign the trade. Finally we process to a bunch of verifications to ensure the contract was signed or not by the two users and that the Entity was updated in acquaintance.

### Initialization

Note that before we can launch the initialization process, we need to manually add existing Ethereum accounts and link them to the users. This is because a user need Ether to deploy a transaction on Ethereum and whereas we did implement a way to create an Ethereum account for a user, these are empty. Which is why we add our custom addresses which contains Ether.
We then go on by retrieving the users and updating the Entity accordingly. the initialization is made by a user deploying or not the contract. We retrieve the blockchain contract and we set the parties accordingly. if the user want to deploy the contract we add a listener and we check that the contract has not already been deployed. if not, we launch the deploying process : 
 
```
        //Add Ethereum Account
        EthereumKey keys0 = new EthereumKey();
        keys0.setPublicKey(ByteUtil.bytesToBigInteger(Hex.decode("0f3bCE1d0d5bf08310Ca3965260b6D0AE3E5b06F")));
        keys0.setPrivateKey(ByteUtil.bytesToBigInteger(Hex.decode("287fc6941394e06872850966e20fe190ad43b3d0a3caa82e42cd077a6aaeb8b5")));

        EthereumKey keys1 = new EthereumKey();
        keys1.setPublicKey(ByteUtil.bytesToBigInteger(Hex.decode("e64CF76ECF2c4fCfDf5578ABD069eBece054465C")));
        keys1.setPrivateKey(ByteUtil.bytesToBigInteger(Hex.decode("c41bfd554363e4c8bf221dc1a1353d858c279a4cd460ec4e2f3f40866a2e416f")));


        // Creating the users
        User[] users = new User[N];
        ArrayList<String> parties = new ArrayList<>() ;
        for (int i=0; i<N; i++) {
            String login  = TestInputGenerator.getRandomAlphaWord(20);
            String password = TestInputGenerator.getRandomPwd(20);

            users[i] = new User();
            users[i].setNick(login);
            Hasher hasher = HasherFactory.createDefaultHasher();
            users[i].setSalt(HasherFactory.generateSalt());
            hasher.setSalt(users[i].getSalt());
            users[i].setPasswordHash(hasher.getHash(password.getBytes()));
            users[i].setCreatedAt(new Date());
            //Attribute EthKeys
            if(i==0)
                users[i].setEthKeys(keys0);
            else
                users[i].setEthKeys(keys1);

            SyncManager<User> em = new UserSyncManagerImpl();
            em.begin();
            em.persist(users[i]);
            em.end();

            parties.add(users[i].getId()) ;
        }

        //Add Entities in Contracts Entity
        for(int i=0 ; i<N ; i++){
            contractEntity[i] = new ContractEntity() ;
            contractEntity[i].setParties(parties);
            System.out.println("USERS : " + contractEntity[i].getParties().toString());

            ArrayList<String> clauses = new ArrayList<>();
            clauses.add(users[0].getId() + " troc item1 with " + users[1].getId());
            clauses.add(users[1].getId() + " troc item2 with " + users[0].getId());
            contractEntity[i].setClauses(clauses);

            contractEntity[i].setCreatedAt(new Date());
        }

        /*...*/

        bcContractA = new BlockChainContract(contractEntity[0], partis);
        bcContractB = new BlockChainContract(contractEntity[1], partis);


        BlockChainEstablisher bcEstablisherA = new BlockChainEstablisher(users[0], ConfigTestA.class, uris);
        BlockChainEstablisher bcEstablisherB = new BlockChainEstablisher(users[1], ConfigTestB.class, uris);

        //Deploying contract
        bcEstablisherA.initialize(bcContractA, true);

        bcEstablisherA.stopSync();
```

We have another [constructor](https://github.com/alex6683/SXP/blob/develop/src/main/java/protocol/impl/BlockChainEstablisher.java) for the case the user does not want to deploy.

### Signature

Once the initialization is done, the address of the contract (if deployed) is shared with the other user and then the users are able to sign the contract by calling the signature method. Verifications are made on each steps of the process, and the Entity of each user is updated accordingly to what is happening :  
```
bcEstablisherA.sign(bcContractB) ;
bcEstablisherB.sign(bcContractA) ;
```

### Verifications

The verifications are made via the use of getters, and ensure that the contract is finalized only if the two users have signed. So there is a two-steps verifications, via the [Solidity](https://github.com/alex6683/SXP/blob/master/src/main/java/protocol/impl/blockChain/SolidityContract.java) source code, and via the class [BlockchainContract](https://github.com/alex6683/SXP/blob/master/src/main/java/protocol/impl/blockChain/BlockChainContract.java). We also check our contract's hashes to ensure they have not been corrupted during the signature process. If all the verifications does not pass, the protocol is aborted and the trade canceled.
```
    public boolean checkContrat(EstablisherContract<BigInteger, EthereumKey, EthereumSignature, EthereumSigner> contrat) {
        if(!this.equals(contrat) && !this.isFinalized())
            return false;
        setStatus(Status.FINALIZED) ;
        System.out.println("\n[CONTRACT FINALIZED]\n") ;
        return true ;
    }
```