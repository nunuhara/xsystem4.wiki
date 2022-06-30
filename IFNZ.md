`IFNZ`

### Instruction Arguments
`int32 addr` - The address to jump to

### Stack Arguments
`int32 test` - The test value

### Description
Jump to an address if the test value is non-zero.

### Example
        PUSH 0x1   ; test value
        IFZ label  ; jump to 'label' (if test value is non-zero)
        PUSH 0x0   ; not executed
    label:
        PUSH 0x1   ; executed
