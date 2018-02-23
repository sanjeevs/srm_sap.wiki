Below is an example of a test that runs the same block level [sequence](https://github.com/sanjeevs/srm_sap/wiki/Sequence). The sequence is spawned on a variety of adapters and different instances of the register block.
The various possibilities tested are
1. Use Host adapter and run the sequence on the register block in SAP1_0 and then SAP1_1.   
2. Use Backdoor adapter and rerun the sequence on register block in SAP1_0 and then SAP1_1.
3. Use PIO adapter and rerun the sequence on register block in SAP1_0 and then SAP1_1.

```
class sap2_srm_test extends sap2_base_test;
  `uvm_component_utils(sap2_srm_test)

  function new(string name="sap2_srm_test", uvm_component parent=null);
    super.new(name, parent);
  endfunction

  task run_phase(uvm_phase phase);
    blockA_srm_reg_sequence reg_seq;

    reg_seq = blockA_srm_reg_sequence::type_id::create("blockA_srm_reg_sequence");
    phase.raise_objection(.obj(this));
    wait_for_reset();

    `uvm_info(get_full_name(), ">>Running host adapter on instance sap1_0", UVM_NONE);
    reg_seq.initialize(.regmodel(regmodel.sap1_0.blockA), .handle(host_handle));
    reg_seq.start(null);

    `uvm_info(get_full_name(), ">>Running host adapter on instance sap1_1", UVM_NONE);
    reg_seq.initialize(.regmodel(regmodel.sap1_1.blockA), .handle(host_handle));
    reg_seq.start(null);

    `uvm_info(get_full_name(), ">>Running backdoor adapter on instance sap1_0", UVM_NONE);
    backdoor_adapter.prefix = "tb.dut.sap1_0.blockA";
    reg_seq.initialize(.regmodel(regmodel.sap1_1.blockA), .handle(backdoor_handle));
    reg_seq.start(null);

    `uvm_info(get_full_name(), ">>Running backdoor adapter on instance sap1_1", UVM_NONE);
    backdoor_adapter.prefix = "tb.dut.sap1_1.blockA";
    reg_seq.initialize(.regmodel(regmodel.sap1_1.blockA), .handle(backdoor_handle));
    reg_seq.start(null);

    `uvm_info(get_full_name(), ">>Running pio adapter on instance sap1_0", UVM_NONE);
    reg_seq.initialize(.regmodel(regmodel.sap1_1.blockA), .handle(pio_0_handle));
    reg_seq.start(null);

    `uvm_info(get_full_name(), ">>Running pio adapter on instance sap1_1", UVM_NONE);
    reg_seq.initialize(.regmodel(regmodel.sap1_1.blockA), .handle(pio_1_handle));
    reg_seq.start(null);

    phase.drop_objection(.obj(this));

   endtask
endclass
```
