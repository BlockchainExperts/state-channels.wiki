*Warning: still under construction*

####How to safely initialise a simple fully abstracted state channel with a single payment sub-channel contained inside of it

#####You will need:

An [adjudicator](https://github.com/ledgerlabs/toy-state-channels/blob/master/contracts/Adjudicator.sol) factory, a [nonce comparer](https://github.com/ledgerlabs/toy-state-channels/blob/master/contracts/NonceCompareOp.sol), a [bulletin board](https://github.com/ledgerlabs/toy-state-channels/blob/master/contracts/BulletinBoard.sol) to handle counterfactual addressing, a [call library](https://github.com/ledgerlabs/toy-state-channels/blob/master/contracts/CallLib.sol) to handle insertion of addresses into counterfactual calls, and a set of participants A,B,.. who will participate in the channel.

How to safely initialise a simple fully abstracted state channel with a single payment sub-channel contained inside of it:

1. 