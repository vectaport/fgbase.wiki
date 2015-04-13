The flowgraph model of computation is extendable over sockets with some sort of ready-send protocol.  A simple one is the reading (or writing) of a new-line terminated string from (or to) a two-way socket, followed by the writing (or reading) of a single new-line character ("\n").  [FuncSrc](https://godoc.org/github.com/vectaport/flowgraph#FuncSrc) is a flowgraph primitive for this:

```

```