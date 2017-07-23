# BlockChain and the Ethereum network

## Introduction

A blockhain is a decentralised way of keeping records. According to their website : "Ethereum is a  decentralized platform that runs smart contracts". Functionally it's a ledger (blockchain) that can be used to run code written in solidity, which is a turing complete language.

It's especially interesting for this project as it would give the possibility for anyone to verify automatically whether a badge is valid. This would be interesting for multiple reasons, first one being the simplification of the verification by creating the possibility of automating the whole process, second one is giving the possibility of verification of badges even if the issuer do not exist anymore and lastly decentralising the whole process.

## The implementation

There are two contracts. One is a general contract named badgeHash that was built to be used for any hash with a length under 1024 (to ensure that there isn't an heavy gaz cost due to a mistake somewhere). This hash save the length of the string too, so it can be checked (as the return of a varied length object from another contract is not supported yet).

The second is called sha256badge. It take 256 bytes (as for example the result of a SHA256 hashing) and save them in the blockchain. It is a better implementation than the previous one as it's much less costly and there is less chance for someone to make an error while developing for it.

Both contract are using a mapping which mean that there is no need to verify the receiver, only the sender matter.

## The issues of using a blockchain for badges

A blockchain (like ethereum's) has many advantage for the verification of badge but it also has multiples issues. First one being that each badge sent necessities gaz, which cost money and require the user to have an ethereum account and also to keep that account furnished (which is against the main principle behind this project which was to make badges easier of use for a lambda person). Second being that ethereum is a very recent technology that is still in development. This mean that there is no way of knowing of whether it would even exist in ten years of time, or what it would look like. As it's a very recent technology there is not a lot of documentation available on Internet and thus not many programmers that have more than basic knowledge of the subject, which make future development harder.

[cont..]