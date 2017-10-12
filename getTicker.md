### DESCRIPTION
Gets ticker outputs. There are 3 different APIs exposed for this but they are so similar that they're consolidated here and differentiation is via a passed parameter.
* the 24 hour ticker for a specified asset with GET /api/v1/ticker/24hr
* the current symbol and price for all assets with GET /api/v1/ticker/allPrices
* the current book for all assets with GET /api/v1/ticker/allBookTickers
                
### INPUTS
**type**: All 3 API calls require a tickerType in ['24hr','allPrices','allBookTickers']

Additional input for symbol if tickerType is '24hr':

               {'symbol':'SALTBTC'}

python dictionary of input parameters as specified in the Binance API documentation
                      
### OUTPUTS
returns a json object as specified in the API documentation or 0 if there was a problem

### NOTES
This consolidates 3 separate relatively simple API calls into a single method. 
              
### EXAMPLE
bn = Binance()

queryParams['symbol'] = 'ETHBTC'

24hour = bn.getTicker('24hr',queryParams)

allPrices = bn.getTicker('allPrices')

allBookTickers = bn.getTicker('allBookTickers')
