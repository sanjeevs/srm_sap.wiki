The design blockA has a single 32b register "*r1*" and a 32b wide table of 1024 entries "*t1*". These are accessed by a simple block level bus *Pio*. This is shown below![below](https://github.com/sanjeevs/srm_sap/blob/master/docs/blockA.jpg)
 

The block level testbench is a standard uvm testbench with the agents for Pio interface shown ![below](https://github.com/sanjeevs/srm_sap/blob/master/docs/blockA_tb.jpg)
The register model is generated using *SRM* instead of *uvm_reg* package. The sequence issues read/write operations that cause the generic transaction to be sent to the correct adapter. The adapter then executes the transaction on the agent.  
To save simulation time, a backdoor adapter is added to the env. This will convert the srm generic transaction to direct hdl writes/read using "*uvm_hdl_deposit*" or "*uvm_hdl_read*"