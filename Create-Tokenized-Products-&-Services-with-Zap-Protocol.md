# Zap ERC20 Token Factory


## Token Providers

`Token Providers create Bonding Curves which mint ERC20 tokens. These tokens, unlike DOTS, can be used outside the Zap Platform.`

Create Secondary Tokens with [TokenDotFactory.sol](https://github.com/zapproject/zap-ethereum-api/blob/master/contracts/lib/platform/TokenDotFactory.sol)
templates.


The web admin provides an interface for engaging with token providers via the 'Token Tools' menu and deploying new token providers based on preloaded template artifacts.

The below provider contract allows users to initialize new curves and provide their own bond and unbound functionality, which can be further customized. When a user bonds or bonds, an ERC20 token is minted or burned respectively.

### Token factory providers may contain the following:

`Since Endpoint specifiers must be unique for any given provider, new curves initialized by onchain token factory providers must have unique Endpoint specifiers. Ex PlayerA, PlayerB NOT PlayerA, PlayerA.`

`Note that below imports reflect the file structure of ` [Zap Contract Repo](https://github.com/zapproject/zap-ethereum-api/edit/master/contracts/lib/platform/TokenDotFactory.sol) 