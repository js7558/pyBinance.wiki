### DESCRIPTION
Creates an order as POST on /api/v3/order if testFlag not specified  or /api/v3/order/test if testFlag=True
                
### INPUTS
python dictionary of input parameters as specified in the Binance API documentation         
                                                                                                                                 {'symbol':'SALTBTC','side':'BUY','type':'LIMIT','timeInForce':'GTC','quantity':1.0,'price':2.0,'newClientOrderId':'123456778'}
               
### OUTPUTS
returns a json object as specified in the API documentation or 0 if there was a problem

### NOTES
Be careful, real money at play here!  Test out with the testFlag=True or with small numbers before you start firing off orders.

The rules around what parameters are mandatory on the Binance documentation are a bit squishy.  For example, the docs say that price and timeInForce are mandatory.  This seems to only be true for orders of type=LIMIT, as specifying these with type=MARKET resulted in error messages from Binance.  The createOrder method accounts for this case but there may be others.

This method requires signing, so make sure to specify apikey and secret as below
              
### EXAMPLE
bn = Binance()

bn.setSecretKey(readConfig('secret'))

bn.setAPIKey(readConfig('apikey'))

queryParams['symbol'] = 'ETHBTC'
  
queryParams['side'] = 'BUY'

queryParams['type'] = 'MARKET'

queryParams['quantity'] = 100.0

receipt = bn.createOrder(queryParams, True)   # this is a test

receipt = bn.createOrder(queryParams)   # this spends money