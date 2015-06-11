The flowgraph package adds a layer of ready-send coordination on top of the existing support for concurrency in Golang.  The benefits are scaleable distributed systems where deadlock and unintentional race conditions can be avoided by construction. 

A flowgraph is made up of [Node](https://godoc.org/github.com/vectaport/flowgraph#Node)'s linked by [Edge](https://godoc.org/github.com/vectaport/flowgraph#Edge)'s. In a running flowgraph, every Node waits for a complete set of data from upstream and a complete set of acknowledges (requests) from downstream before executing a predefined function and sending the resultant data downstream and requests for the next data upstream.

## flowgraph.Edge

An [Edge](https://godoc.org/github.com/vectaport/flowgraph#Edge) struct holds channels for the two-way communication between Node's (downstream data flow, upstream request or acknowledge flow), and at run-time stores the data flowing on the graph and the readiness flag for that flow:


```
// Edge of a flowgraph.                                                                                                                                             
type Edge struct {

        // values shared by upstream and downstream Node                                                                                                            
        Name string        // for trace                                                                                                                             
        Data *[]chan Datum // slice of data channels                                                                                                                
        Ack chan Nada      // request (or acknowledge) channel                                                                                                      

        // values unique to upstream and downstream Node                                                                                                            
        Val Datum          // generic empty interface                                                                                                               
        RdyCnt int         // readiness of I/O                                                                                                                      
        NoOut bool         // set true to inhibit one output, data or ack                                                                                           
        Aux Datum          // auxiliary empty interface to hold state                                                                                               
}
```

[Datum](https://godoc.org/github.com/vectaport/flowgraph#Datum) is the general purpose empty interface that can take on any value:

`type Datum interface{}`

[Nada](https://godoc.org/github.com/vectaport/flowgraph#Nada) is the zero-size empty struct, adequate for conveying an acknowledge (request) upstream, used to avoid blocking writes:

`type Nada struct{}`

[MakeEdge](https://godoc.org/github.com/vectaport/flowgraph#MakeEdge) initializes the Edge structure with an optional value to initialize data flow:

`func MakeEdge(name string, initVal Datum) Edge`

There are also methods for Edge's that will only be connected on one end (a dangling edge).  If the upstream end is disconnected it repeatedly supplies a constant value as input to the Node.  If the downstream end is disconnected it continuously sinks any output value:

```
func (e *Edge) Const(d Datum)
func (e *Edge) Sink()
```

## flowgraph.Node

A [Node](https://godoc.org/github.com/vectaport/flowgraph#Node) is a struct that holds the list of upstream (or source) and downstream (or destination) [Edge](https://godoc.org/github.com/vectaport/flowgraph#Edge)'s:

```
// flowgraph Node                                                                                                                          
type Node struct {
        ID int64                   // unique id                                                                                            
        Name string                // for tracing                                                                                          
        Cnt int64                  // execution count                                                                                      
        Srcs []*Edge               // upstream links                                                                                       
        Dsts []*Edge               // downstream links                                                                                     
        RdyFunc NodeRdy            // func to test Edge readiness 
        FireFunc NodeFire          // func to fire Node execution 
        ...                                                                  
}
```

RdyFunc tests the readiness of all the incoming channels, whether data or acknowledge (request). FireFunc does one unit of work for the Node when ready.

```
type NodeRdy func(*Node) bool
type NodeFire func(*Node)
```

[MakeNode](https://godoc.org/github.com/vectaport/flowgraph#MakeNode) initializes the Node structure with a slice for source (or upstream) Edge's and another for destination (or downstream) Edge's, along with the ready and fire functions.

```
func MakeNode(
        name string, 
        srcs, dsts []*Edge, 
        ready NodeRdy, 
        fire NodeFire) Node
```


## Example

FuncSteerv makes a Node that uses a first input _a_ to steer a second input _b_ one of two ways.  If _a_ evaluates to a numeric zero value or false the output is sent to _x_, otherwise it is sent to _y_.  The functionality is documented with some Go-like pseudo-code:

```
// FuncSteerv steers the second value by the first
// (if a==0 { x = b } else { y = b }).                                                      
func FuncSteerv(a, b, x, y Edge) Node {

        node := MakeNode("steerv", []*Edge{&a, &b}, []*Edge{&x, &y}, 
                steervRdy, steervFire)
        return node

}
```


The data values to be read from `&a` and `&b` and written to either `&x` and `&y` are empty interfaces that can be any value.  

steervRdy tests for the readiness of the entire node:

```
func steervRdy (n *Node) bool {
        a := n.Srcs[0]
        b := n.Srcs[1]
        x := n.Dsts[0]
        y := n.Dsts[1]
        if a.Rdy()&&b.Rdy() {
                if ZeroTest(a.Val) {
                        return x.Rdy()
                }
                return y.Rdy()
        }
        return false
}
```

steervFire prepares to transmit data on the chosen output, and suppress it on the other:

```
func steervFire (n *Node) {
        a := n.Srcs[0]
        b := n.Srcs[1]
        x := n.Dsts[0]
        y := n.Dsts[1]
        if (ZeroTest(a.Val)) {
                x.Val = b.Val
                y.NoOut = true
        } else {
                y.Val = b.Val
                x.NoOut = true
        }
}
```

Run brings the Node to life with an infinite _for_ loop that checks whether to fire (writing output channels with data and acknowledges) and then reads responses (reading input channels for data and acknowledges) until ready again:

```
// Run is an event loop that runs forever.                                                                                                
func (n *Node) Run() {
        for {
                if(n.RdyAll()) {
                        n.Fire()
                        n.SendAll()
                }
                n.RecvOne()
        }
}
```

A flowgraph is constructed in the main function by using MakeGraph to return a slice of Edge and a slice of Node.  

```
// MakeGraph returns a slice of Edge and a slice of Node.                                                                                                           
func MakeGraph(sze, szn int) ([]Edge,[]Node) {
        return MakeEdges(sze),MakeNodes(szn)
}
```

The MakeEdges initializes the Edge's with a call to MakeEdge, MakeNodes only returns a slice of  zeroed structs ready to be initialized.

```
func main() {

        flowgraph.TraceLevel = flowgraph.V

        e,n := flowgraph.MakeGraph(4,5)

        // initialize different state in the two source testbenches (tbi)                                                                                           
        e[0].Aux = 0
        e[1].Aux = 1000

        n[0] = tbi(e[0])
        n[1] = tbi(e[1])
        n[2] = flowgraph.FuncSteerv(e[0], e[1], e[2], e[3])
        n[3] = tbo(e[2])
        n[4] = tbo(e[3])

        flowgraph.RunAll(n, time.Second)

}
```

![](https://raw.githubusercontent.com/vectaport/flowgraph_test/master/steerv_diag.png)


The source (or input) testbench has only outputs, has no ready function (the default requires all data and acknowledges ready), and a fire function that assigns x.Aux to the output x.Val, and toggles the Aux value on x if less than 1, otherwise increments it:

```
func tbiFire(n *flowgraph.Node) {
        x := n.Dsts[0]
        x.Val = x.Aux
        if (x.Aux.(int)<=1) {
                x.Aux = (x.Aux.(int) + 1)%2
        } else {
                x.Aux = x.Aux.(int) + 1
        }
}

func tbi(x flowgraph.Edge) {
        node:=flowgraph.MakeNode("tbi", 
                nil, []*flowgraph.Edge{&x},
                nil, tbiFire)
        node.Run()
}
```

The destination (or output) testbench has only inputs and no ready or fire func.  It effectively sinks the output:

```
func tbo(a flowgraph.Edge) {
        node:=flowgraph.MakeNode("tbo", 
                []*flowgraph.Edge{&a}, nil, 
                nil, nil)
        node.Run()
}
```
RunAll starts the Run method on each Node as a goroutine, then waits a duration before returning, giving the flowgraph time to run. 

```
// RunAll calls Run for each Node.                                                                                                                                  
func RunAll(n []Node, timeout time.Duration) {
        for i:=0; i<len(n); i++ {
                var node = n[i]
                go node.Run()
        }

        if timeout>0 { time.Sleep(timeout) }
}
```

The result when run is a log that traces the execution of each node:

```
tbi(0:0) ;e0=int(0)
tbi(1:0) ;e1=int(1000)
steerv(2:0) e0=int(0),e1=int(1000);e2=int(1000),e3={}
tbi(0:1) ;e0=int(1)
tbi(1:1) ;e1=int(1001)
tbo(3:0) e2=int(1000);
steerv(2:1) e0=int(1),e1=int(1001);e2={},e3=int(1001)
tbi(0:2) ;e0=int(0)
tbi(1:2) ;e1=int(1002)
tbo(4:0) e3=int(1001);
steerv(2:2) e0=int(0),e1=int(1002);e2=int(1002),e3={}
tbi(1:3) ;e1=int(1003)
tbi(0:3) ;e0=int(1)
steerv(2:3) e0=int(1),e1=int(1003);e2={},e3=int(1003)
tbo(3:1) e2=int(1002);
tbi(0:4) ;e0=int(0)
tbi(1:4) ;e1=int(1004)
tbo(4:1) e3=int(1003);
steerv(2:4) e0=int(0),e1=int(1004);e2=int(1004),e3={}
tbi(0:5) ;e0=int(1)
tbi(1:5) ;e1=int(1005)
tbo(3:2) e2=int(1004);
steerv(2:5) e0=int(1),e1=int(1005);e2={},e3=int(1005)
tbi(1:6) ;e1=int(1006)
tbi(0:6) ;e0=int(0)
steerv(2:6) e0=int(0),e1=int(1006);e2=int(1006),e3={}
tbo(4:2) e3=int(1005);
tbi(0:7) ;e0=int(1)
tbi(1:7) ;e1=int(1007)
tbo(3:3) e2=int(1006);
steerv(2:7) e0=int(1),e1=int(1007);e2={},e3=int(1007)
tbi(0:8) ;e0=int(0)
...
```

Each log entry has the form:  
_nodename(nodeid:firecnt) [srclist];[dstlist]_

A srclist or dstlist has this form:  
_edgename=type(val)[,edgename=type(val)[,...,edgename=type(val)]]_

So for this log entry:

`steerv(2:5) e0=int(1),e1=int(1005):e2={},e3=int(1005)`

steerv is the name of the Node, it's globally unique id is 2, it has fired six times (0 thru 5), and this time its e0 input steered the e1 input (1005) to the second output (e3).  "{}" indicates an empty input or output.

## More Info:

* More detail on [trace level](https://github.com/vectaport/flowgraph/wiki/Flowgraph-Trace-Levels) detail.

* This writeup on [flow-based programming](http://en.wikipedia.org/wiki/Flow-based_programming) gives a good overview of the flowgraph paradigm.  Unique to this implementation is the use of acknowledge channels to propagate back pressure, to avoid issues of blocking writes leading to congestion and deadlock. 
