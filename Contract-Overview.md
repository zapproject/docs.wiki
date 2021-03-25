# Main Zap Protocol Contracts 

Zap Protocol’s platform smart contracts exist on the Ethereum blockchain (Mainnet and Kovan Testnet also available) and define the functionality and interactions between entities using the Zap Protocol. Zap Contracts are the backbone of the Zap Protocol and provide keys features such as:

* Facilitation of Oracles/Service creation with customizable Bonding Curve pricing models.
* Enable data queries and responses.
* Manage Subscriptions.
* Facilitate Token creation based on the Bonding Curve pricing model.

## Zap Protocol Consists Of 4 Main Contracts :

### Registry Contract :
* For Data/Service providers, facilitate creating/managing Oracles and Endpoints. Data about Oracles are stored and viewed publicly on the blockchain.

### Bondage Contract :
* Allow users to bond/unbond to Oracles. Users can bond ZAP Tokens to receive DOTS/Secondary Tokens or unbond DOTS/Secondary Tokens to get ZAP Tokens back, all through a Bondage contract.
* Holds DOTS/SecondaryTokens in escrow during subscriptions periods or pending queries. 

### Dispatch Contract :
* Handles the delivery of queried data from data providers to user contracts. 

### Arbiter Contract :
* Handle subscriptions activity, including the subscription’s blocktime start/end, and additional information about subscriptions.




<a href="https://ibb.co/1rB6ZBL"><img src="https://i.ibb.co/2vRNqRy/assets-LZf-JHix-Ia6ja0-Kt-INp-L-Je2c-Bz-AZ8-Q0-KId-Gwv-L-Je-Fl-US5-Pc1-Sl-RW9vt-zapflow.png" alt="assets-LZf-JHix-Ia6ja0-Kt-INp-L-Je2c-Bz-AZ8-Q0-KId-Gwv-L-Je-Fl-US5-Pc1-Sl-RW9vt-zapflow" border="0"></a>




### Mainnet Addresses:

* Coordinator: 0xb007eca49763f31edff95623ed6c23c8c1924a16
* Registry: 0xc7ab7ffc4fc2f3c75ffb621f574d4b9c861330f0
* Dispatch: 0xac0f9620c5940085eb5f3a07210d890aa4ceee11
* Bondage: 0x188f79b0a8edc10ad53285c47c3feaa0d2716e83
* Arbiter: 0x131e22ae3e90f0eeb1fb739eaa62ea0290c3fbe1
* Database: 0x02647d32b2633cf89434d8f371658b6a74d55bf9
* Token Dot Factory: 0x73c082CC3bD5360B1003983752c3641D0d4E34f6

### Kovan Addresses:

* Coordinator: 0x0014f9acd4f4ad4ac65fec3dcee75736fd0a0230
* Registry: 0x321C850Bf38B96a942bED941A3E95E0b8DdC1F8E
* Dispatch: 0x6b6afd3fc0a7f47d48f9c5fc13375a40e70bbbd3
* Bondage: 0xffdff0c05d5566c50307dcbdc63b45e2e24a095d
* Arbiter: 0xf448c11f18a9aabaa8940a4641cae2e9fbe9ebd7
* TokenDotFactory: 0x0A708D5c7579726D8DdC95420b1D5e17984BAd5b







## Registry Contract

<a href="https://ibb.co/m91MsG1"><img src="https://i.ibb.co/WkqY96q/Zap-Registry-contractdiagram.png" alt="Zap-Registry-contractdiagram" border="0"></a>

## Bondage Contract

<a href="https://ibb.co/Lp4cJdL"><img src="https://i.ibb.co/zfKB7Vy/Zap-Bondage-contract-png.png" alt="Zap-Bondage-contract-png" border="0"></a>


## Dispatch Contract


<a href="https://imgbb.com/"><img src="https://i.ibb.co/dKgyHsP/unnamed-10.png" alt="unnamed-10" border="0"></a>



## Arbiter Contract


<a href="https://imgbb.com/"><img src="https://i.ibb.co/tDqtxR9/Arbitercontract-diagram.png" alt="Arbitercontract-diagram" border="0"></a>



# Additional Contracts & Packages


## Provider Contract

<a href="https://ibb.co/qnb5gXS"><img src="https://i.ibb.co/4fBdS9q/Providercontract-diagram.png" alt="Providercontract-diagram" border="0"></a>



## Subscriber Contract

<a href="https://ibb.co/NFYs5Lx"><img src="https://i.ibb.co/wd6RVKy/pasted-image-0-9.png" alt="pasted-image-0-9" border="0"></a>


## Token Factory 


<a href="https://ibb.co/VgRfS7R"><img src="https://i.ibb.co/T4698V6/Token-Dot-Factory-diagram.png" alt="Token-Dot-Factory-diagram" border="0"></a>




# Legacy Contracts & Packages



## ZapJS Packages

[ZapJS Packages](https://zapproject.gitbook.io/zapproject/tools/zapjs-packages) are npm modules to help developers utilize Zap Contracts.

_**Yarn or node is required**_

$ yarn add @zapjs/provider


Packages list :
* zapjs
* ​@zapjs/provider​
* ​@zapjs/subscriber​
* ​@zapjs/registry​
* ​@zapjs/bondage​
* ​@zapjs/dispatch​
* ​@zapjs/arbiter​
* ​@zapjs/zaptoken​


Once the packages are installed, they can be used to call Zap Contracts:

Example with @zapjs/provider package to create Oracle


`​import {ZapProvider} from "@zapjs/provider"`

`import * as Web3 from "web3"`

`const myWeb3 = new Web3("nodeURL")`

`const newOracle = new ZapProvider(yourAddress,{networkId:1,networkProvider:myWeb3})`
