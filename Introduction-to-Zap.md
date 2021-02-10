**Introduction to the Zap platform, smart contracts, bonding curve(s) and tools.**

# What is the Zap platform ?

Zap utilizes blockchain to provide a platform for three main purposes:

* Data provider marketplace

* Subscription services

* Token Providers that create 'bonding curves' which mint [ERC20](https://eips.ethereum.org/EIPS/eip-20) (as well as other token standards, that can be used for crowdfunding and other various DApp applications.

# Who is the Zap platform for ?

* Oracles (otherwise known as data providers): provide data and/or join with data providers in the provision of a decentralized data feed service. Then, you can use a bonding curve pricing model (built into the zap contracts) to determine the price for your data and receive ZAP token as payment when users' response is received.

Oracles can provide data or services through:

1. Queries/Response method: Oracles will listen to queries in the form of an event occurring on the blockchain, respond to those queries with data, and receive Zap token as payment.

2. Subscription method: Oracles can receive Zap token as payment for a subscription which lasts for a period of certain blocks depending on the set price. Also Oracles provide data continuously to consumers that have subscriptions in the boundaries of that period.

* Data consumers: Consumers looking for a methodology to purchase data as well as developers searching for a way to integrate decentralized data into their Apps can benefit from the inclusion of Oracles.

* Individuals & Companies: Entities can engage with the tokenized services built into the Zap smart contract layer in a simple, secure, and decentralized fashion in order to release their own tokens with a bonding curve pricing mechanism, providing a sound incentive for early adopters.

# Zap & the bonding curve pricing model

The Zap platform utilizes bonding curve mechanics as the pricing mechanism for providers (Oracles/services). Oracles use bonding curves to set price structure for various proposed data feeds. This bonding curve serves not only as a pricing model to reward early users and ensure price stability (in the case of a flat, [insert eq. here] bonding curve) but also as a methodology for users to speculate on your data feeds.

## What are "dots" ?

Dots are currency within the Zap Oracle Ecosystem. Oracle define Endpoints on a bonding curve in order to determine the price of Zap tokens on each dot on the bonding curve. Users can spend Zap tokens in order to bond to Endpoints snd receive dots. Dots exist only within the Zap smart contract platform to facilitate User to Oracle transactions. Dots cannot be moved outside the platform.

Users who hold dots are not only incentivized to bring others to participate in the same data feed, but also to bring completing oracles into the marketplace, since the necessary bonding of ZAP will reduce liquidity, thus driving up the underlying value of all oracles on the network. Data providers are incentivized to bring similar data providers on the network, since oracles are more secure (and thus more profitable for the providers) when constructed from the bundled data feeds of multiple providers. 




## Dots usage

* Dots can be used to query an Oracle Endpoint's data feed ```1 DOT = 1 QUERY```


* Dots can be used to start a subscription service with an Endpoint ```1 DOT = 1 Block```

* Dots can be used for speculation to profit on an Endpoint's bonding curve


# Using bonding curve with dots in Zap contracts

* The Zap bondage contract helps users and Oracles establish their data feed transactions. Users **bond** ZAP tokens for dots at a price set by the Oracle at a specific Endpoint location or **unbond** dots that are already bound to a specific endpoint for ZAP tokens.

* Bond and Unbond processes allow users to purchase dots with ZAP token and redeem dots, receiving ZAP token in return. The processes can be simplified as follows:
   * Bond Zap tokens => Receive Dots => spend Dots on queries/subscriptions
   * Unbond Dots => Receive Zap tokens at the price of the Dots on the bonding curve

* The ZAP tokens required/issued during bonding/unbonding can be determined by 2 factors:
   * Bonding curve price
   * Current amount of bound dots on that Endpoint

## Dots are used to pay for queries, subscribe to a service, and also for Endpoint speculation: users can accrue more ZAP tokens, through the prediction of whether an Endpoint will have an increased numbers of Dots bound to it in the future.


### Example

# Introducing Zap Contracts

# Create your first Oracle

1. Registering Zap Oracle

2. Create your first data Endpoint

3. Different way to provide data

* On-chain Oracle

* Off-chain Oracle

* Subscription Oracle

# Getting Data Feeds

* On-chain Users:

* Off-chain Users

Linked Articles:

* https://medium.com/@simondlr/introducing-curation-markets-trade-popularity-of-memes-information-with-code-70bf6fed9881

* https://blog.relevant.community/how-to-make-bonding-curves-for-continuous-token-models-3784653f8b17

