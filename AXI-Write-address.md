### Write address signals   
|Signals| Source| Supporting version| Description|    
|-----|-------|-------|--------|   
|AWID[x:0]| Master| AXI3 and AXI4| Provides ID for each transaction|      
|AWADDR[31:0]| Master| AXI3 and AXI4| Address for write request|   
|AWLEN[7:0]| Master| AXI4| Number of transfers support in each transaction|   
|AWSIZE[2:0]| Master| AXI3 and AXI4| No. of bytes to be transferred in each beat|    
|AWBURST[1:0]| Master| AXI3 and AXI4| Indicates type of burst to be performed|   
|AWLOCK Manager| Master| AXI4| Indicates the atomic characteristics of the transaction|
|AWCACHE[3:0]| Master| AXI3 and AXI4| This signal indicates the system performance|
|AWPROT[2:0]| Master| AXI3 and AXI4| Provides system-level security and privileged access to each transaction.|
|AWQoS[3:0]| Master| AXI4| Use to prioritize the transactions|
|AWREGION[3:0]| Master| AXI4| Region identifier|
|AWVALID| Master| AXI3 and AXI4| Use to validate the associated signal in order to pass valid information.| 
|AWREADY| Slave| AXI3 and AXI4| Indicates weather slave is ready for the transactions.|