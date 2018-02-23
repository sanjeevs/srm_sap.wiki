This demo demonstrates the use of the [Simple Register Model](https://github.com/Juniper/simple_reg_model) in generating register model for multiple uvm testbenches. A simple [sequence](https://github.com/sanjeevs/srm_sap/wiki/Sequence) is written that issues read/write operations. The SRM register model converts it to a generic transaction and routes it to the correct adapter. The adapter then executes the transaction on the DUT. 

The focus of this demo is to demonstrate how we can use the same sequence across multiple testbenches from block level to full chip and to system level. Also, the sequences can run on a variety of adapters depending on the intent of the test writer.
 
The demo consists of 3 designs with their own standalone uvm testbenches. 

1. Block Level Testbench (BlockA):
Validate a block level design [BlockA](https://github.com/sanjeevs/srm_sap/wiki/blockA) in a testbench. The blockA has a single register and table and uses an internal bus called PIO(Programmed Input Output) to access configuration. 

2. Chip Level Testbench (SAP1)  
Here the DUT is a chip [SAP1](https://github.com/sanjeevs/srm_sap/wiki/Sap1) that instantiates the host block and BlockA. 

3. System Level Testbench (SAP2) 
The [SAP2](https://github.com/sanjeevs/srm_sap/wiki/Sap2) DUT consists of 2 instances of the SAP1 block, sharing a single host block. This could be a multichip module or a system level environment. 


