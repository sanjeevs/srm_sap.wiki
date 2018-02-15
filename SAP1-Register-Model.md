# SAP1 Register Model
SAP1 register model just instantiates the blockA register model and assigns it an offset 0xA000_0000.
```
  //------------------------------------------------------
  // Regblock Sap1
  //------------------------------------------------------
  class Sap1 extends srm_node;
  BlockA blockA;

  function new(string name, srm_node parent);
    super.new(name, parent);
    blockA = new(.name("blockA_node_inst"), .parent(this));
    add_child(blockA);
    blockA.set_offset("default", .offset('ha000_0000));
  endfunction

  endclass: Sap1
```
