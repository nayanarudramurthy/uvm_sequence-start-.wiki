# Starting the Sequence  
By calling the start() method of a sequence and supplying a pointer to the sequencer it will use to transmit sequence items to a driver, a sequence can be started. In the sequence, the body task is run after the start() method assigns the sequencer pointer to the sequencer handle called m_sequencer. The start method returns when the sequence body task is completed. Start() is a blocking function since it waits for the body task to complete and thus requires interaction with a driver.   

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
|task | pre_start | 
|task | pre_body |  
|task | pre_do |  
|function|mid_do|
|task|body|
|function|post_do|
|task|post_body|
|task|post_start|

**Note**  
   1. mid_do and post_do are always function.       
   2. pre_start and post_start are always called.     
