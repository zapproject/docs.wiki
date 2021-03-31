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

* Coordinator: [0xb007eca49763f31edff95623ed6c23c8c1924a16](https://etherscan.io/address/0xb007eca49763f31edff95623ed6c23c8c1924a16)
* Registry: [0xc7ab7ffc4fc2f3c75ffb621f574d4b9c861330f0](https://etherscan.io/address/0xc7ab7ffc4fc2f3c75ffb621f574d4b9c861330f0)
* Dispatch: [0xac0f9620c5940085eb5f3a07210d890aa4ceee11](https://etherscan.io/address/0xac0f9620c5940085eb5f3a07210d890aa4ceee11)
* Bondage: [0x188f79b0a8edc10ad53285c47c3feaa0d2716e83](https://etherscan.io/address/0x188f79b0a8edc10ad53285c47c3feaa0d2716e83)
* Arbiter: [0x131e22ae3e90f0eeb1fb739eaa62ea0290c3fbe1](https://etherscan.io/address/0x131e22ae3e90f0eeb1fb739eaa62ea0290c3fbe1)
* Database: [0x02647d32b2633cf89434d8f371658b6a74d55bf9](https://etherscan.io/address/0x02647d32b2633cf89434d8f371658b6a74d55bf9#readContract)
* Token Dot Factory: [0x73c082CC3bD5360B1003983752c3641D0d4E34f6](https://etherscan.io/address/0x73c082CC3bD5360B1003983752c3641D0d4E34f6#readContract)

### Kovan Addresses:

* Coordinator: [0x0014f9acd4f4ad4ac65fec3dcee75736fd0a0230](https://kovan.etherscan.io/address/0x0014f9acd4f4ad4ac65fec3dcee75736fd0a0230)
* Registry: [0x321C850Bf38B96a942bED941A3E95E0b8DdC1F8E](https://kovan.etherscan.io/address/0x321c850bf38b96a942bed941a3e95e0b8ddc1f8e)
* Dispatch: [0x6b6afd3fc0a7f47d48f9c5fc13375a40e70bbbd3](https://kovan.etherscan.io/address/0x6b6afd3fc0a7f47d48f9c5fc13375a40e70bbbd3)
* Bondage: [0xffdff0c05d5566c50307dcbdc63b45e2e24a095d](https://kovan.etherscan.io/address/0xffdff0c05d5566c50307dcbdc63b45e2e24a095d)
* Arbiter: [0xf448c11f18a9aabaa8940a4641cae2e9fbe9ebd7](https://kovan.etherscan.io/address/0xf448c11f18a9aabaa8940a4641cae2e9fbe9ebd7)
* TokenDotFactory: [0x0A708D5c7579726D8DdC95420b1D5e17984BAd5b](https://kovan.etherscan.io/address/0x0A708D5c7579726D8DdC95420b1D5e17984BAd5b#readContract)





## Registry Contract

<a href="https://ibb.co/0CFMR1b"><img src="https://i.ibb.co/wSwWF8m/image.png" alt="image" border="0"></a>

## Bondage Contract

<a href="https://ibb.co/QFbLmDR"><img src="https://i.ibb.co/TBv6hWS/image.png" alt="image" border="0"></a>


## Dispatch Contract


<a href="https://ibb.co/zfH2kK3"><img src="https://i.ibb.co/3hYFJtx/image.png" alt="image" border="0"></a>



## Arbiter Contract


<a href="https://ibb.co/zVj5cxB"><img src="https://i.ibb.co/9HzvXg1/image.png" alt="image" border="0"></a>


# Additional Contracts & Packages


## Provider Contract

<a href="https://ibb.co/6yWm1vS"><img src="https://i.ibb.co/4FV7YsL/image.png" alt="image" border="0"></a>



## Subscriber Contract

<a href="https://ibb.co/DbmNJp8"><img src="https://i.ibb.co/1nB3g6d/image.png" alt="image" border="0"></a>


## Token Factory 


<a href="https://ibb.co/9vNgW2W"><img src="https://i.ibb.co/wLRg4C4/image.png" alt="image" border="0"></a>

## Curve Contract

<a href="https://ibb.co/K6QQFVR"><img src="https://i.ibb.co/Y2KKpfY/image.png" alt="image" border="0"></a>








