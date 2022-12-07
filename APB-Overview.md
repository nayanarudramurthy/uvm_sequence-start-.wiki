# Advanced Peripheral bus (APB)   
The Advanced Microcontroller Bus Architecture (AMBA) protocol family includes the Advanced Peripheral Bus (APB). It is a single-channel protocol that defines a low-cost interface that is designed to use the least amount of power and reduce interface complexity.   
APB is not pipelined. It is used to connect to peripherals with limited bandwidth that don't need the AXI protocol's high performance. In APB, signal transitions are mainly represented at the rising edge of the clock. Every transfer in APB takes a minimum of two clock cycles.     

## Why do we need APB    
* It is used to communicate between high-level components to low-level components through the bridge.   
* APB can interface to any peripherals that are low bandwidth and do not require the high performance of a pipelined bus interface.     
* It helps to reduce system power consumption.       
* It can interface with AHB, AXI and etc..   
   
## Advantages

