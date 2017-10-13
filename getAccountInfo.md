### DESCRIPTION
Retrieves account info with GET on /api/v3/account
                
### INPUTS
python dictionary of input parameters as specified in the Binance API documentation.  All inputs are optional in this method, so an empty queryParams dictionary can be passed.
   
      {'symbol':'SALTBTC'}                                                                                                                           
               
### OUTPUTS
returns a json object as specified in the API documentation or 0 if there was a problem

### NOTES

This method requires signing, so make sure to specify apikey and secret as below
              
### EXAMPLE
bn = Binance()

bn.setSecretKey(readConfig('secret'))

bn.setAPIKey(readConfig('apikey'))

queryParams={}

myorder = bn.getAccountInfo(queryParams)
