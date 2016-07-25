# State Channels Wiki

## Table of Contents
* [Overview](#overview)
* [The Contracts](#contracts)
* [The Counterfactual Nature](#counterfactual)
* [Meta Channels](#metaChannels)
* [Design Paradigms](#design)
* [Privacy Techniques](#privacy)
* [High Speed Rails](#rails)

<a name="overview"></a>
## Overview
### What are State Channels?
State Channels allow the same security, privacy, trustless services as the Ethereum blockchain except with considerably less transaction fees (no transaction fees if parties are behaving honestly). 

Figure 1: Playing Tic Tac Toe on State Channels

![Diagram of Tic Tac Toe on State Channels](https://raw.githubusercontent.com/ledgerlabs/state-channels/master/wiki/StateChannelExample.png)

A simple example of the use of State Channels can be conceived if two parties, Alice and Bob decide to play a game of Tic Tac Toe together for money.  Alice and Bob would open up a state channel with each other by writing up a smart contract and lock up their bets using this smart contract, as illustrated in Figure 1. Then, instead of telling the blockchain each and every one of their tic tac toe moves, they simply sign transactions between them with their corresponding moves. The key part is that the transactions are never published to the blockchain if both parties behave honestly, saving the network from doing extraneous calculations. If however, one party behaves dishonestly by going offline and is thus not able to sign any transactions, the other party can publish the latest transaction that was signed by both parties and the blockchain will fairly decide where the initial bets go. This system very much resembles the legal system where two parties will go to court and pay the legal fees to get an official ruling by a judge if and only if there is a disagreement between them. The difference between the adjudication process in state channels and the legal system is that adjudication processes have deterministic outcomes while legal systems are vulnerable to human subjectivity

### The Need For State Channels
As the Ethereum network expands, an array of problems begin to arrise ranging from an increase of block collisions to the danger of very few individuals possessing the ability to run full nodes leading to centralization, the opposite of what blockchain technology aims to accomplish. State Channels offer a simple solution to this problem since they are able to operate with minimal on chain transactions while taking a majority of would be on chain transactions off chain. In addition, transactions within channels could be processed much faster than the average time it takes to mine a block and fees would be almost negligent.

<a name="contracts"></a>
## The Contracts
### Unanimous Consent Contract
The Unanimous Consent Contract allows the consenters of the State Channel to do anything they would like with the channel if and only if all consenters have given their consent. This contract allows for consenters to give their consent for a certain course of action however this consent cannot be retracted. Furthermore, once a motion has reached unanimous consent, it will only be executed if it has not been executed before to prevent replay attacks. If the consenters wish to perform the same action again, the motion must once again receive consent from all consenters.
### Adjudicator
_To be written_
### Rules
_To be written_
### Lock Adjudicator
_To be written_
### Lock Rules
_To be written_
### Bulletin Board
_To be written_
### Interested Bystanders
_To be written_

<a name="counterfactual"></a>
## The Counterfactual Nature
### Counterfactual Instantiation
State Channels depend on an invisible trusted party to make sure that the participants of the channel are behaving honestly and fairly. This means that the blockchain--a trusted party due to its transparency and deterministic behaviour--will only be called if there is a need for it to sort out a disagreement between channel participants. This means that the Adjudicator, Rules, Lock Adjudicator, and Lock Rules contract do not even need to be instantiated unless a disagreement arises, minimizing transactions that would need to take place on the blockchain. 
### Counterfactual Verification
_To be written_
### Counterfactual Addressing
_To be written_

<a name="metaChannels"></a>
## Meta Channels
_To be written_

<a name="design"></a>
## Design Paradigms
### Components of a Channelised Application
_To be written_
### Bonding Channel Providers
_To be written_

<a name="privacy"></a>
## Privacy Techniques
### Data Availability Contest
_To be written_
### Using the Lock Adjudicator
_To be written_
### Within Meta Channels
_To be written_

<a name="rails"></a>
## High Speed Rails
_To be written_