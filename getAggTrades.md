### DESCRIPTION
Gets the compressed, aggregated trades from GET /api/v1/aggTrades
                
### INPUTS
python dictionary of input parameters as specified in the Binance API documentation
         
            {'symbol':'SALTBTC','limit':5,'startTime':1507045646123,'endTime':1507045646456,'fromId':11234}  
               
### OUTPUTS
returns a json object as specified in the API documentation or 0 if there was a problem

### NOTES
Limit uses 500 for values > 500 (i.e. if limit = 6000 then 500 rows are returned). Really large values return an error from Binance.
              
The documentation specifies a type of LONG for fromId, startTime, and endTime.  Python evaluates a 13 digit number (such as an epoch time in ms) as an int, so the type we specify in expected is int for these.  hThis should keep floats or strings from sneaking by and we add some checks to make sure the values are reasonable

### EXAMPLE
bn = Binance()

queryParams['symbol'] = 'ETHBTC'

queryParams['limit'] = 5

queryParams['fromId'] = 123456

tradeList = bn.getAggTrades(queryParams)
