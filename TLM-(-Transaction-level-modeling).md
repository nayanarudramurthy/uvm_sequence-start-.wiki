Transaction level modeling (TLM) is a standard mechanism to communicate data between components. It handles the entire process of communication.
Here data is represented as transactions that will flow in and out of different components via special ports called TLM interfaces.    
![Untitled design (1)](https://user-images.githubusercontent.com/113421183/200229326-c6273cdd-77fe-45a1-9bde-d8e15bfd189c.gif)






### TLM provides    
1. unidirectional, bidirectional, or broadcasting manner communication between components.   
2. One component to multiple components connection.    
3. The mechanism uses task and function methods to establish a connection.    
4. FIFO can hold transactions and get them based on the requirement.    
5. Connection to different programming languages.   

### Advantages of TLM    
1. Reusable in different verification environments.   
2. Ports can be replaced easily by changing port declarations and methods.   





   
    

## put operation  
Using TLM `put` port any component can send data to another component. Implementation of the `put` port must be defined in receiving component.    

![put drawio](https://user-images.githubusercontent.com/113421183/200116693-5eca5ecc-a52b-497f-a558-03a8016d3535.png)   
Port will always be the initiator and export will always be the responder      
There are two scenarios:  
1. Control flow: This flow initiates transactions.    
2. Data flow:  This flow says the data flow between components.


Component A initiates the transaction and sends a request to Component B if the data flow is from Component A to Component B then such kind of scenario could be implemented with put operation.    

The port can be either blocking or nonblocking, it will decide whether the `put` method will block the execution in the initiator until the responder accepts the object.   

## TLM Blocking put port    

In Blocking put port the `put` method will block the execution in the sender until the receiver accepts the object.     
There are 3 classes in put operation:  
1. uvm_blocking_put_port  
      This class will be used inside the class which initiates transactions.   
    `uvm_blocking_put_port #(parameter) port_inst`    
  
2. uvm_blocking_put_export   
      This class will be used inside the class which will respond to the transaction.    
     `uvm_blocking_put_export #(parameter) export_inst`     

3. uvm_blocking_put_imp    
      This class handles the entire process of communication. It consists of the methods that could be used to send the data between port and export.   
      `uvm_blocking_put_imp #(parameter , current_class_name) imp_inst`     

> **Note**   
Export cannot be the endpoint of the communication, the last port must be implementation.   

**Example**   

       class component1 extends uvm_component;
        `uvm_component_utils(component1)
  
         int data = 20;
  
         uvm_blocking_put_port #(int) port;
 
         function new(input string path = "Component A", uvm_component parent = null);
          super.new(path, parent);
         endfunction
 
         virtual function void build_phase(uvm_phase phase);
          super.build_phase(phase);
          port  = new("port", this);
         endfunction
 
         task main_phase(uvm_phase phase);
           phase.raise_objection(this);
          port.put(data);
          `uvm_info("PROD" , $sformatf("Data Sent : %0d", data), UVM_NONE);
          phase.drop_objection(this);
         endtask
 
       endclass
       
       class component2 extends uvm_component;
        `uvm_component_utils(component2)

         uvm_blocking_put_export #(int) expo;
         uvm_blocking_put_imp #(int, component2) imp;
    
         function new(input string path = "Component B", uvm_component parent = null);
          super.new(path, parent);
         endfunction
 
         virtual function void  build_phase(uvm_phase phase);
          super.build_phase(phase);
          expo  = new("expo", this);
          imp = new("imp", this);
        endfunction
 
        task put(int datar);
         `uvm_info("CONS" , $sformatf("Data Rcvd : %0d", datar), UVM_NONE);
        endtask
 
       endclass

       class env extends uvm_env;
        `uvm_component_utils(env)

        component1 c1;;
        component2 c2;

        function new(input string path = "env", uvm_component parent = null);
         super.new(path, parent);
        endfunction
 
        virtual function void build_phase(uvm_phase phase);
         super.build_phase(phase);
         c1 = component1::type_id::create("c1",this);
         c2 = component2::type_id::create("c2", this);
        endfunction
 
        virtual function void connect_phase(uvm_phase phase);
         super.connect_phase(phase);
         c1.port.connect(c2.expo);
         c2.expo.connect(c2.imp);
        endfunction
 
       endclass

       module tb;

        initial begin
         run_test("test");
        end

       endmodule


Here data has some value that is of int type so that will be sent from one component to another component. `uvm_blocking_put_port` must be declared inside the class which is sending data, here it is Component1. `uvm_blocking_put_export` and `uvm_blocking_put_imp` must be declared inside the class which is receiving the data in the example it is Component2. The port has to be instantiated with the `new()` method inside the build_phase of the same component.    
In the Component1 class, a handle for the `put_port` class must be created, and using that handle data will be sent by calling the `put()` method. In the Component2 class, a handle for the `put_export` and `put_imp` will be created. Since port declaration blocking is in nature, `put` implementation is a task that has to be defined in the receiver class. In the higher level connect all the ports inside connect_phase.
 
**Output snap**   
 
The output for blocking put operation is shown below.    
![blocking_put](https://user-images.githubusercontent.com/113421183/200134576-d65cc2f0-6ba2-4640-9a31-89299337883c.png)

Here the data which is sent is 20 from Component1 and Component2 receives the data. Here both export and implementation port has been used. We can do without using export but an implementation port must be used.


* The below snap shows the output for blocking put without imp port.  
  
![without_imp](https://user-images.githubusercontent.com/113421183/200134891-b89667f7-9f40-49ba-b9ee-d6268c11264a.png)    
     
If the implementation is not declared there will be an error.    

## TLM Nonblocking put port    
Similar to blocking in nonblocking `uvm_nonblocking_put_port` must be declared and created inside the sender class. `uvm_nonblocking_put_imp`  must be declared and created inside receiving class. 
Instead of `put` here we use `try_put` to know whether the put was successful and `can_put` to see if the receiver is ready to accept the transfer.   

**Example**   
  
       class component1 extends uvm_component;
        `uvm_component_utils(component1)
  
        int data = 12;
  
        uvm_nonblocking_put_port #(int) port;
 
        function new(input string path = "component1", uvm_component parent = null);
         super.new(path, parent);
        endfunction
 
        virtual function void build_phase(uvm_phase phase);
         super.build_phase(phase);
         port  = new("port", this);
        endfunction
 
        task main_phase(uvm_phase phase);
         phase.raise_objection(this);
         repeat(2)begin
         int trans;
         trans = port.try_put(data);
         `uvm_info("PROD" , $sformatf("Data Sent : %0d", data), UVM_NONE);
         if(trans)
           `uvm_info("non blocking",$sformatf("transaction completed"), UVM_MEDIUM)
         else
           `uvm_info("non blocking",$sformatf("transaction failed"), UVM_MEDIUM)
         end
         phase.drop_objection(this);
 
        endtask
 
       endclass

       class component2 extends uvm_component;
        `uvm_component_utils(component2)
 
        uvm_nonblocking_put_imp #(int, component2) imp;
        function new(input string path = "component2", uvm_component parent = null);
         super.new(path, parent);
        endfunction
 
        virtual function void build_phase(uvm_phase phase);
         super.build_phase(phase);
         imp = new("imp", this);
        endfunction
 
        virtual function try_put(int datar);
         `uvm_info("CONS" , $sformatf("Data Rcvd : %0d", datar), UVM_NONE);
          return 1;
        endfunction
      
        virtual function bit can_put();
        endfunction
 
       endclass
 
       module tb;
         initial begin
         run_test("test");
         end
       endmodule     

* Declared and created TLM port in Component1.  
* Declared and created TLM IMP port in Component2.    
* Connect TLM port and IMP port in env class.    
* Call the interface method in component1 to send the transaction(port.try_put(data))   
* Implement an interface method in componennt2 to receive the transaction. `try_put` and `can_put` methods must be implemented since it is a nonblocking port method that has to be a function not a task.   





**Output snap**   
The output for the nonblocking put operation is shown below. 

![nonblocking_put](https://user-images.githubusercontent.com/113421183/200186931-1ee06281-3737-4ec2-bbfa-18a3c193aa83.png)      
 
Here both `try_put` and `can_put` have been used, if `can_put` is not used means a run time error will arise. `can_put` just say whether the receiver is ready to accept the transaction or not.   




