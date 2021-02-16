# Creating a Zap Oracle

**The ZAP Platform has a unique set of tools to ensure that creating an Oracle is as simple as possible. This section shows how users can easily create their own endpoints for their Oracle.**



​Zap-Oracle-Template
 
This example demonstrates how to access the [ZAP-ORACLE-TEMPLATE](https://github.com/zapproject/zap-oracle-template)​ repository. The following utilizes zap.js packages to create an oracle from scratch.



Set up Oracle dir


`$ git clone https://github.com/zapproject/zap-oracle-template.git`

`$ cd zap-oracle-template`

`$ yarn`

## Layout: 


1. Config: data about your wallet, ethereum node, provider's public key, and title.

2. Schema: Your oracle's endpoint list with their parameters and pre-defined query/response schema.

3. Oracle: Template for Create/Manage flow

4. Responder: Stub callback function when query event is received, and return result.

`If your address does not have an Oracle initiated, a new oracle and endpoint will be created when you run yarn start.`


## RUNNING a ZAP ORACLE


​Change config.ts with your ZaAP Oracle's information and implement a response method.

`yarn start`

**`Congratulations, you have successfully created a ZAP Oracle! You can now begin  listening to queries as well as providing responses to subscribers.`**
