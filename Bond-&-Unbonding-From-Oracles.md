
# Bond/Unbond to Oracles

**The Bonding & Unbonding process serves two primary functions:**

1. Users can  purchase dots with $ZAP.

2. Users can redeem (Dots) to receive $ZAP from Oracles.


## I. Tracking the Price of DOTS

* To purchase data from the ZAP Oracle Marketplace, users call a bond method to convert $ZAP to DOTS (i.e., 1 DOT = 1 query / 1 block in subscription). 
 
* Providers set the price in $ZAP for DOTS through an algorithmic price curve that provides liquidity in accordance with the current state of the bonding curve. 
 
* The Y-axis of the curve shows the current price of each dot in $ZAP. The price of DOTS varies according to where the liquidity currently exists on the curve. 

 
* To calculate the price of the next DOTS (in $ZAP), you follow the formula of the bonding curve, and replace x with issued dot + 1 and refer to the price in $ZAP on the Y-axis. 

<a href="https://imgbb.com/"><img src="https://i.ibb.co/tqWDXqx/bondingcurvee1.png" alt="bondingcurvee1" border="0"></a>

















_In the example above, a total of 80 DOTS have been bonded. The current bond (aka DOT) price is 60 $ZAP_
 

 












**The following table provides some examples of the bonding curve, issued DOTS and the result of the next DOTS price**

<a href="https://ibb.co/B43GVXT"><img src="https://i.ibb.co/Q8QkF2Y/Screenshot-191.png" alt="Screenshot-191" border="0"></a>



* **_ZAP-term CLI tool provides options for calculating price of DOTS_**

* **_Web admin can provide visualization for reviewing price of DOTS_**


## II. Keys to Bonding & Unbonding

### 1. Definitions:

* Bond: Holding a user's $ZAP in a Bond Contract and assigning a number of DOTS from the requested Endpoint to the user

* Unbond: Releasing issued DOTS and redeeming $ZAP to the user


Bonding is akin to buying within the Bonding Curve. In order to bond to the current endpoint on the pricing curve, users submit $ZAP in accordance to its current position on the Y-axis. For example, from above table, if User bonds 9 $ZAP to $ETH Price endpoint, he/she will have 1 new DOT (i.e., the 6th DOT in total) issued.
 
Unbonding is akin to selling within the Bonding Curve. Users can determine the available  liquidity by referring to the current endpoint that is active on the Bonding Curve.
By unbonding previously issued DOTS, $ZAP is sent back to the user’s wallet. 


### 2. Delegate Bond


A user may want to move data from the Oracle to a smart contract or directly to a dapp. In these cases, if a user wants to bond for someone else, a delegate bond method is used. The **_DelegateBond_** function makes this happen.


