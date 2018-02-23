Below is the SAP1 test that reuses the same [sequence](http://github.com/sanjeevs/srm_sap/wiki/sequence) from block level. The sequence runs unchanged on both the host and backdoor adapter.
   
```
  reg_seq = blockA_srm_reg_sequence::type_id::create("blockA_srm_reg_sequence");
  
  // Run the sequence through the host agent for full fidelity.
  reg_seq.initialize(.regmodel(regmodel.blockA), .handle(host_handle));
  reg_seq.start(null);
  
   // Run the same sequence again through backdoor.
   reg_seq.handle = backdoor_handle;
   reg_seq.start(null);

   // Run the same sequence directly on blockA internal bus. No cycles are actually run
   // on the host bus which makes it faster than frontdoor but slower than backdoor.
   reg_seq.handle = pio_handle;
   reg_seq.start(null);
```