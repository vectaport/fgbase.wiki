MapReduce is a particular kind of flowgraph that is usually implemented with pools of mapper and reducer processes arrayed across a cluster.  But what would MapReduce look like if implemented from scratch using goroutines? And would there be a distribution and scalability payoff if running on only a multi-core machine with a single shared memory but independent caches for each core (the answer is yes)?

First off, Go offers the efficiency of a compiled language as well as the ease of use of a scripting language.  So it isn't necessary to write a MapReduce framework in one language and write mapper and reducer plugins in another language.  The plugins are simply Go function pointers.

The mapper function signature used by [FuncMap](https://godoc.org/github.com/vectaport/flowgraph#FuncMap) to select an output [Edge](https://godoc.org/github.com/vectaport/flowgraph#Edge) to use given the current input and the internal state of mapper [Node](https://godoc.org/github.com/vectaport/flowgraph#Node):

```                                                                                                                                                                                        
type MapSel func(*Node) int
```



_to be continued_