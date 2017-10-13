### DESCRIPTION
Gets a list of valid symbols currently traded on Binance.    Uses GET to /api/v1/ticker/allPrices. 
Primarily used as input validation for 'symbol' in most API calls but can be used directly if required.
                
### INPUTS
None                                                                                                                         
               
### OUTPUTS
returns python list of current available symbols

### NOTES
This method is primarily used as input validation for 'symbol' in most API calls but can be used directly if required.  We do this because the list of supported assets on Binance changes frequently (they add new ones seemingly every day) so best to retrieve a list dynamically rather than configure a static one in the code.
              
### EXAMPLE
bn = Binance()

mysymbols = bn.getSymbols()