This is a conditional iterator that counts down to zero before starting over:

![](https://raw.githubusercontent.com/vectaport/flowgraph_test/master/iterator2_diag.png)

```
func main() {

        flowgraph.TraceLevel = flowgraph.V

        e0 := flowgraph.MakeEdge("e0",nil)
        e1 := flowgraph.MakeEdge("e1",nil)
        e2 := flowgraph.MakeEdge("e2",nil)
        e3 := flowgraph.MakeEdgeConst("e3",1)
        e4 := flowgraph.MakeEdge("e4",nil)
        e5 := flowgraph.MakeEdge("e5",int(0))
        e6 := flowgraph.MakeEdge("e6",nil)

        go tbi(e0)
        go flowgraph.FuncRdy(e0, e5, e1)
        go flowgraph.FuncEither(e1, e6, e2)
        go flowgraph.FuncSub(e2, e3, e4)
        go flowgraph.FuncSteerc(e4, e5, e6)

        time.Sleep(time.Second)
        flowgraph.StdoutLog.Printf("\n")

}
```

In this case there is only an input test bench (tbi).  It produces random numbers from 1 to 16.  It waits until an ack is received from downstream before generating the next random number:

```
func tbi(x flowgraph.Edge) {
        node := flowgraph.MakeNode(
                "tbi", 
                nil, []*flowgraph.Edge{&x}, // src and dst Edge's
                nil,                        // NodeRdy func
                func(n *flowgraph.Node) {   // NodeFire func
                        n.Dsts[0].Val = rand.Intn(15)+1 })
	node.Run()
}
```

[FuncRdy](https://godoc.org/github.com/vectaport/flowgraph#FuncRdy) waits for two values before passing on the first.  [FuncEither](https://godoc.org/github.com/vectaport/flowgraph#FuncEither) expects a single value at a time, and does nothing to preserve the second if it shows up at the same time as the first.  [FuncArbit](https://godoc.org/github.com/vectaport/flowgraph#FuncArbit) would be the choice if two values can arrive at the same time.

[FuncSteerc](https://godoc.org/github.com/vectaport/flowgraph#FuncSteerc) is a simpler version of [FuncSteerv](https://godoc.org/github.com/vectaport/flowgraph#FuncSteerv).  Instead of steering a second value to one of two destinations, it steers the condition itself.