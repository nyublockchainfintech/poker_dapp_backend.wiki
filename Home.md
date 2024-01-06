## Contents
* [Resources](Resources)
* [System Architecture](System Architecture)
* [Project Roadmap](Roadmap)

## Resources

Communative Encryption

* [Cryptography Fundamentals: Commutative Encryption](https://billatnapier.medium.com/cryptography-fundamentals-commutative-encryption-19ba4c4c2173#:~:text=With%20commutative%20encryption%2C%20we%20can,can%20decrypt%20in%20any%20order.)
* [Commutative Encryption with SHAKE-128/SHAKE-256 and Python](https://asecuritysite.com/commul/comm_stream)

Mental Pokeer

* [Mental Poker Wiki](https://en.wikipedia.org/wiki/Mental_poker)
* [Fast Mental Poker Protocol](https://eprint.iacr.org/2009/439.pdf)
* [Mental Poker Github](https://github.com/zachratliff/mental-poker)

## System Architecture

![IMG_9582](https://github.com/nyublockchainfintech/poker_dapp_backend/assets/101539084/cc5ac307-9535-4574-a489-bf18b177bfdd)

## Roadmap

Game State

* When a player cashes out of the game, the player calls the smart contract
  from the client side. They send a signed snapshot (signed by everyone) of the
  last valid game balances
* I have to track the game state separately

