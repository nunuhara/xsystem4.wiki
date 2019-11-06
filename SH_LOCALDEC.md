`SH_LOCALDEC <varno>`

### Instruction Arguments
`int32 varno` - The index of the variable to decrement

### Stack Arguments
None.

### Description
Decrement the value of a local variable.

### Example
    SH_LOCALDEC 0x3 ; stack: [], and localpage[3] = localpage[3]-1

This is equivalent to,

    PUSHLOCALPAGE ; stack: [pageno]
    PUSH 0x3      ; stack: [pageno, 3]
    DEC           ; stack: [], and localpage[3] = localpage[3]-1