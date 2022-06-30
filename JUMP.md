`JUMP`

### Instruction Arguments
`int32 addr` - The address to jump to

### Stack Arguments
None.

### Description
Jump to an address.

### Example
        JUMP label ; jump to 'label'
        PUSH 0x0   ; not executed
    label:
        PUSH 0x1   ; executed
