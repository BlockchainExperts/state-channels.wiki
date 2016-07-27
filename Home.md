# State Channels Wiki

### What are State Channels?
State Channels allow the same security, privacy, trustless services as the Ethereum blockchain except with considerably less transaction fees and a more enjoyable user experience. 

<ins>Figure 1: Playing Tic Tac Toe on State Channels</ins>

![Diagram of Tic Tac Toe on State Channels](https://raw.githubusercontent.com/ledgerlabs/state-channels/master/wiki/StateChannelExample.png)

A simple example of the use of State Channels can be conceived if two parties, Alice and Bob decide to play a game of Tic Tac Toe together for money. Alice and Bob would open up a State Channel with each other by writing up a smart contract and lock up their bets using this smart contract, as illustrated in Figure 1. Then, instead of telling the blockchain each and every one of their Tic Tac Toe moves, they simply sign transactions between them with their corresponding moves. The key part is that the transactions are never published to the blockchain if both parties behave honestly, saving the network from doing extraneous calculations. If however, one party behaves dishonestly by going offline and is thus not able to sign any transactions, the other party can publish the latest transaction that was signed by both parties and the blockchain will fairly decide where the initial bets go in a deterministic way. 

### The Need For State Channels
As the Ethereum network expands, an array of problems begin to arise ranging from an increase of block collisions to the danger of very few individuals possessing the ability to run full nodes leading to Ethereum's worst nightmare: centralization. State Channels offer a simple solution to this problem since they are able to operate with minimal on chain transactions while taking a majority of would be on chain transactions off chain. In addition, transactions within channels could be processed much faster than the average time it takes to mine a block and fees would be almost negligent.