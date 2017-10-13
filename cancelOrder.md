### DESCRIPTION
Cancels an order as DELETE on /api/v3/order
                
### INPUTS
python dictionary of input parameters as specified in the Binance API documentation      
   
      {'symbol':'BNBBTC','orderId':112234}                                                                                                                           
               
### OUTPUTS
returns a json object as specified in the API documentation or 0 if there was a problem

### NOTES

This method requires signing, so make sure to specify apikey and secret as below
              
### EXAMPLE
bn = Binance()

bn.setSecretKey(readConfig('secret'))

bn.setAPIKey(readConfig('apikey'))

queryParams['symbol'] = 'BNBBTC'
  
queryParams['orderId'] = 123456

myorder = bn.cancelOrder(queryParams)
