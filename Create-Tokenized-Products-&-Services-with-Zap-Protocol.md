# Zap ERC20 Token Factory


## Token Providers

`Token Providers create Bonding Curves which mint ERC20 tokens. These tokens, unlike DOTS, can be used outside the Zap Platform.`

Create Secondary Tokens with [TokenDotFactory.sol](https://github.com/zapproject/zap-ethereum-api/blob/master/contracts/lib/platform/TokenDotFactory.sol)
templates.


The web admin provides an interface for engaging with token providers via the 'Token Tools' menu and deploying new token providers based on preloaded template artifacts.

The below provider contract allows users to initialize new curves and provide their own bond and unbound functionality, which can be further customized. When a user bonds or bonds, an ERC20 token is minted or burned respectively.

### Token factory providers may contain the following:

`Since Endpoint specifiers must be unique for any given provider, new curves initialized by on-chain token factory providers must have unique Endpoint specifiers. Ex PlayerA, PlayerB NOT PlayerA, PlayerA.`

`Note that below imports reflect the file structure of ` [Zap Contract Repo](https://github.com/zapproject/zap-ethereum-api/edit/master/contracts/lib/platform/TokenDotFactory.sol) 


## Example Smart Contract Templates for Use-Cases

When matching algorithmic ERC20 token creation with Bonding Curve templates, Zap Protocol users have access to tokens that can be used for voting, crowdfunding, and various dapp use-cases.

### The Templates can be found here:

https://github.com/zapproject/zap-ethereum-api/tree/master/contracts


https://github.com/zapproject/zap-ethereum-api/tree/master/contracts/lib/platform




### Here are a few examples of use cases that can be created using these templates. Remember, you can customize these templates to match your specific needs and design your own Dapp use case.

 
* Decentralized Autonomous Organization (DAOs)
 
Users can create mutually agreed upon governance arrangements through Bonding Curves. Curves are generated for each proposal within the organization and individuals are able to vote on the proposals they want to support by bonding ZAP. At the end of the voting time period, the most bonded proposal will receive all the ZAP bonded from the competing proposals in order to fund the winning proposal. 


* Decentralized Futures Market

Two Bonding Curves are created to issue long and short position tokens on an asset. After a pre-set period of time, the smart contract will check the price of the asset. The losing curve pays out the staked value as a dividend to the holders of the winning curve’s token.


* Decentralized Bounties and Competitions
 
Generate one master Bonding Curve with a problem to be solved, and individuals stake value to this curve. Participants who want to enter the competition would each have their own Bonding Curve. The community would then speculate on who they believe to be the winner by staking to one of the competitors' curves. If the bounty is satisfied the winner would receive the original master value with the speculators on that winner receiving the value staked by the losing curves.






