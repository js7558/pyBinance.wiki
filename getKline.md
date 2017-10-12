### DESCRIPTION
Gets the kline intervals from GET /api/v1/kline
                
### INPUTS
python dictionary of input parameters as specified in the Binance API documentation
         
            {'symbol':'SALTBTC','limit':5,'startTime':1507045646123,'endTime':1507045646456,'interval':'5m'}   
               
### OUTPUTS
returns a json object as specified in the API documentation or 0 if there was a problem

### NOTES
None
              
### EXAMPLE
bn = Binance()

queryParams['symbol'] = 'ETHBTC'

queryParams['interval'] = '5m'

queryParams['limit'] = 10

klines = bn.getKline(queryParams)
