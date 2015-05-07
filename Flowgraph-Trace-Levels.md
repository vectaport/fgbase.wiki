A flowgraph oriented logger traces the execution of a flowgraph by rendering different levels of detail to stdout (errors are printed to a stderr logger and by convention nil is passed on).  The levels of detail are:

```
// Trace level constants.                                                                                                      
const (
        Q = iota  // quiet                                                                                                     
        V         // trace Node firing                                                                                         
        VV        // trace channel IO                                                                                          
        VVV       // trace state before select                                                                                 
        VVVV      // full-length array dumps                                                                                   
)
``` 

* _Q_ suppresses all trace output (anything printed through [Tracef](https://godoc.org/github.com/vectaport/flowgraph#Tracef).  Errors are not suppressed.
* _V_ traces each [Node](https://godoc.org/github.com/vectaport/flowgraph#Node) firing, showing inputs as they were before firing, outputs after firing:  `mul(1:7) e0=7,e1=7;e2=49`