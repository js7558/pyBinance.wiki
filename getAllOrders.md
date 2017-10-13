### DESCRIPTION
Retrieves a list of orders for an asset with GET on /api/v3/allOrders
                
### INPUTS
python dictionary of input parameters as specified in the Binance API documentation      
   
      {'symbol':'SALTBTC','recvWindow':123435234,'limit':8}                                                                                                                           
               
### OUTPUTS
returns a json object as specified in the API documentation or 0 if there was a problem

### NOTES

This method requires signing, so make sure to specify apikey and secret as below
              
### EXAMPLE
bn = Binance()

bn.setSecretKey(readConfig('secret'))

bn.setAPIKey(readConfig('apikey'))

queryParams['symbol'] = 'BNBBTC'

myorder = bn.getAllOrders(queryParams)
