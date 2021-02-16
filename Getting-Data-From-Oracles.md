# Getting Data From Oracles

Users can utilize purchased data from Zap Oracles in their dapps or apps. Zap provides templates for offchain and onchain solutions

## On-chain Solution

Dapps can receive data from ZAP Oracles by implementing a callback method that matches the data type users expect from the Oracle. ZAP Platform provides multiple types of Responses as demonstrated below :

 
### Response method     ### Response Type   ### Callback to implement

respondBytes32Array    bytes32[]            callback(id,response)

respondIntArray        int[]                callback(id, response)
respond1
respond2
respond3
