### Introduction

*To be completed*

### Unanimous Consent Contract
Unanimous Consent Contracts allow the consenters of the State Channel to do as they please with the channel if and only if all consenters have given their consent. These contracts allows for consenters to irreversibly give their consent for a certain course of action. Furthermore, once a motion has reached unanimous consent, it will only be executed if it has not been executed before to prevent replay attacks. If the consenters wish to perform the same action again, the motion must once again receive consent from all consenters.
### Adjudicator
A potential problem with State Channels is its handling of information withholding attacks. The blockchain has no way of knowing whether the last state that it received is indeed the last state that was signed. Adjudicator contracts make information withholding attacks more difficult by enforcing a timeout between when they asks for information and when they receives the information. This way, if Alice is maliciously withholding the latest state from the blockchain, Bob has enough time to send in a more recent state and override her claim. Once the timeout has expired, the latest state sent is assumed to be the final state. To avoid waiting for the timeout to expire, all consenters must consent to a final state.
### Lock Adjudicator
Lock Adjudicator contracts are a special type of Adjudicator that uses a Bulletin Board contract in order to determine which sub Adjudicator to use. The Lock Adjudicator allows for the State Channel to simultaneously be used for different purposes. For example, Alice and Bob could have a payment channel open while they play Tic Tac Toe.
### Bulletin Board
Bulletin Boards hold a counterfactual registry of the sub Adjudicators so that the Lock Adjudicator can counterfactually closeout a sub Adjudicator.
### Rules
Rules contracts are called by Adjudicators if someone has violated the terms and conditions of the State Channel. Rules will check that someone was against the terms and conditions set in motion and will return its ruling to its corresponding Adjudicator.
### Lock Rules
Lock Rules contracts are a special type of Rules that are connected to Lock Adjudicators.
### Interested Bystanders
Interested Bystanders could potentially be controlled by a contract. Interested Bystanders would be able to consent or sign transactions on behalf of a consenter if the consenter has disconnected. It is important to make sure that Interested Bystanders do not call the blockchain unnecessarily and that they cannot consent instead of a consenter who is available.