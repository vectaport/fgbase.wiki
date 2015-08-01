MapReduce is a particular kind of flowgraph that is usually implemented with pools of mapper and reducer processes arrayed across a cluster.  But what would MapReduce look like if implemented from scratch using goroutines? And would there be a distribution and scalability payoff if running on only a multi-core machine with a single shared memory but independent caches for each core (the answer is yes)?

_to be continued_

