This demo demonstrates the use of the [Simple Register Model](https://github.com/Juniper/simple_reg_model) in multiple uvm testbenches.

The focus of this demo is to demonstrate how we can use the same sequence across multiple testbenches from block level to full chip and to system level. Also, the sequences can run on a variety of adapters depending on the intent of the test writer.
 
The demo consists of 3 designs with their own standalone uvm testbenches. 

1. Block Level Testbench (BlockA):
Validate a block level design 'BlockA' in a testbench. The blockA has a single register and table and uses an internal PIO bus to access configuration. 

2. Chip Level Testbench (SAP1)  
Here the DUT is a chip 'SAP1' that instantiates the host block and BlockA. The chip level testbench uses the host bus to access the configuration in BlockA. To speed up simulation time, the sequence
can also use either the internal 'PIO' bus to drive the configuration to the block or background access to directly initialize the configuration. This selection is done dynamically on a per register basis. The key thing is that the block level sequence does not need to change for these new options.


3. System Level Testbench (SAP2) 
This DUT consists of 2 instances of the SAP1 block, sharing a single host block. This could be a multichip module or a system level environment. By constructing a suitable env, the same block level sequence can be used to initialize both the instances of SAP1, using either host or the Pio bus or backdoor.


