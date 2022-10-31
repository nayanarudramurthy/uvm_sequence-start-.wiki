# Do_Macros

The Concept of UVM Sequnce-do_macros() is same as that of UVM Sequence-start(). But the only difference is here instead of start we use do_macros().

Let us see the sequence diagram


![flow chart me iodraw drawio (1)](https://user-images.githubusercontent.com/113416951/198946129-fda9a8dd-bcc4-4e03-952c-803b01edd228.png)


Explaination:-
Here in the above flow-chart as we can observe that, since we are calling sequence2 it is undergoing only through it's pre-body(), body(), post-body.   
But not sequence1.





* **Example**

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
           `uvm_do(req)
           req=transaction::type_id::create("req");
           start_item(req);
           assert(req.randomize());
           finish_item(req);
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
           `uvm_do(seq)
            endtask
 
           virtual task post_body();
          `uvm_info("SEQ2","Post_Body",UVM_LOW)
           endtask
 
           endclass

    
           class test extends uvm_test;
           `uvm_component_utils(test)
           sequence1 s1;
           sequence2 s2;
           environment env;

           function new(string name="test",uvm_component parent=null);
           super.new(name,parent);
           endfunction


           virtual function void build_phase(uvm_phase phase);
           super.build_phase(phase);
           env=environment::type_id::create("env",this);
           s1=sequence1::type_id::create("s1");
           s2=sequence2::type_id::create("s2");
           endfunction

          virtual task run_phase(uvm_phase phase);
          phase.raise_objection(this);
          s2.start(env.a.seqr);
          phase.drop_objection(this);
          endtask
          endclass
  
          module tb;
          initial
          begin
          run_test("test"); 
          end
          endmodule


**Explaination**:-
In the above code the classes sequence1, sequence2 are extended from uvm_sequence,  with pre_body(), body(), post_body statements. Generally Pre_body statements are executed before the task_body and the post_body statements are executed after the task_body.     

In our example we used do_macros that is uvm_do(req) and uvm_do(seq) to execute the statements of a particular phase and we also extended test class from uvm_test, then we declared the constructor method during its build_phase.  

 we have used phase.raise_objection and  phase.drop_objection to clear the conflicts between the sequencer and the driver which means during the execution of statements of the sequencer and the driver, driver statements are executed prior to sequencer which is a improper execution. Always driver statements should be executed after the execution of sequencer statements. So this type of execution can be achieved by using ithis objection library.  

Now we will check what happens when to call only sequence2 in test.


* **Output Snap:- **

![Screenshot (421)](https://user-images.githubusercontent.com/113416951/198947749-71f7a02b-cde1-4756-8473-73f834e4453a.png)




> **Output Explaination:-**

As we are calling only sequence2 it's going through all the post_body(), body(), pre_body() statements of sequence2.  Escaping sequence1 we are getting only the body statements in sequence2.  So we can say that whatever the extended sequence we are declaring in run task only those are executed,  skipping other sequences.