The flowgraph package adds a layer of ready-send coordination on top of the existing support for concurrency in Golang.  The benefits of flowgraph ready-send coordination are scaleable distributed system construction where race conditions can be avoided (or accepted via arbitration). 

A flowgraph is made up of [Node](https://godoc.org/github.com/vectaport/flowgraph#Node)'s linked by [Edge](https://godoc.org/github.com/vectaport/flowgraph#Edge)'s. In a running flowgraph, every Node waits for a complete set of data from upstream and a complete set of acknowledges or requests from downstream before executing a predefined function and sending the resultant data downstream and requests for the next data upstream.

## flowgraph.Edge

An [Edge](https://godoc.org/github.com/vectaport/flowgraph#Edge) struct holds channels for the two-way communication between Node's (downstream data flow, upstream request or acknowledge flow), and at run-time stores the data flowing on the graph and the readiness flag for that flow:


```
// flowgraph Edge                                                                                                                          
type Edge struct {

        // values shared by upstream and downstream Node                                                                                   
        Name string   	  // for trace                                                                                                     
        Data chan Datum	  // downstream data channel                                                                                       
        Ack chan bool 	  // upstream request channel                                                                                      

        // values unique to upstream and downstream Node                                                                                   
        Val Datum     	  // generic data                                                                                                  
        Rdy bool      	  // readiness of I/O                                                                                              

}
```

[Datum](https://godoc.org/github.com/vectaport/flowgraph#Datum) is the general purpose empty interface that can take on any value:

`type Datum interface()`

[MakeEdge](https://godoc.org/github.com/vectaport/flowgraph#MakeEdge) initializes the Edge structure with an optional value to initialize data flow:

`func MakeEdge(name string, init_val Datum) Edge`

There are also make routines for Edge's that will only be connected on one end (a dangling edge).  If the upstream end is disconnected it repeatedly supplies a constant value as input to the Node.  If the downstream end is disconnected it continuously sinks any output value:

```
func MakeConstEdge(name string, init_val Datum) Edge
func MakeSinkEdge(name string) Edge
```

## flowgraph.Node

A [Node](https://godoc.org/github.com/vectaport/flowgraph#Node) is a struct that holds the list of upstream (or source) and downstream (or destination) [Edge](https://godoc.org/github.com/vectaport/flowgraph#Edge)'s:

```
// flowgraph Node                                                                                                                          
type Node struct {
        Id int64                   // unique id                                                                                            
        Name string                // for tracing                                                                                          
        Cnt int64                  // execution count                                                                                      
        Srcs []*Edge               // upstream links                                                                                       
        Dsts []*Edge               // downstream links                                                                                     
        RdyFunc RdyTest            // func to test Edge readiness                                                                          
        Cases []reflect.SelectCase // select cases to read from Edge's                                                                     
}
```

It also has a function of type RdyTest for evaluating if a Node is ready to fire: 
```
type RdyTest func(*Node) bool
```
If RdyFunc is nil the default is to check that all upstream input and downstream requests have happened before firing.

Finally it has a slice of [reflect.SelectCase](https://godoc.org/reflect#SelectCase) that is used by [Select](https://godoc.org/github.com/vectaport/flowgraph#Select) to read data and requests without blocking or polling.

[MakeNode](https://godoc.org/github.com/vectaport/flowgraph#MakeNode) initializes the Node structure with a slice for source (or upstream) Edge's and another for destination (or downstream) Edge's.

`func MakeNode(name string, srcs, dsts []*Edge, ready RdyTest) Node `

## Example

```
// Addition goroutine                                                                                                                      
func FuncAdd(a, b, x Edge) {

        node := MakeNode("add", []*Edge{&a, &b}, []*Edge{&x}, nil)

        for {
                if node.Rdy() {

                        atmp,btmp,same := Promote(a.Val, b.Val)

                        if(!same) {
                                _,nm,ln,_ := runtime.Caller(0)
	                        x.Val = errors.New(fmt.Sprintf("%s:%d (node.Id %d)  incompatible type for add operation (%v,%v)", nm, ln, \
node.Id, reflect.TypeOf(a), reflect.TypeOf(b)))
                        } else {
                                x.Val = func_add(atmp, btmp)
                        }

                        node.TraceVals()

                        x.SendData()
			a.SendAck()
                        b.SendAck()
                }

		node.Select()
	}
}
```

