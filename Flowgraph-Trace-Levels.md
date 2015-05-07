A flowgraph oriented logger traces the execution of a flowgraph by rendering different levels of detail to stdout (errors are printed to a stderr logger and by convention nil is passed on).  The levels of detail are:

```
// Trace level constants.                                                                                                      
const (
        Q = iota  // quiet                                                                                                     
        V         // trace Node firing                                                                                         
        VV        // trace channel IO                                                                                          
        VVV       // trace state before select                                                                                 
        VVVV      // full-length array dumps                                                                                   
)
``` 

* `Q` suppresses all trace output (anything printed through [Tracef](https://godoc.org/github.com/vectaport/flowgraph#Tracef).  Errors are not suppressed.
* `V` traces each [Node](https://godoc.org/github.com/vectaport/flowgraph#Node) firing, showing inputs as they were before firing, outputs as they are after firing.
```
tbi(0:0) ;e0=7
rdy(1:0) e0=7,e5=0;e1=7
either(2:0) e1=7,e6={};e2=7
sub(3:0) e2=7,e3=1;e4=6
steerc(4:0) e4=6;e5={},e6=6
tbi(0:1) ;e0=3
either(2:1) e1={},e6=6;e2=6
sub(3:1) e2=6,e3=1;e4=5
steerc(4:1) e4=5;e5={},e6=5
either(2:2) e1={},e6=5;e2=5
```
* `VV` also traces channel IO, each channel read or write of data and acknowledge channels.  The acks only show the channel with an arrow to the left (write) or right (read). `*` indicates a Node hasn't fired yet.
```
tbi(0:0) e0.Data <- int(7)
rdy(1:*) int(7) <- e0.Data
rdy(1:0) e0.Ack <-
rdy(1:0) e5.Ack <-
rdy(1:0) e1.Data <- int(7)
either(2:*) int(7) <- e1.Data
either(2:0) e1.Ack <-
either(2:0) e2.Data <- int(7)
sub(3:*) int(7) <- e2.Data
sub(3:0) e2.Ack <-
```
* `VVV` traces the Node state before each input (data or ack) and before each firing.  Data coming from upstream sources are either empty `{}` or show the data that has arrived.  Acks coming from downstream destinations show the count remaining.  At `{0}` the ack is satisfied.
```
tbi(0:0) <<;e0={0}>>
rdy(1:*) <<e0={},e5=0;e1={0}>>
rdy(1:0) <<e0=7,e5=0;e1={0}>>
either(2:*) <<e1={},e6={};e2={0}>>
either(2:0) <<e1=7,e6={};e2={0}>>
sub(3:*) <<e2={},e3=1;e4={0}>>
sub(3:0) <<e2=7,e3=1;e4={0}>>
steerc(4:*) <<e4={};e5={1},e6={0}>>
steerc(4:*) <<e4={};e5={0},e6={0}>>
steerc(4:0) <<e4=6;e5={0},e6={0}>>
```
* `VVVV` traces everything that has proven at all useful in debugging the flowgraph package.  It also dumps the entirety of slice data, avoiding the ellipsis shortened slices of the lower trace levels.  Here is an example of slices being shortened:
```
tbi(0:0) ;e0=[:1024]complex128([(0.6047+0.9405i) (0.6646+0.4377i) (0.4246+0.6868i) (0.06564+0.1565i) (0.09697+0.3009i) (0.5152\
+0.8136i) (0.2143+0.3807i) (0.3181+0.4689i) ...])
fft(1:0) e0=[:1024]complex128([(0.6047+0.9405i) (0.6646+0.4377i) (0.4246+0.6868i) (0.06564+0.1565i) (0.09697+0.3009i) (0.5152+\
0.8136i) (0.2143+0.3807i) (0.3181+0.4689i) ...]),e1=false;e2=[:1024]complex128([(510.7+501.2i) (-10.26-5.346i) (-2.733+2.099i)\
 (3.037-2.669i) (-7.029-24.52i) (-6.536-17.22i) (5.4+11.4i) (15.98+11.92i) ...])
tbo(2:0) e2=[:1024]complex128([(510.7+501.2i) (-10.26-5.346i) (-2.733+2.099i) (3.037-2.669i) (-7.029-24.52i) (-6.536-17.22i) (\
5.4+11.4i) (15.98+11.92i) ...]);
tbi(0:1) ;e0=[:1024]complex128([(0.2081+0.4807i) (0.5586+0.851i) (0.7731+0.75i) (0.2642+0.302i) (0.3193+0.499i) (0.2839+0.0056\
21i) (0.9806+0.5534i) (0.5151+0.1298i) ...])
fft(1:1) e0=[:1024]complex128([(0.2081+0.4807i) (0.5586+0.851i) (0.7731+0.75i) (0.2642+0.302i) (0.3193+0.499i) (0.2839+0.00562\
1i) (0.9806+0.5534i) (0.5151+0.1298i) ...]),e1=false;e2=[:1024]complex128([(516+512.4i) (9.343+0.07788i) (7.772-8.547i) (6.647\
-7.234i) (-8.901+1.407i) (2.824-0.4582i) (11.37+6.959i) (8.063-7.769i) ...])
tbi(0:2) ;e0=[:1024]complex128([(0.2893+0.8985i) (0.9363+0.8803i) (0.9113+0.6799i) (0.07947+0.06756i) (0.9525+0.2555i) (0.5622\
+0.7522i) (0.7762+0.01358i) (0.9967+0.3788i) ...])
tbo(2:1) e2=[:1024]complex128([(516+512.4i) (9.343+0.07788i) (7.772-8.547i) (6.647-7.234i) (-8.901+1.407i) (2.824-0.4582i) (11\
.37+6.959i) (8.063-7.769i) ...]);
fft(1:2) e0=[:1024]complex128([(0.2893+0.8985i) (0.9363+0.8803i) (0.9113+0.6799i) (0.07947+0.06756i) (0.9525+0.2555i) (0.5622+\
0.7522i) (0.7762+0.01358i) (0.9967+0.3788i) ...]),e1=false;e2=[:1024]complex128([(510.5+504i) (-16.69-10.98i) (2.931+7.936i) (\
0.3499-9.357i) (-7.43+3.905i) (-0.5508+1.789i) (13.05-1.533i) (2.827-4.911i) ...])
tbi(0:3) ;e0=[:1024]complex128([(0.6061+0.07076i) (0.9396+0.6543i) (0.1403+0.8041i) (0.06647+0.0001203i) (0.9775+0.3246i) (0.0\
2871+0.3935i) (0.1296+0.543i) (0.9133+0.7785i) ...])
tbo(2:2) e2=[:1024]complex128([(510.5+504i) (-16.69-10.98i) (2.931+7.936i) (0.3499-9.357i) (-7.43+3.905i) (-0.5508+1.789i) (13\
.05-1.533i) (2.827-4.911i) ...]);
```