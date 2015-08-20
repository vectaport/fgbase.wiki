MapReduce is a particular kind of flowgraph that is usually implemented with pools of mapper and reducer processes arrayed across a cluster.  But what would MapReduce look like if implemented from scratch using the flowgraph package? And would there be a distribution and scalability payoff if running on only a multi-core machine with a single shared memory but independent caches for each core (the answer is yes but...)?

First off, Go offers the efficiency of a compiled language as well as the ease of use of a scripting language.  So it isn't necessary to write a MapReduce framework in one language and write mapper and reducer plugins in another language.  The plugins are simply Go function pointers.

### MapReduce Plugins

The mapper function signature used by [FuncMap](https://godoc.org/github.com/vectaport/flowgraph#FuncMap) maps a single [Datum](https://godoc.org/github.com/vectaport/flowgraph#Datum) (the empty interface) to one of n output [Edge](https://godoc.org/github.com/vectaport/flowgraph#Edge)s:

```                                                                                                                                                                                        
func(n *Node, datum Datum) int
```

For example, this function variable sends a string of capital letters to one of n reducers.

```
        var mapper = func(n *flowgraph.Node, datum flowgraph.Datum) int {
                nreduce := len(n.Dsts)
                s,ok := datum.(string)
                if ok {
                        return int(s[0]-'A')*nreduce/26
                }
                return -1
        }
```

Strings that don't start with a capital letter are sunk.

The reducer function signature used by [FuncReduce](https://godoc.org/github.com/vectaport/flowgraph#FuncReduce) reduces a stream of [Datum](https://godoc.org/github.com/vectaport/flowgraph#Datum) (the empty interface) to a single aggregate or summary Datum:

```                                                                                                                                                                                        
func(n *Node, datum,collection Datum) Datum
```

For example, this function variable inserts each new string into a sorted slice of strings, using a binary search:

```
func reducer(n *flowgraph.Node, datum,collection flowgraph.Datum) flowgraph.Datum {
        s := datum.(string)
        c := collection.([]string)
        lo := 0
        hi := len(c)-1
        for lo<=hi {
                mid := (lo+hi)/2
                if s < c[mid] {
                        hi = mid-1
                } else if s > c[mid] {
                        lo = mid+1
                } else {
                        lo = mid
                        break
                }
        }
        i := lo

        c = append(c, s)
        if i<len(c)-1 {
                copy(c[i+1:], c[i:])
                c[i] = s
        }

        return c

}
```



The Node pointer is provided to both the mapper and the reducer function so the [tracing mechanism](https://github.com/vectaport/flowgraph/wiki/Flowgraph-Trace-Levels) can be used to debug them.

### MapReduce Flowgraph

The flowgraph for this example of map-reduce looks like this:

![](https://raw.githubusercontent.com/vectaport/flowgraph_test/master/tbmapreduce.png)

The Edge's between the mappers and the reducers are grey to show they are shared between all the mappers.  The sharing automatically increments the channel size to the maximum number of sharers, so as to have adequate storage for the arrival of at least one value from all the upstream mappers at once.  The package automatically reserves room for each upstream neighbor when dynamically buffering.

The output test benches (tbo) can be made to only ping the reducers intermittently, but for this example the sorted slice is passed on each time is it updated.  This is only the slice that points the sorted strings in memory, not the entire set of sorted strings.

To compose this flowgraph, the main package first parses command-line flags using [ConfigByFlag](https://godoc.org/github.com/vectaport/flowgraph#ConfigByFlag), adding -nreduce and -nmap to the standard set, and overriding defaults for -ncore, -trace, and -sec:

```
func main() {

        nreducep := flag.Int("nreduce", 26, "number of reducers")
        nmapp := flag.Int("nmap", 4, "number of mappers")
        flowgraph.ConfigByFlag(map[string]interface{}{ "ncore":4, "trace": "Q", "sec":4})
        nreduce := *nreducep
        nmap := *nmapp
```

Memory for a flowgraph of necessary size is allocated:

```
        e,n := flowgraph.MakeGraph(nmap+nreduce*2,nmap*2+nreduce*2)
```

and then the first rank is filled in with input test benches:

```
        for i:= 0; i<nmap; i++ {
                n[i] = tbi(e[i])
        }
```


The mapper is a Pool of FuncMap that all share the same 26 output Edges:

```
        p := flowgraph.FuncMap(e[0:nmap], e[nmap:nmap+nreduce], mapper)
        copy(n[nmap:2*nmap], p.Nodes())
```

and the reducers each have their own input and output Edges, but the input Edge is shared by all the upstream mappers:

```
        for i:= 0; i<nreduce; i++ {
                n[2*nmap+i] = flowgraph.FuncReduce(e[nmap+i], e[nmap+nreduce+i], reducer)
        }
```

Finally the output test benches hook up downstream of the reducers:

```
        for i:= 0; i<nreduce; i++ {
                n[2*nmap+nreduce+i] = tbo(e[nmap+nreduce+i])
        }
```

The rest of main sets up and runs all the Nodes as goroutines, then reporting stats after time over:

```
        tboBase = int64(2*nmap+nreduce)
        tboHz = make([]float64, nreduce)

        flowgraph.RunAll(n)

        sum := 0.0
        for i:=0; i<len(tboHz); i++ {
                sum += tboHz[i]
        }

        speed := sum/1000
        hzstr := "Khz\n"
        if sum>1000*1000 {
                speed = speed/1000
                hzstr = "Mhz\n"
        }
        if flowgraph.TraceLevel==flowgraph.QQ {
                hzstr = ""
        }
        flowgraph.StdoutLog.Printf("%.2f%s", speed, hzstr)
}
```
### MapReduce Results

Using 4 mappers and 26 reducers with a channel buffer size of 512 the following chart across number of cores was generated using the above example plugins:

![ncore chart](https://raw.githubusercontent.com/vectaport/flowgraph_test/master/ncoreB.png)

Four mappers was determined to be enough to keep the 26 reducers busy in practice, and also makes sense given the O(1) work of the mappers and the O(logn) work of the reducers.  

The curve is almost linear at .5X from cores 1 through 4, but certainly logarithmic from 1 to 8.  In either case, there is value in  being able to expend more to achieve greater performance (with either linear or logarithmic decreases in efficiency), if you can also save money when demand slackens (with either linear or exponential increase in efficiency).  

Improvements to Go or this package or this example could bias this curve toward more efficient scaling.  But the logarithmic result isn't surprising in any distributed system with a global bottleneck, like shared memory on a multi-core machine.  When the cost of any centralized mechanism increases at a faster rate than the aggregate capability, scaling is curtailed.  

Soon enough operating systems and hardware will evolve to avoid the use of global bottlenecks as much as possible (cloud on a chip), and Go seems ready for that evolution with its default support for copy-by-value that makes you think twice before relying on a global pointer.