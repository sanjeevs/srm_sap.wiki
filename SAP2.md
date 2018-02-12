This design consists of 2 [SAP1](https://github.com/sanjeevs/srm_sap/wiki/SAP1) designs instantiated with the host block.
The hierarchy of the block is shown below. ![below](https://github.com/sanjeevs/srm_sap/blob/master/docs/sap2_dut.jpg)

The address map of the block with both the SAP1 instantiated is shown below. ![below](https://github.com/sanjeevs/srm_sap/blob/master/docs/sap2_addr_map.jpg)

The SAP2 testbench instantiates the host agent for accessing both the SAP1 instances. It also reuses the other adapters from lower level testbenches by instantiating them for each instance of SAP1. The high level organization is shown below. ![below](https://github.com/sanjeevs/srm_sap/blob/master/docs/sap2_tb.jpg)

As in other testbenches, the testwriter can reuse the same [block level sequence](https://github.com/sanjeevs/srm_sap/wiki/Sequence) to run unchanged on both the instances of SAP1 under different adapters.
```
  // Run on SAP1_0 instance
  reg_seq.initialize(.regmodel(regmodel.sap1_0.blockA), .handle(host_handle));
  reg_seq.start(null);

  // Run on SAP1_1 instance
  reg_seq.initialize(.regmodel(regmodel.sap1_1.blockA), .handle(host_handle));
  reg_seq.start(null);
  
  // Run background on instance SAP1_0  
  backdoor_adapter.prefix = "tb.dut.sap1_0.blockA"; 
  reg_seq.initialize(.regmodel(regmodel.sap1_1.blockA), .handle(backdoor_handle));
  reg_seq.start(null);

  // Run same sequence again on instance SAP1_1
  backdoor_adapter.prefix = "tb.dut.sap1_1.blockA"; 
  reg_seq.initialize(.regmodel(regmodel.sap1_1.blockA), .handle(backdoor_handle));

```
