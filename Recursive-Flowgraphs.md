Golang supports multiple readers and writers on a single channel. The run-time system takes care of pairing up two winners for each transmission, and alternating between all possible candidates in a random and fair manner.  The first step in demonstrating recursive flowgraphs is to leverage this capability to make a pool of [Node](https://godoc.org/github.com/vectaport/flowgraph#Node)'s all of which share a channel for input data and and a channel for output data.

```
// FuncQsort recursively implements a quicksort with goroutines                                                                
// (x=qsort(a)).                                                                                                               
func FuncQsort(a, x Edge, poolSz int) []Node {

        // Make a pool of qsort nodes that can be dynamically used,                                                            
        // and reserve one for the front end input into this dynamically                                                       
        // extruded flowgraph.                                                                                                 
        n := MakeNodes(poolSz)
        poolQsortSz = int64(poolSz)-1

        for i:=0; i<poolSz; i++ {
                aa, xx := a,x  // make a copy of the Edge's for each one                                                       
                n[i] = MakeNodePool(
                        "qsort", []*Edge{&aa}, []*Edge{&xx}, 
                        nil, qsortFire)
        }
        return n

}
```

Then this pool of quicksort Node's is embedded in a pipeline with a single Node upstream and a single Node downstream.  All the quicksort Node's share the same source and destination Edge's:

```
        e,n := flowgraph.MakeGraph(2, poolSz+2)

        n[0] = tbi(e[0])
        n[1] = tbo(e[1])

        p := n[2:poolSz+2]
        copy(p, flowgraph.FuncQsort(e[0], e[1], poolSz))

```

![](https://raw.githubusercontent.com/vectaport/flowgraph_test/master/qsort_diag.png)


The input test bench (`tbi`) uses an extension of [sort.Interface] (https://golang.org/pkg/sort/#Interface) called RecursiveSort to pack up test vectors and pass them to qsort. SubSlice is the only additional method required to do the sort, the other methods are for debugging, and could be removed later:

```
type RecursiveSort interface {
        sort.Interface

        // SubSlice returns a sub-slice.                                                                                       
        SubSlice(n, m int) Datum

         // Slice returns current slice.                                                                                        
        Slice() []int
        // SliceSorted tests if current slice is sorted.                                                                            
        SliceSorted() bool

        // Original returns original slice                                                                                     
        Original() []int
        // OriginalSorted tests if original array is sorted.                                                                  
        OriginalSorted() bool

        // Depth returns the depth of a recursive sort                                                                         
        Depth() int64
        // ID returns a unique ID for the object                                                                               
        ID() int64
}
```

An unpublished struct `bushel` is declared that meets the RecursiveSort API (see tbqsort.go example in flowgraph_test repository for method detail):

```
type bushel struct {
        Slic []int
        Orig []int
        depth int64
        bushelID int64
}
```

A `bushel` is initialized with a random length vector of random integers and sent downstream to the pool of sort Node's:

```
func tbiRand() RecursiveSort {
        var s bushel
        s.bushelID = atomic.AddInt64(&bushelCnt, 1)-1
        n := rand.Int(1<<20)
        l := rand.Intn(n)
        for i:=0; i<l; i++ {
                s.Orig = append(s.Orig, rand.Intn(l))
        }
        s.Slic = s.Orig
        return s
}

func tbi(x flowgraph.Edge) flowgraph.Node {

        node := flowgraph.MakeNode("tbi", nil, []*flowgraph.Edge{&x}, nil,
                func(n *flowgraph.Node) { x.Val = tbiRand() })
        return node
}
```

The input test bench causes the `bushel` value to be written to the data channel shared by all qsort Node's in the pool.  One of the Node's that is ready (waiting on select) will be chosen to read the data channel.  That Node acks back right away on the single acknowledge channel, so that the next `bushel` flowing into the qsort can proceed.  But before doing that fire function tests if an alternate ack channel was bundled with the `bushel` and stored in the Edge's auxiliary Ack channel, Ack2:

```
func qsortFire (n *Node) {

        a := n.Srcs[0]
        steerAck := a.Ack2 != nil
        a.SendAck(n) // write early to let flow go on                                                                          

```