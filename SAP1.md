The full chip SAP1 instantiates the block level design [BlockA](https://github.com/sanjeevs/srm_sap/wiki/blockA) with a host block. This is shown ![below](https://github.com/sanjeevs/srm_sap/blob/master/docs/sap1_dut.jpg)
The uvm testbench for the design instantiates the host adapter and agent for access to the block. It also instantiates the backdoor adapter and the Pio adapter from the block level. This is shown ![below](https://github.com/sanjeevs/srm_sap/blob/master/docs/sap1_tb.jpg)

This allows the same block level sequence to run unchanged on all the 3 adapters. The selection is done by the test writer by passing the correct handle to the sequence.  

For full fidelity, the test writer can pass the host handle to the sequence. For faster configuration, the test writer can pass the Pio handle.  This still runs the cycles but does not have the overhead of the host bus. For zero time access, the test writer can use the backdoor handle.