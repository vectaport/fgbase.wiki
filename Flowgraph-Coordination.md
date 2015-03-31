The flowgraph package augments goroutines, channels, and the select mechanism to implement a general flowgraph mechanism that avoids deadlock and allows scalability. 

An Edge struct holds channels for communication between Node's, and at a run-time stores the data flowing on the graph and the readiness flag for that flow:

`// flowgraph Edge (augmented channel)                                                                                                      
type Edge struct {

	// values shared by upstream and downstream Node                                                                                   
        Name string
        Data chan Datum
	Ack chan bool

        // values unique to upstream and downstream Node                                                                                   
	Val Datum
        Rdy bool

}
`