`SH_LOCALINC <varno>`

### Instruction Arguments
`int32 varno` - The index of the variable to increment

### Stack Arguments
None.

### Description
Increment the value of a local variable.

### Example
    SH_LOCALINC 0x3 ; stack: [], and localpage[3] = localpage[3]+1

This is equivalent to,

    PUSHLOCALPAGE ; stack: [pageno]
    PUSH 0x3      ; stack: [pageno, 3]
    INC           ; stack: [], and localpage[3] = localpage[3]+1