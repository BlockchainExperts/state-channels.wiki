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
State Channels allow the same security, privacy, trustless services as the Ethereum blockchain except with considerably less transaction fees and a more enjoyable user experience. 

<ins>Figure 1: Playing Tic Tac Toe on State Channels</ins>

![Diagram of Tic Tac Toe on State Channels](https://raw.githubusercontent.com/ledgerlabs/state-channels/master/wiki/StateChannelExample.png)

A simple example of the use of State Channels can be conceived if two parties, Alice and Bob decide to play a game of Tic Tac Toe together for money. Alice and Bob would open up a State Channel with each other by writing up a smart contract and lock up their bets using this smart contract, as illustrated in Figure 1. Then, instead of telling the blockchain each and every one of their Tic Tac Toe moves, they simply sign transactions between them with their corresponding moves. The key part is that the transactions are never published to the blockchain if both parties behave honestly, saving the network from doing extraneous calculations. If however, one party behaves dishonestly by going offline and is thus not able to sign any transactions, the other party can publish the latest transaction that was signed by both parties and the blockchain will fairly decide where the initial bets go in a deterministic way. 

### The Need For State Channels
As the Ethereum network expands, an array of problems begin to arise ranging from an increase of block collisions to the danger of very few individuals possessing the ability to run full nodes leading to Ethereum's worst nightmare: centralization. State Channels offer a simple solution to this problem since they are able to operate with minimal on chain transactions while taking a majority of would be on chain transactions off chain. In addition, transactions within channels could be processed much faster than the average time it takes to mine a block and fees would be almost negligent.

<a name="contracts"></a>
## The Contracts
### Unanimous Consent Contract
The Unanimous Consent Contract allows the consenters of the State Channel to do as they please with the channel if and only if all consenters have given their consent. This contract allows for consenters to irreversibly give their consent for a certain course of action. Furthermore, once a motion has reached unanimous consent, it will only be executed if it has not been executed before to prevent replay attacks. If the consenters wish to perform the same action again, the motion must once again receive consent from all consenters.
### Adjudicator
A potential problem with State Channels is its handling of information withholding attacks. The blockchain has no way of knowing whether the last state that it received is indeed the last state that was signed. The Adjudicator contract makes information withholding attacks more difficult by enforcing a timeout between when it asks for information and when it receives the information. This way, if Alice is maliciously withholding the latest state from the blockchain, Bob has enough time to send in a more recent state and override her claim. Once the timeout has expired, the latest state sent is assumed to be the final state. To avoid waiting for the timeout to expire, all consenters must consent to a final state, the main characteristic of this state being that the nonce would equal the maximum value for an unsigned integer.
### Lock Adjudicator
The Lock Adjudicator contract is a special type of Adjudicator that uses the Bulletin Board contract in order to determine which sub Adjudicator to use. The Lock Adjudicator allows for the State Channel to simultaneously be used for different purposes. For example, Alice and Bob could have a payment channel open while they play Tic Tac Toe.
### Bulletin Board
The Bulletin Board holds a counterfactual registry of the sub Adjudicators so that the Lock Adjudicator can counterfactually closeout a sub Adjudicator.
### Rules
The Rules contract is called by the Adjudicator contract if someone has violated the terms and conditions of the State Channel. Rules will check that someone was against the terms and conditions set in motion and will return its ruling to its corresponding Adjudicator.
### Lock Rules
The Lock Rules contract is a special type of Rules that is connected to the Lock Adjudicator.
### Interested Bystanders
Interested Bystanders could potentially be controlled by a contract. The Interested Bystanders would be able to consent or sign transactions on behalf of a consenter if the consenter has disconnected. It is important to make sure that the Interested Bystanders do not call the blockchain unnecessarily and that they cannot consent instead of a consenter who is available.

<a name="counterfactual"></a>
## The Counterfactual Nature
### Counterfactual Instantiation
State Channels depend on an invisible trusted party to make sure that the participants of the channel are behaving honestly and fairly. This means that the blockchain--a trusted party due to its transparency and deterministic behaviour--will only be called if there is a need for it to sort out a disagreement between channel participants. As a result, the Adjudicator, Rules, Lock Adjudicator, and Lock Rules contract do not need to be instantiated, simply the threat of their instantiation is enough to keep participants honest.
### Counterfactual Verification
_To be written_
### Counterfactual Addressing
_To be written_

<a name="metaChannels"></a>
## Meta Channels
Meta Channels allow for two parties to have a State Channel without opening a State Channel if they pass messages through some intermediary hub.

<ins> Figure 2: Meta Channels </ins>
![](https://github.com/ledgerlabs/state-channels/blob/master/wiki/metaChannels.png)

A simple example is the case where A wants to pay B $X via State Channels without explicitly opening up a State Channel with B as seen in Figure 2. Since A and C have a State Channel and B and C have a State Channel, A and B can use C as an intermediary to get their payment done. A gives B a password and tells C that if C can get the password from B and then give it to A, A will give C $X plus some service fees. C then tells B that C will give B $X if B will give C the password that A was looking for. Now B gives C the password and receives $X. Then C gives A the password and receives $X plus service fees which ultimately results in A paying B $X.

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