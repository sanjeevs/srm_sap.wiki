This is the block level sequence that we would like to run unchanged across multiple testbenches and adapters. It does a basic write and read of the register of "*blockA*".

```
class blockA_srm_reg_sequence extends uvm_sequence;
  `uvm_object_utils(blockA_srm_reg_sequence)
  BlockA regmodel;            // SRM Register Model of BlockA
  srm_base_handle handle;      // Handle to select adapter.
  ....
  virtual task body();
    regmodel.r1_reg_inst.write(handle, exp_data);
    regmodel.r1_reg_inst.read(handle, rd_data);
    if(rd_data != exp_data) begin
      `uvm_error(get_full_name(), 
        $psprintf("Read Mismatch. Reg r1 ReadData=0x%0x, Exp=0x%0x", rd_data, exp_data))
    end
   endtask
endclass  
  
