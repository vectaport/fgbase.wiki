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


The input test bench (`tbi`) creates a struct that supports [sort.Interface](https://golang.org/pkg/sort/#Interface):

```
type bushel struct {
	Slice []int
        original []int
        depth int64
        bushelID int64
}

// borrowed from Golang 1.4.2 sort example, copyright notice in flowgraph/GO-LICENSE                                           
func (a bushel) Len() int           { return len(a.Slice) }
func (a bushel) Swap(i, j int)      { a.Slice[i], a.Slice[j] = a.Slice[j], a.Slice[i] }
func (a bushel) Less(i, j int) bool { return a.Slice[i] < a.Slice[j] }

```