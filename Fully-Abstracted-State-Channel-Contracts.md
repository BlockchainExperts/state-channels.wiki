### Introduction

*To be completed*

### Unanimous Consent Contract
Unanimous Consent Contracts allow the consenters of the State Channel to do as they please with the channel if and only if all consenters have given their consent. These contracts allows for consenters to irreversibly give their consent for a certain course of action. Furthermore, once a motion has reached unanimous consent, it will only be executed if it has not been executed before to prevent replay attacks. If the consenters wish to perform the same action again, the motion must once again receive consent from all consenters.
### Adjudicator
A potential problem with State Channels is its handling of information withholding attacks. The blockchain has no way of knowing whether the last state that it received is indeed the last state that was signed. Adjudicator contracts make information withholding attacks more difficult by enforcing a timeout between when they ask for information and when they receive the information. This way, if Alice is maliciously withholding the latest state from the blockchain, Bob has enough time to send in a more recent state and override her claim. Once the timeout has expired, the latest state sent is assumed to be the final state. To avoid waiting for the timeout to expire, all consenters must consent to a particular state being considered irrevocably final.
### Lock Adjudicator
Lock Adjudicator contracts are a special type of Adjudicator which all counterfactually instantiated contracts require to be in a particular "version number" if they are to be successfully created on chain. The purpose of the Lock Adjudicator is to limit denial of service vectors which might accumulate over time in extensively used channels, as well as to provide an easy mechanism for transitioning between mutually exclusive configurations of subchannels.
### Bulletin Board
Bulletin Boards hold a (largely counterfactual) key-value registry of contract addresses so that calls and contracts can "find" each other even if their addresses aren't known during off-chain creation.
### CompareOp contracts
CompareOp contracts permit an adjudicator to easily determine if a newly submitted state should replace the existing one.
### Interested Bystanders
Interested Bystanders are not participants in a channel, but have signed smart contract agreements with one or more participants that incentivise them to "pay attention" to events such as attempted channel closeouts, submitting if necessary a cached copy of the most recent state supplied to them by their client. It is important to make sure that Interested Bystanders do not call the blockchain unnecessarily and that they do not have the power to actually modify the state, only to submit it.