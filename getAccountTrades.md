### DESCRIPTION
Retrieves account trade history info with GET on /api/v3/myTrades
                
### INPUTS
python dictionary of input parameters as specified in the Binance API documentation.  A
   
      {'symbol':'BNBBTC'}                                                                                                                           
               
### OUTPUTS
returns a json object as specified in the API documentation or 0 if there was a problem

### NOTES

This method requires signing, so make sure to specify apikey and secret as below
              
### EXAMPLE
bn = Binance()

bn.setSecretKey(readConfig('secret'))

bn.setAPIKey(readConfig('apikey'))

queryParams={'symbol':'BNBBTC'}

myorder = bn.getAccountTrades(queryParams)
