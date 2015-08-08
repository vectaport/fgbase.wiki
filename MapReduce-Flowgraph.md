MapReduce is a particular kind of flowgraph that is usually implemented with pools of mapper and reducer processes arrayed across a cluster.  But what would MapReduce look like if implemented from scratch using goroutines? And would there be a distribution and scalability payoff if running on only a multi-core machine with a single shared memory but independent caches for each core (the answer is yes)?

First off, Go offers the efficiency of a compiled language as well as the ease of use of a scripting language.  So it isn't necessary to write a MapReduce framework in one language and write mapper and reducer plugins in another language.  The plugins are simply Go function pointers.

The mapper function signature used by [FuncMap](https://godoc.org/github.com/vectaport/flowgraph#FuncMap) maps [Node](https://godoc.org/github.com/vectaport/flowgraph#Node) input to one of n output [Edge](https://godoc.org/github.com/vectaport/flowgraph#Edge)s:

```                                                                                                                                                                                        
func(*Node) int
```

For example, this function variable sends a string of capital letters to one of n reducers:

```
var mapper = func(n *flowgraph.Node) int {
        s,ok := n.Srcs[0].Val.(string)
        if ok {
                return int(s[0]-'A')*nreduce/26
        }
        return -1
}
```

The reducer function signature used by [FuncReduce](https://godoc.org/github.com/vectaport/flowgraph#FuncReduce) reduces a stream of [Datum](https://godoc.org/github.com/vectaport/flowgraph#Datum) (the empty interface) to a single Datum:

```                                                                                                                                                                                        
func(n *Node, s,d Datum) Datum
```

For example, this function variable inserts each new string into a sorted slice of strings, using a binary search:

```
func reducer(n *flowgraph.Node, s, d flowgraph.Datum) flowgraph.Datum {
        dict := d.([]string)
        ss := s.(string)
        lo := 0
        hi := len(dict)-1
        for lo<=hi {
                mid := (lo+hi)/2
                if ss < dict[mid] {
                        hi = mid-1
                } else if ss > dict[mid] {
                        lo = mid+1
                } else {
                        lo = mid
                        break
                }
        }
        i := lo


        dict = append(dict, ss)
        if i<len(dict)-1 {
                copy(dict[i+1:], dict[i:])
                dict[i] = ss
        }

        return dict

}
```


_to be continued_