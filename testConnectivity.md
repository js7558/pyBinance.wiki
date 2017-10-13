### DESCRIPTION
Checks the server connectivity with GET /api/v1/ping
                
### INPUTS
None                                                                                                                         
               
### OUTPUTS
HTTP status code of the request to this URL

### NOTES
None
              
### EXAMPLE
bn = Binance()

ping = bn.testConnectivity()
