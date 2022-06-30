`S_POP`

### Instruction Arguments
None.

### Stack Arguments
`int32 stringno` - The heap index of a string

### Description
Decrement the stack pointer and decrease the reference count of the string object at the top of the stack.

### Example
    S_PUSH 0x1 ; stack: [heap index of string 1]
    S_POP      ; stack: []
