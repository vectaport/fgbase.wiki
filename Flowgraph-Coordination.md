The flowgraph package augments goroutines, channels, and the select mechanism to implement a general ready-send coordination mechanism that can avoid deadlock and facilitate scalability. 

An Edge struct holds channels for the two-way communication between Node's (downstream data flow, upstream request or acknowledge flow), and at run-time stores the data flowing on the graph and the readiness flag for that flow:


```
// flowgraph Edge (augmented channel)                                                                                                      
type Edge struct {

        // values shared by upstream and downstream Node                                                                                   
        Name string
        Data chan Datum
        Ack chan bool

        // values unique to upstream and downstream Node                                                                                   
        Val Datum
        Rdy bool

}
```

Datum is the general purpose empty interface that can take on any value:

`type Datum interface()`

MakeEdge initializes the Edge structure with an optional value to initialize data flow:

`func MakeEdge(name string, init_val Datum) Edge`

There are also make routines for Edge's that will only be connected on one end (a dangling edge).  If the upstream end is disconnected it repeatedly supplies a constant value as input to the Node.  If the downstream end is disconnected it continuously sinks any output value:

```
func MakeConstEdge(name string, init_val Datum) Edge
func MakeSinkEdge(name string) Edge
```