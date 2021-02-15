# INTRODUCTION TO ZAP

****_Introduction to the ZAP Platform, Oracles, Contracts, Bonding Curves & Tools_****

## What is ZAP?

The ZAP Protocol utilizes blockchain technology (Ethereum, and more!) to provide a decentralized platform to enable:

* Marketplace for oracle data-providers

* Individualized oracle subscription services

* Utilization of the $ZAP ERC20 token as the primary cryptocurrency in the ecosystem

* Creation of other Ethereum tokens (e.g., ERC20 & others) using Bonding Curves that are used for crowdfunding and many other Dapp variations


## Who can Benefit from ZAP?


**Data Providers (ZAP Oracles):** Provide your data or join other data-providers in a decentralized data-feed service. You use a Bonding Curve pricing model built into ZAP Contracts to determine the price for your data and receive $ZAP as payment when responding to users. Your ZAP Oracle provides data or services through:

* Query/Response method: The Oracle listens to queries in form of an event that occurs on the blockchain, and responds to that query with the data, and receives $ZAP as payment.

* Subscription method: The Oracle can receive $ZAP payment for a subscription that will last a certain amount of [blocks](https://ethereum.org/en/developers/docs/blocks/) depending on its price, and provide data continuously to consumers that have subscriptions in that period.

**Data-Consumers:** Users have a unique way to purchase data, while developers can utilize the library of integrated, decentralized data into their apps or dapps.

****Individuals & Companies:**** Users innovate and design tokenized services built with ZAP contracts in a simple, secure and decentralized way. Secondarily, this enables minting their own tokens with a Bonding Curve pricing mechanism to provide incentive for early adopters.



## ZAP & Bonding Curve Pricing Model
 
The ZAP Platform utilizes Bonding Curve mechanics as the pricing mechanism for data providers, otherwise known as [oracles](https://ethereum.org/en/developers/docs/oracles/#top). Zap oracles use a bonding curve to determine the price structure for each data feed. This bonding curve (a) serves as a pricing model to encourage early users, (b) ensures price stability (i.e., in the case of flat Bonding Curve), and/or (c) encourages price speculation of the data feed.



### Introducing 'Dots'
 
‘Dots’ are currencies within the Zap oracle ecosystem. Oracles define an 'endpoint', which is a specific bonding curve and data schema, to determine the price in $ZAP of each DOT on that curve. Then, users spend $ZAP to bond to and receive DOTS. DOTS only exist within the ZAP Contracts platform to facilitate Users-Oracles transactions. DOTS can't be moved outside of the platform (Dots are not ERC20 tokens).
 
Users holding DOTS are incentivized to (**a**) bring others to participate in the same data feed and (**b**) bring competing oracles into the marketplace. Both of these require the bonding of $ZAP, which will reduce liquidity, driving up the underlying value of all oracles on the network. Data-providers are also incentivized to bring similar data providers onto the network, since oracles are more secure (and thus more profitable for the providers) when constructed from bundled data feeds from multiple providers. This is a unique aspect of the ZAP Oracles Ecosystem; that is, the encouragement of competition to add value to the network.


### DOT Usage

* DOTS are used to query an Oracle's endpoint for data feed, 1 DOT = 1 QUERY

* DOTS are used to start a subscription service with an Endpoint 1 DOT = 1 BLOCK TIME

* DOTS are used for speculating and profiting on an accurate prediction of the value of an endpoint's bonding curve and data feed.




_More information about curation market:_

[Curation Markets is a model that allows groups to more effectively coordinate & earn from value they co-create around shared goals.](https://medium.com/@simondlr/introducing-curation-markets-trade-popularity-of-memes-information-with-code-70bf6fed9881)

https://blog.relevant.community/how-to-make-bonding-curves-for-continuous-token-models-3784653f8b17






## Using Bonding Curves w/DOTS in ZAP Contracts

* ZAP Contract bonds help users and Oracles establish their data-feed service transactions in several ways:
  
  *  Users Bond $ZAP for DOTS at a price set by Oracle on specific data feeds Endpoint or

  * Users Unbond DOTS that are already bound to specific Endpoint for $ZAP

* The Bond/Unbond process allows users to purchase DOTS with $ZAP and redeem DOTS to have the $ZAP sent to their address. The processes is:

  * Bond $ZAP -> Receive DOTS -> Spend DOTS on queries/subscriptions

  * Unbond unused DOTS -> Received $ZAP back at price of the DOTS on the Bonding Curve


* The $ZAP amount that will be required at bond or be refunded at unbond can be determined by 2 factors:
  
  * Bonding Curve price

  * Current bound (DOTS) on that Endpoint


**_DOTS can be used not only to pay for queries, subscription service, but also for Endpoints speculation, Users can make more $ZAP by predicting if the Endpoint will have more DOTS bound to it in the future_**
 


## Example

* Alice is an Oracle that offers Endpoint  Price Prediction  with Bonding Curve 5 + x^2

* This Endpoint has 1 (DOTS) bound to it by some users

* Bob decide to purchase 1 query (1 DOT) to trigger his on-chain contract

* The current (DOTS) price is 5+2^2 = 9 $ZAP

* Bob bonds 55 $ZAP, to Alice Price Prediction Endpoint, receiving 1 (DOT) in escrow

* Bob then query the Endpoint using his contract , 1 (DOT) is transferred from his ownership to Alice ownership, Bob's contract receives the response and 
triggers a function.

* Alice now has 2 (DOTS) bond, with 1 DOT under her ownership that she can unbond and receive 9 $ZAP (assuming no other (Dots) are used or being unbond)

* Next (DOTS) price will be  5+3^2 = 14 $ZAP

**Bob can earn more $ZAP with bonding and unbonding DOTS without using (DOTS) for any data services in this example:**

* Bob is predicting that this endpoint will be popular, he bonds 1 (DOT) for the price of 14 $ZAP

* Alice's Endpoint now has 3 (DOTS) bound to it

* The next user bonds 1 (DOT) to Alice at the price of 5+4^2 = 21 $ZAP

* If Bob unbonds his (DOT) now instead of using it to query or subscribe, he can receive 21 $ZAP instead of 14 $ZAP he has paid

* Other user will have 14 $ZAP if they unbond after Bob, or they can speculate and wait for new user comes in and bond to increase the price


## Introducing ZAP Contracts

To achieve this goal, ZAP Contracts are created on Ethereum blockchain (Mainnet and Kovan Testnet also available). ZAP Contracts is the backbone for the platform and include keys features:

* Facilitate Oracles/Service creation with Bonding Curve pricing model

* $ZAP management

* Facilitate data queries and response

* Manage Subscriptions

* Facilitate Token creation with Bonding Curve pricing model

To learn more , check out our [ZAP Contracts](https://zapproject.gitbook.io/zapproject/zap-contracts) section


## Create Your First Oracle

###   Registering ZAP Oracle

When you create a ZAP Oracle, it involves registering your custom information on a Registry contract, information such as public key, title, and unlimited parameters you can set under params, your Ethereum address that you use to register will be your Oracle's owner address and your identity within the data-provider’s ecosystem.

After you successfully register your information with ZAP Registry, time to create your first data Endpoint , to tell users you have particular data to provide. You can create as many Endpoints as you want.

###  Create Your First Data Endpoint

A data Endpoint is one particular data service under a ZAP Oracle. A ZAP Oracles provides an unlimited number of Endpoints for different data they want to provide.

Endpoint consist of:

* Name: description or title of data service you want to provide

* Curve: an equation of the endpoint's data price, or Bonding Curve

* Params: extra metadata about this endpoint

To create an Endpoint, you register that Endpoint with the ZAP Registry contract with method initiateProviderEndpoint with all the information required, using your Oracle's address. Once initiated, the Endpoint is visible to all users and you can start listening to Query or Subscription to provide data. 
 
**But wait, how do Queries and Subscription work ? Let's break that down...**

## Different Ways To Provide Data

ZAP Oracles provide data in several ways and there are several ZAP Contract options for flexibility and better users experience. For each use case, there is a template to help speed up the process:
 
 
**Case 1 - On-chain Oracle:**

* Oracle is an Ethereum contract that receives a query from the user and responds by either emitting a response event or calling the user's contract callback method.

**Case 2 - Off-chain Oracle:**

* Endpoint that is NOT an Ethereum contract. This Oracle listens to a user's query using their own method. For example, a server listening to query events from the user and responding automatically. Oracle can choose to use Zap-term to watch and respond to the query in real-time manually. Responding can involve emitting events or calling user's callback method.

**Case 3 - Subscription Oracle:**
 
* An Oracle that doesn't watch for queries, but provides a subscription to a certain data set for a period of time the user wishes to enact through bonding & subscribing to the endpoint.


## Getting Data Feeds

Users can receive data in multiple ways. Data-consumers can be (a) contracts that implement callback methods to receive data from Oracles, (b) applications that listen to response events emitted from Oracles, or (c) applications that use bond DOTS to receive data from encrypted communication with Oracles.

### On-chain Users:

ZAP Oracle users can be an Ethereum contract that requests data from ZAP Oracle, thereby implementing a callback method to react to results received from Oracle.

### Off-chain Users:

ZAP Oracle Users can also be any off-chain users/applications that receive data from Oracle. An example would be trading bots executing trades based on price response from Oracle. Another example would be an app that alerts based on weather information received from Oracle. You can use Zap-term to query and receive responses from Oracle manually.

## Explore Zap Oracles at https://zap.org

