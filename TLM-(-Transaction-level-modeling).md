Transaction level modeling (TLM) is a standard mechanism to communicate data between components. It handles the entire process of communication.
Here data is represented as transactions that will flow in and out of different components via special ports called TLM interfaces.   
There are two scenarios:  
1. Control flow: This flow initiates transactions.    
2. Data flow:  This flow says the data flow between components.

### TLM provides    
1. unidirectional, bidirectional, or broadcasting manner communication between components.   
2. One component to multiple components connection.    
3. The mechanism uses task and function methods to establish a connection.    
4. FIFO can hold transactions and get them based on the requirement.    
5. Connection to different programming language.   

### Advantages of TLM    
1. Reusable in different verification environments.   
2. Ports can be replaced easily by changing port declaration and methods.   





   
    

## put operation  
Using TLM `put` port any component can send data to another component. Implementation of the `put` port must be defined in receiving component.    

![put drawio](https://user-images.githubusercontent.com/113421183/200116693-5eca5ecc-a52b-497f-a558-03a8016d3535.png)


Component A initiates the transaction and sends a request to Component B if the data flow is from Component A to Component B then such kind of scenario could be implemented with put operation.    

The port can be either blocking or nonblocking, it will decide whether the `put` method will block the execution in the initiator until the responder accepts the object.   

## TLM Blocking put port    
There are 3 classes in put operation:  
1. uvm_blocking_put_port  
      This class will be used inside the class which initiates transaction.   
    `uvm_blocking_put_port #(parameter) port_inst`    
  
2. uvm_blocking_put_export   
      This class will be used inside the class which will respond to the transaction.    
     `uvm_blocking_put_export #(parameter) export_inst`     

3. uvm_blocking_put_imp    
      This class handles the entire process of communication. It consists of the methods that could be used to send the data between port and export.   
      `uvm_blocking_put_imp #(parameter , current_class_name) imp_inst`     

**Note**   
Export cannot be the end point of the communication, the last port must be implementation.