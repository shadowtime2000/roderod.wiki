Welcome to the `roderod` wiki!

## Pointer Concept
Storing data in `roderod` is a little harder than expected. All data you want stored has to be stored in a pointer, a number which locates the value you want. There are functions to change the pointer you are on and to set the value behind that pointer.

### Logging Data
`log->Logging data->here`

You can also use `{loc}` and `{val}` to get your current pointer and the value of that pointer.

### Changing The Pointer
`up->25` will add 25 to the current pointer  
`down->25` will subtract 25 from the current pointer  
`move->545` will move to the 545 pointer  
`set->Amazing cool` will set the value for the pointer  

### Looping
`loop->4->log->I am being looped->when at pointer {loc}` will run `log->I am being looped->when at pointer {loc}` 4 times.