The full chip SAP1 instantiates the block level design [BlockA](https://github.com/sanjeevs/srm_sap/wiki/blockA) with a host block. This is shown below ![below](https://github.com/sanjeevs/srm_sap/blob/master/docs/sap1_dut.jpg)
The host block decodes the host transaction on the bus as per the address map and converts it to a pio transaction that is sent to "*blockA*". The address map of Sap1 is shown below![below](https://github.com/sanjeevs/srm_sap/blob/master/docs/sap1_addr_map.jpg)

The uvm testbench for the design instantiates the host adapter and agent for access to the block. It also instantiates the backdoor adapter and the Pio adapter from the block level. This is shown below![below](https://github.com/sanjeevs/srm_sap/blob/master/docs/sap1_tb.jpg)

This allows the same [block level sequence](https://github.com/sanjeevs/srm_sap/wiki/Sequence) to run unchanged on all the 2 adapters in the [test](https://github.com/sanjeevs/srm_sap/wiki/SAP1 Test). The selection is done by the test writer by passing the correct handle to the sequence.  For example the test writer can save simulation time by using background access. If the internal path is not known, time can still be saved by running the sequence on the internal Pio bus rather than the host bus. For background sw traffic it may be desirable to run it on the host agent.

