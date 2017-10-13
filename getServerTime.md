### DESCRIPTION
Gets the server time with GET /api/v1/time
                
### INPUTS
None                                                                                                                         
               
### OUTPUTS
The value in the serverTime attribute of the resulting json file in milliseconds

### NOTES
              
### EXAMPLE
bn = Binance()

servertime = bn.getServerTime()