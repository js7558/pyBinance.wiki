### DESCRIPTION
Gets the order book for a given asset with GET /api/v1/depth
                
### INPUTS
python dictionary of input parameters as specified in the Binance API documentation
         
           ex.  {'symbol':'SALTBTC','limit':5} 
               
### OUTPUTS
returns a json object as specified in the API documentation or 0 if there was a problem

### NOTES
The documentation says limit <= 100 but seems to be at odds with how the system behaves. Trying various values resulted in an error message
              
          {"code":-1100,"msg":"Illegal characters found in parameter 'limit'; legal range is '50, 20, 100, 500, 5, 200, 10'."}

### EXAMPLE
bn = Binance()

queryParams['symbol'] = 'ETHBTC'

orderBook = bn.getOrderBook(queryParams)
