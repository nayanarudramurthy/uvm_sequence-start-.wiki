# Starting the Sequence  
By calling the start() method of a sequence and supplying a pointer to the sequencer it will use to transmit sequence items to a driver, a sequence can be started. In the sequence, the body task is run after the start() method assigns the sequencer pointer to the sequencer handle called m_sequencer. The start method returns when the sequence body task is completed. Start() is a blocking function since it waits for the body task to complete and thus requires interaction with a driver.   

The sequence will get executed upon calling the start of the sequence from the test.    
  
     sequence_name.start(sequencer_name);   

**Start method definition** 

     virtual task start ( uvm_sequencer_base sequencer,      
                         uvm_sequence_base parent_sequence = null,    
                         int this_priority = 1,         
                         bit call_pre_post = 1);   

| Arguements |Description|   
|:-----------|:---------|     
| sequencer | It is necessary to provide the sequencer on which to start a sequence |    
| parent_sequence | The sequence from which the current one was called is referred to as the parent_sequence. If parent_sequence = null, then this parent is the root parent sequence|       
|this_priority| By default this_priority takes the priority of its parent sequence |   
|call_pre_post | By default call_pre_post = 1, then pre_body and post_body will be called. If call_pre_post = 0, then pre_body and post_body will not be called |     


During sequence execution following methods are called.   

| Method type |Methods|Description|      
|:-----------|:---------|:---------|     
|task | pre_start | It is a user-definable callback that is called before the optional execution of the pre_body task.|
|task | pre_body |  This is intended to be executed before the body method|  
|task | pre_do | It is a user-definable callback task that is called on parent sequence (if any) before the item is randomized and after sequence has issued wait_for_grant() call.|
|function|mid_do| It is a user-definable callback function that is called after the sequence item is randomized, and just before the item is sent to the driver.|
|task|body| It is the content of the body method that determines what the sequence does |  
|function|post_do|It is a user-definable callback function that is called after completing the item using either put or item_done methods.|
|task|post_body| This is intended to be executed after the body method |
|task|post_start| It is a user-definable callback that is called after the optional execution of the post_body task.|

**Note**  
   1. mid_do and post_do are always function.       
   2. pre_start and post_start are always called.   

**Example 1**   

        class sequence1 extends uvm_sequence#(transaction);   
          `uvm_object_utils(sequence1)   

          function new(input string name="sequence1");
           super.new(name);
          endfunction
 
          virtual task pre_start();
           `uvm_info("SEQ1","Pre-Start",UVM_MEDIUM)
          endtask
       
          virtual task pre_body();
           `uvm_info("SEQ1","Pre-Body",UVM_MEDIUM)
          endtask
 
          virtual task pre_do(bit is_item);
           `uvm_info("SEQ1","Pre-Do",UVM_MEDIUM)
          endtask
 
          virtual function void mid_do(uvm_sequence_item this_item);
           `uvm_info("SEQ1","Mid-Do",UVM_MEDIUM)
          endfunction
 
          virtual task body();
           `uvm_info("SEQ1","Body",UVM_MEDIUM)
            repeat(2) begin
            req=transaction::type_id::create("req");  
            start_item(req);
            assert(req.randomize());
            finish_item(req);
            end
          endtask
 
          virtual function void post_do(uvm_sequence_item this_item);
           `uvm_info("SEQ1","Post-Do",UVM_MEDIUM)
          endfunction
 
          virtual task post_body();
           `uvm_info("SEQ1","Post-Body",UVM_MEDIUM)
          endtask
 
          virtual task post_start();
           `uvm_info("SEQ1","Post-Start",UVM_MEDIUM)
          endtask

        endclass                                                                  

        class test extends uvm_test;
         `uvm_component_utils(test)

          sequence1 s;
          environment env;
          function new(string name="test",uvm_component parent=null);
           super.new(name,parent);
          endfunction

          virtual function void build_phase(uvm_phase phase);
           super.build_phase(phase);
           env = environment::type_id::create("env",this);
           s=sequence1::type_id::create("s");
          endfunction

          virtual task run_phase(uvm_phase phase);
           s.start(env.a.seqr,null,0,1); // call_pre_post = 1
          endtask      


In the above example, we extended sequence1 from the uvm_sequence and for that, we created a factory in the method by using the create method. Also we have initialized the Factory registration Macro after that we declared the constructor method.A test class is extended using  uvm_test class and inside that test class we declared the handle for sequence class as s and during its run phase we defined start method using sequence_handle.start().  

When start method is called, in the background pre_start, post_start, pre_body, post body, pre_do, mid_do, post_do are created and it is executed internally. In case if we declare any statements inside this functions even it is executed along with the task body.     

**Output**  

 If call_pre_post = 1, pre_body and post_body will be executed.   
![call_pre_post = 1](https://user-images.githubusercontent.com/113421183/198844958-c1d1e7f5-bf07-48f0-bb52-ebd5cbf4905e.png)  

*  During the run_phase of test class we declared start method and inside that we declared call_pre_post argument value as 1. This makes the start method to create pre_body and post_body along with all do sub_macros.

 If call_pre_post = 0, pre_body and post_body will not be executed.   
![call_pre_post = 0](https://user-images.githubusercontent.com/113421183/198844979-b15a45dd-e04e-4e4f-8841-f5c70fb6ff1e.png)  

* During the run_phase of test class we declared start method and inside that we declared call_pre_post argument value as 0. This makes the start method to create only do sub_macros leaving the pre and post body.  


* # Nested Sequence:-
**Example 2:-**

              class sequence1 extends uvm_sequence #(transaction);
             `uvm_object_utils(sequence1)

              function new(input string name="sequence1");
              super.new(name);
              endfunction
              virtual task pre_body();
             `uvm_info("SEQ1","Pre-Body",UVM_NONE)
              endtask

              virtual task body();
             `uvm_info("SEQ1","Body",UVM_NONE)
              endtask

              virtual task post_body();
              `uvm_info("SEQ1","Post_Body",UVM_LOW) 
              endtask
              endclass

              class sequence2 extends uvm_sequence #(transaction);
              `uvm_object_utils(sequence2)
              sequence1 seq;
              function new(input string name="sequence2");
              super.new(name);
              endfunction
              virtual task pre_body();
              `uvm_info("SEQ2","Pre-Body",UVM_NONE)
              endtask

              virtual task body();
              `uvm_info("SEQ2","Body",UVM_NONE)
              seq=sequence1::type_id::create("seq");
              seq.start(null);

              endtask

              virtual task post_body();
              `uvm_info("SEQ2","Post_Body",UVM_LOW)
              endtask
              endcalss


**Explaination:-**
The above example is same as that of example2 slight change is that,  we are extending sequence1, sequence2 from uvm_sequence. Inside sequence2 we are calling sequence1 using start() method.  When start method is called, in the background pre_body, body, post_body are created and it is executed internally.  


Output Snap:-

![Screenshot (422)](https://user-images.githubusercontent.com/113416951/198956589-5f05f18c-6fe2-40d5-aea8-2d1176edf7c6.png)



**Explaination:-**
When we are calling sequence1 inside sequence2.  Execution flow is in a way that first the pre_body and body statements of sequence2 are executed and then, pre_body,body, post_body statements are getting executed. Lastly, the post_body statement of sequence2 is getting executed.


**Flowchart:-**

![Untitled Diagram-Page-17 drawio](https://user-images.githubusercontent.com/113416951/198958804-8e940eec-34b2-462c-a817-2c5411b5269a.png)



**Note:-**No statements are getting skipped using start() method.


