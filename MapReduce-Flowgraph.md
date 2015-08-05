MapReduce is a particular kind of flowgraph that is usually implemented with pools of mapper and reducer processes arrayed across a cluster.  But what would MapReduce look like if implemented from scratch using goroutines? And would there be a distribution and scalability payoff if running on only a multi-core machine with a single shared memory but independent caches for each core (the answer is yes)?

First off, Go offers the efficiency of a compiled language as well as the ease of use of a scripting language.  So it isn't necessary to write a MapReduce framework in one language and write mapper and reducer plugins in another language.  The plugins are simply Go function pointers.

The mapper function signature used by [FuncMap](https://godoc.org/github.com/vectaport/flowgraph#FuncMap) maps [Node](https://godoc.org/github.com/vectaport/flowgraph#Node) input to one of n output [Edge](https://godoc.org/github.com/vectaport/flowgraph#Edge)s:

```                                                                                                                                                                                        
type MapSel func(*Node) int
```

For example, this function variable sends a string of capital letters to one of 26 reducers:

```
	var mapSel = func(n *flowgraph.Node) int {
                i,ok := n.Srcs[0].Val.(int)
	        if ok {return i%nreduce}
                s,ok := n.Srcs[0].Val.(string)
		if ok {
                        return int(s[0]-'A')*nreduce/26
		}
                return -1
        }
```

_to be continued_