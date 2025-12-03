Majlesi Journal of Electrical Engineering                                                                             Vol. 11, No. 2, June 2017

A Review on QCA Multiplexer Designs

Mohsen Yoosefi Nejad1*, Mohammad Mosleh2
1- Department of Computer Engineering, and Information Technology, Payame Noor University, Iran
Email: m_yoosefi@pnu.ac.ir (Corresponding author)
2- Department of Computer Engineering, Dezful Branch, Islamic Azad University, Dezful, Iran
Email: mosleh@iaud.ac.ir

Received: August 2017

Revised: March 2017

Accepted: April 2017

ABSTRACT
Quantum-dot Cellular Automata (QCA), is a contemporary nanotechnology for manufacturing logical circuits which
brings  less  power  consumption,  smaller  circuit  size,  and  faster  operation.  In  this  technology,  logical  gates  are
composed of  nano-scale basic components called cells. Each cell consists of  four quantum-dot arranged in a  square
pattern. Diagonal arrangement of two extra electrons resembles two logical states 0 and 1. Majority gate and inverter
gate are considered as the two most fundamental building blocks of QCA. The effect of cells on their neighbor cells
enables designing more diverse circuits. Multiplexer is a key component in most computer circuits.  Researchers have
presented various QCA designs for multiplexers since the introduction of QCA. In this research all presented designs
are  simulated  in  QCA  Designer  tool  version  2.0.3  and  investigated  from  different  aspects  such  as  complexity,
occupied area, types of components used in circuit, number of layers, and delay.

KEYWORDS: Multiplexer, Quantum-dot Cellular Automata (QCA), Majority Gate, Digital Circuit.

1. INTRODUCTION

Quantum-dot Cellular Automata (QCA)[1], [2] as a
known  technology  is  an  appropriate  replacement  for
CMOS.  Conventional  CMOS  technology  has  a  lot  of
limitation while scaling into Nano-level [3]. This leads
to  fast  development  of  molecular  devices  in  Nano-
scale.  Several  studies  reported  that  QCA  is  able  to
develop  systems  with  less  power  consumption  and
higher  switching  speed  [4].  QCA  logical  circuits  are
built  using  a  basic  component  called  cell.  Cells  are
nanometers  in  size.  Since  majority  gates  and  inverters
are  the  fundamental  building  blocks  in  QCA,  various
schemes  and  methods  are  proposed  by  researchers  for
other  gates  and  circuits.  Each  one  has  its  own
characteristics, advantages and disadvantages.

Multiplexer  is  one  of  useful  components  in  digital
circuits. An electronic multiplexer makes it possible for
several  signals  to  share  one  device  or  resource,  for
example one A/D converter or one communication line,
instead  of  having  one  device  per  input  signal.  In
addition  to  classical  use  of  multiplexers  such  as  bus
controllers
(ALU),
in  multistage
  has  been  utilized
multiplexing
interconnection  networks  [5],  cellular  networks  [6],
information
digital
communication  [8],  and  on-chip  networks  [9].  The
simplest  form  of  a  multiplexer  is  2:1  multiplexer,
which  can  transfer  one  of  its  two  inputs  to  the  output
using the select line. Fig. 1 illustrates a 2:1 multiplexer

[7],  wideband

logic  unit

arithmetic

security

and

using  multiplexers

and its logical circuit. When select line is zero (Sel=0)
the input line  In0 is  forwarded to the output and  when
select  line  is  one  (Sel=1)  the  input  line  In1  is  selected
and  forwarded  to  the  output.  This  behavior  can  be
formulated as Eq.1. Small multiplexer can be cascaded
to  develop  a  larger  multiplexer.  For  example,  one  can
make  a  4:1  multiplexer  using  three  2:1  multiplexers
[10]. Fig. 2 shows how to implement a 4:1 multiplexer
using  three  2:1  ones  including  select  lines  orders  and
corresponding  output.  Implementation  of  any  logical
function
important
characteristic. Fig. 3 illustrates the implementation of a
function  with  three  inputs  using  an  8:1  multiplexer.
Generally a 2N:1 multiplexer is needed to implement a
logical  function  with  N  inputs.  To  date,  various  QCA
designs  have  been  proposed  for  multiplexers.  In  this
research, in addition to simulating the proposed designs
using  QCADesigner,  different  aspects  of  the  circuits
such  as  number  of  cells,  occupied  area,  types  of
components  used  in  circuit,  number  of  layers,  and
number  of  cycles  for  producing  output  have  been
investigated.  QCADesigner  is  a  rapid  design  and
simulation  tool  for  Quantum-dot  Cellular  Automata
developed in University of Calgary[11].

an

is

              ̅̅̅̅

(1)

The remainder of this paper is organized as follows:
In  section  2,  Quantum-dot  Cellular  Automata  and  its

69

Majlesi Journal of Electrical Engineering                                                                             Vol. 11, No. 2, June 2017

introduced.  Proposed  multiplexer
components  are
designs  by  different  researchers  and  simulation  results
for  each  design  are  presented  separately  in  section  3.
Section  4  discusses  about  each  design  and  compares
them against each other. Conclusion comes at the end.

(a)

(b)

Fig. 1. 2:1 multiplexer. (a) Block Diagram. (b) Logical
Circuit.

Fig. 2. Implementation of a 4:1 multiplexer using three
2:1 multiplexers.

(a)                                           (b)
Fig. 3. Implementation of logic function
f(a,b,c) = a'b'c+ab using an 8:1 multiplexer.
(a) The truth table of function. (b) Implementation

2. QCA OVERVIEW

In  this  section,  different  aspects  of  Quantum-dot
Cellular Automat will be presented. This includes basic
components  of  QCA,  wire  crossing,  and  clocking  in
QCA.

2.1. Basic Components of QCA

The building blocks in QCA circuits are cells. Each
cell  consists  of  four  quantum  dots.  As  can  be  seen  in

70

Fig.  4,  four  quantum  dots  are  located  in  corners  of  a
square.  These  quantum  dots  are  sites  electrons  can
occupy  by  tunneling  to  them.  Totally  six  different
states are possible for positioning these two electrons in
four  quantum  dots,  but  due  to  coulomb  repulsion
between  electrons,  they  tend  to  stay  in  a  position
having longest distance from each other, so all of these
states  are  not  stable,  and  just  two  states  are  stable  in
which  electrons  occupy  quantum  dots  diagonally.
is
Numbering
computed using Eq. 2. In this equation, if hole number i
is  occupied  by  an  electron,  Pi=1,  otherwise  Pi=0.  The
possible values for P are  -1 and +1 which corresponds
to logical 0 and 1 respectively[12].

the  holes  clockwise,

the  polarity

(       )   (       )

(2)

(a)                (b)
Fig. 4. (a) +1 Polarity (Logical 1) (b) -1 Polarity
(Logical 0)

Electrons  tunnels  through  holes  in  a  nonlinear
motion,  when  they  move  in  a  cell.  The  distances
between  holes  are  usually  20nm.  In  addition  to  the
coulomb  repulsion  in  a  cell,  each  cell  affects  its
neighbors.  Two  adjacent  cells  pose  a  state,  which
minimizes  the  coulomb  repulsion.  Grid  arrangements
of  quantum-dot  cells  behave  in  ways  that  allow  for
computation. The simplest practical cell arrangement is
given by placing quantum-dot cells in series, to the side
of each other making a QCA wire. There are two types
of  wires  possible  in  QCA:  A  simple  binary  wire  as
shown  in  Fig.  5a  and  an  inverter  chain,  which  is
constituted  by  placing  45-degree  inverted  QCA  cells
side by side as shown in Fig. 5b [13].

(a) Binary Wire

(b) Inverter Chain
Fig. 5. (a) Binary Wire (b) Inverter Chain

The basic QCA  gates are inverter gate  (NOT), and
majority  gate[14].  Fig.  6  illustrates  inverter  gate  and
majority  gate.  The  logical  function  of  majority  gate  is
as Eq. 3.

Majlesi Journal of Electrical Engineering                                                                             Vol. 11, No. 2, June 2017

F (A, B, C) = AB + AC + BC

(3)

In which, A, B, and C are inputs and F is the output.
If one of majority gate inputs  is fixed to logical 1, the
gate performs as an OR gate. Also in case of fixing one
input  to  logical  0,  the  majority  gate  performs  as  an
AND gate. The proof is shown in table 1 which is the
truth table of majority gate[15].

(a)

(a)

 (b)
Fig. 6. (a) Majority Gate, (b) Inverter Gate

A
0
0
0
0
1
1
1
1

Table 1. Truth table of majority gate
B
0
0
1
1
0
0
1
1

C
0
1
0
1
0
1
0
1

F
0
0
0
1
0
1
1
1

Proof
A=0
F=BC

A=1
F=B+C

2.2. Wire Crossing

There  are  two  approaches  for  crossing  two  wires.
The in-plane approach, achieved by crossing a wire and
an  inverter  chain.  Although  this  crossing  is  in  one
plane,  the  passing  signals  do  not  affect  each  other.
Another  approach  is  to  place  each  wire  in  a  separate
plane.  In  order  to  move  a  wire  to  another  plane,
intermediate  cells  are  required.  Fig.  7  shows  two  wire
crossing  approaches.  Fig.  8  illustrates  schematics  for
crossing two  wires; via cells  displayed as large circles
in a square and crossover cells displayed as X signs.

(b)
Fig. 7. Crossing Wires. (a) In-plane Crossing. (b)
Multilayer Crossing.

Fig. 8. Schematics for multilayer crossing

2.3. QCA Clocking

to

lost

The  clocks  of  a  QCA  system  not  only  serve  as
controlling  data  flow  direction,  it  also  supplies  the
power  of  automaton.  Signal  energy
the
environment  is  restored  by  the  clock.  This  clock
scheme,  as  shown  in  Fig.  9.a,  consists  of  four  phases:
Switch, Hold, Release, and Relax.  In the switch phase,
the inter-dot barrier is slowly raised and the cell attains
its
a  definitive  polarity  under
neighbors.  In  the  hold  phase,  barriers  are  high  and  a
cell keeps its polarity and acts as input to the adjacent
cells. During the release phase, barriers are lowered and
the cell loses its polarity. In the relax phase, the cell has
no  polarity  and  electrons  move  freely  in  the  cell.  As
can be observed in Fig. 9.b, the QCA circuit is divided
into  so-called  clocking  zones.  All  cells  in  a  specific

influence  of

the

71

Majlesi Journal of Electrical Engineering                                                                             Vol. 11, No. 2, June 2017

zone  are  controlled  by  the  same  clock  signal  and
perform a specific calculation. A subset of cells in same
clock zone forms a sub array. When the sub array is in
switch  state,  it  is  affected  by  the  adjacent  stable  cells,
which  are  in  hold  state.  Fig.  10  displays  QCA  wire
operation  in  different  clock  zones.  As  can  be  seen  in
Fig.  11,  clock  zones  make  QCA  perform  as  a
pipeline[16].

(a)

Fig. 11. Clock zones make QCA perform as a pipeline.

3. PREVIOUS WORKS

A  variety  of  QCA  multiplexer  circuit  designs  has
been  proposed  up  to  now.  In  this  section,  various
proposed  multiplexer  designs  will  be  presented  and
discussed.

3.1. Mardiris et al. Multiplexer

One of the earliest QCA  multiplexer designs  was a
2:1  multiplexer  proposed  by  V.A.  Mardiris  et  al.  in
2008 [17]. A high-level block diagram of the design is
illustrated in Fig. 12 where i0 and i1 are input lines; s is
the  selector  line  and  out  corresponds  to  the  output  of
multiplexer.

shows

and  OR  blocks.  Fig.  13

In  this  design,  Eq.  1  has  been  employed  as  the
function  of  multiplexer.  The  design  includes  an  AND
block,  an  (    ̅)  AND  block  and  an  OR  block.  It  also
includes  a  signal  delay  block  at  the  i1  input  of  the
multiplexer.  All  blocks  are  colored  according  to  the
clock zone they use. Using the pipelining structure the
proper signals arrive simultaneously at the inputs of the
AND
the
implementation  of  these  blocks.  The  AND  blocks  are
implemented using a majority gate  with an input fixed
to  logic  '0'  which  is  equivalent  to  an  AND  gate  with
two  inputs.  The  second  input  of  majority  gate  is
supplied from the left side of block, and the third input
comes  from  top.  The  top  input  of  block  is  an  inverter
chain walks vertically the block, crosses the horizontal
line  comes  from  the  left  input  and  fans  out  to  the
bottom  output  of  the  block  and  to  the  third  input  of
majority gate. The output of majority gate arrives at the
right  side  of  the  block.  The  OR  gate  is  implemented
using a majority gate with a fixed input to logic '1'. The
block  gate  is  also  implemented  using  cells  with
different  clock  zones  making  a  delay  of  one-quarter
clock  period.  Fig.  14  illustrates  the  complete  design.
The simulation results are shown in Fig. 15.

(b)
Fig. 9. (a) Four clock phases in QCA (b) Signal clock
zones.

Fig. 10. QCA wire operation in different clock zones.

72

Majlesi Journal of Electrical Engineering                                                                             Vol. 11, No. 2, June 2017

at

and

gate

clock0

supplied

top  and  bottom  of  layout  perform  as  two  AND  gates.
The left input of top majority gate is In0. Selector line,
Sel, is negated using an inverter gate bringing    ̅̅̅̅ as the
other  input  of  top  majority  gate.  The  inputs  of  top
majority
the
output,         ̅̅̅̅,  produced  at  clock1.  Similarly,  the  left
input  of  bottom  majority  gate  is  In1  and  the  Selector
line, Sel, arrives at top input of the majority gate, both
at  Clock0.  The  output,  In0.Sel  produced  at  Clock1.
There  is  another  majority  gate  at  right  side  of  the
schematics  with  fixed  input  to  logic  '1'  (+1  polarity)
performing  as  an  OR  gate.  The  output  of  previous
mentioned  majority  gates  arrives  at  top  and  bottom
inputs of this majority gate at Clock2. The final result,
        ̅̅̅̅           ,  which  is  the  output  of  circuit  is
computed at Clock3.

Fig. 12. High-level block diagram of 2:1 multiplexer
presented by Mardiris et al.

Fig. 13. Elementary blocks layout implementation of
the 2x1 multiplexer designed by Mardiris et al., (a)
AND block, (b) (    ̅) AND block, (c) OR block, and
(d) Delay block

3.2. Teodosio and Sousa Multiplexer

In  September,  2007,  T.  Teodosio  and  L.  Sousa
presented  QCALG,  a  layout  generation  tool  for  QCA
circuits  [18].  For  comparison  purposes,  they  first
presented a handmade version of a 2:1 multiplexer. The
presented tool in the thesis also generated a  layout  for
the  same  circuit  automatically.  In  this  section  both
manually  elaborated  and  automatically  generated
layouts have been reviewed.

3.2.1. Manual multiplexer

As  it  is  shown  in  Fig.  16,  Eq.  1  is  employed  for
implementing  a  2:1  multiplexer.  Two  majority  gates
with  fixed  input  to  logic  '0'  (-1  polarity)  are  visible  at

Fig. 14. 2:1 The QCA multiplexer presented by
Mardiris et.al.

Fig. 15. Simulation results for 2:1QCA multiplexer
presented by Mardiris et al.

73

Majlesi Journal of Electrical Engineering                                                                             Vol. 11, No. 2, June 2017

In1.Sel. At the bottom of the circuit, the third  majority
gate  with logic  '1'  fixed input performs as a two input
OR  gate  which  its  inputs  are  come  from  previously
mentioned  majority  gates,  results  in  Eq.1  as  the  final
output of the multiplexer.

Fig. 16. Manual QCA multiplexer design presented by
T. Teodosio and L.Sousa

(a)

(b)
Fig. 18. (a) Comparison between usual and in-wire
inverters. A is input cell. The usual inverter's output is
labeled as Y, and the output of the in-wire inverter is X.
(b) Simulation results.

Fig. 17. Simulation results for 2:1 QCA multiplexer
manually designed by T. Teodosio and L.Sousa

is  a

3.2.2. QCALG automatically generated layout
QCA  Layout  Generator  (QCALG)

tool
developed  by  T.  Teodosio  and  L.  Sousa,  which
automatically  create  a  layout  for  an  input  logic
function.  In-wire  inverter  is  a  new  structure  for
inverting a signal proposed which is a half-cell along a
binary  wire.  Fig.  18  compares  usual  and  in-wire
inverter  for  an  input  signal.  Fig.  19  shows  the
automatically  produced  layout  of  2:1  multiplexer  by
QCALG.  The  software  does not  use  different  symbols
for  via  cells.  As  can  be  seen  in  the  figure,  Sel  signal,
which  is  inverted  using  in-wire  inversion  structure,
enters right  hand  majority  gate. In0 signal passes over
the  wire  carrying  Sel  signal  and  enters  into  another
input of the same majority gate. The third input of the
mentioned majority gate is fixed to logic  '0' to convert
the majority gate to an AND gate, resulting          ̅̅̅̅ as
the output of the majority gate. At the left hand of the
circuit,  a  similar  majority  gate  exist  which  produces

74

Fig. 19. Layout of 2:1 QCA multiplexer designed
automatically by QCALG software.

3.3. Kim et al. Multiplexer

In another research conducted by  K. Kim et al.[19]
with  the  aim  of  designing  a  robust  QCA  adder,  a  2:1
multiplexer is designed by the authors as a part of serial
adder.  In  the  design  proposed  by  K.  Kim  and  his
coworkers,  Eq.1  is  employed  as  logic  function  of  the

Majlesi Journal of Electrical Engineering                                                                             Vol. 11, No. 2, June 2017

multiplexer.  As  can  be  observed  in  Fig.  20,  two
majority  gates  with  fixed  input  '0',  perform  as  two
AND  gates  in  the  circuit.  The  left  input  of  the  top
majority  gate  is In0, and the bottom input is     ̅̅̅̅. Both
inputs arrive at Clock0. The output of top majority gate
is          ̅̅̅̅.  Likewise,  the  left  input  of  the  bottom
majority gate is In1 and Sel enters at its top input. The
inputs  of  this  gate  arrive  at  Clock0  too. The  output  of
the  gate  is  In1.Sel.  Both  mentioned  majority  gates
produce  their  outputs  at  Clock1  which  enter  the  third
majority gate at Clock2. Since one of the inputs of third
majority gate is fixed to logic '1', it performs as an OR
gate. The computed function of multiplexer is available
at Clock3.

(a)

Fig. 20. K. Kim et al. 2:1 multiplexer

3.4. Hashemi et. al. Multiplexer

In 2008, another work done by Hashemi et al. [20]
which  leads  to  design  a  different  2:1  multiplexer,  the
authors  use  a  different  function  for  designing  the
multiplexer which is formulated as Eq. 4.

       ( (        ̅̅̅̅   )   (           )     )

(4)

n which, M is the majority function.

 When  Sel=0,   (        ̅̅̅̅   )    (        )    .
Furthermore,   (           )    (        )=0.
So,
       (        )      .  In  addition,  when  Sel=1,
 (        ̅̅̅̅   )    (        )      ,
and
 (           )    (        )      . Replacing in Eq. 4
results        (             )      .  This  is  exactly
the  operation  of  a  2:1  multiplexer.  When  Sel=0,
Out=In0, and when Sel=1, Out=In1. Fig. 21 shows the
layout of the implemented function.

(b)
Fig. 21. (a) 2:1 The Multiplexer designed by Hashemi
et al. (b) Simulation results.

is

The

equivalent

first  majority  gate

to
 (        ̅̅̅̅   )  where  In1  comes  from  right  hand,     ̅̅̅̅
from  bottom  and  fixed  value  '1'  comes  from  the  left.
The select signal is inverted with diagonally placement
of  two  cells  as  can  be  seen  in  the  figure.  The  second
majority  gate  is  implementation  of   (           ).  The
bottom input is In1, the right hand input is Sel, and the
top  input  is  fixed  zero  value.  The  third  majority  gate
implements  the  main  function  where  its  first  input  is
supplied  from  the  output  of  first  majority  gate,  the
second  input  comes  from  the  second  majority  gate
output and the third input is In0. This circuit has been
constructed  in  three  layers.  The  first  layer  is  the  main
layer, which is the backbone of the circuit. The second
layer from the bottom contained only via cells. The top
layer  only  contains  a  wire,  which  transmits  the  select
signal over the signal In1.

75

Majlesi Journal of Electrical Engineering                                                                             Vol. 11, No. 2, June 2017

3.5. Roohi et al. multiplexer

The  2:1  multiplexer  design,  proposed  by  A.  Roohi
et al. [21], which is illustrated in Fig. 22.a, implements
Eq.  1.  Two  majority  gates  in  top  and  bottom  of  the
circuit  share  a  fixed  logical  '0'  input  to  act  as  AND
functions. The top input of top majority gate is In0 and
the  left  input  comes  from  Sel.  Likewise,  the  bottom
input of bottom majority gate is In1 and the left input is
   ̅̅̅̅,  which  comes  diagonally  from  Sel  input.  Both
majority  gates  perform  the  computation  in  Clock  1.
Another majority gate can be seen on the right side of
the  circuit  with  a  fixed  logical  '1'  input.  This  majority
gate plays the role of an OR gate and produces the final
output  in  Clock  2.  Figure  22.b  shows  the  simulation
results of the multiplexer.

3.6. Sen et al. multiplexer

One  of  the  recent  studies  and  presented  designs  of
2:1 multiplexer belongs to B. Sen and his coworkers in
2012  [22].  As  can  be  observed  in  Fig.  23.a,  the
presented  design  is  very  compact.  The  multiplexer  is
implemented  using  Eq.  1  function.  The  first  majority
gate with a fixed logic '0' input performs as a two-input
AND gate with first input I0 and second input    ̅̅̅̅. The
select line is inverted with diagonally placement of two
cells as shown in the figure. The second majority gate
also  performs  as  an  AND  gate  with  top  input  Sel  and
bottom input I1. The outputs of the majority gates enter
the third majority gate, which has a fixed logic '1' input
and performs as an OR  gate  and implements the  main
function.  The  simulation  results  are  presented  in  Fig.
23.b.

(a)

76

(b)
Fig. 22. (a) 2:1 The multiplexer designed by A. Roohi
et. al. (b) Simulation results.

(a)

(b)
Fig. 23. (a) 2:1 The multiplexer designed by B. Sen et.
al. (b) Simulation results.

3.7. Sabbaghi and Kianpour multiplexer

In  a  recent  study,  R.  Sabbaghi  and  M.  Kianpour
[23]  proposed  a  compact  multiplexer  design,  which  is
depicted  in  figure  24.a.  The  circuit  implements  Eq.  1.
Two  majority  gates  are  seen  in  top  and  bottom  of  the
circuit with one input fixed to logical '0' acting as AND
gates. Another input of these majority gates is an input,
In1 for top gate and In2 for the bottom one. The bottom
majority gate receives Sel signal directly from the left.
The left input of the top majority  gate  is     ̅̅̅̅, which is
inverted  signal  of  Sel  using  a  Tougaw  inversion  gate.
All  of
the  above-mentioned  computations  are
performed  in  Clock  0.  The  majority  gate  on  the  right
hand of the circuit with a fixed logical '1' as one of its
inputs, acts as an OR gate, which combines the outputs
of  the  AND  gates  and  produces  the  final  output  in

Majlesi Journal of Electrical Engineering                                                                             Vol. 11, No. 2, June 2017

Clock  1.  The  simulation  results  are  presented  in  Fig
24.b.

(a)

(b)
Fig. 24. (a) 2:1 The multiplexer designed by R.
Sabbaghi and M. Kianpour (b) Simulation results.

4. COMPARISON

All  multiplexer  designs  have  been  implemented  in
QCA  Designer  version  2.0.3.  The  software  configured
for  simulation  in  Bistable  mode  according  to  Table  2.
The presented circuits have been compared by different
aspects  including  number  of  cells,  dimensions,  area,
latency, number of majority gates, type of inverter, and
number  of  layers.  The  results  of  comparison  are
summarized in Table 3.

As  it  can  be  inferred  from  Table  3,  the  circuit,
which  was  automatically  designed  by  QCALG
software, is the most complex and the largest circuit in
terms of dimensions and the circuit presented by B. Sen
et  al.  is  the  smallest.  All  presented  designs  use  three

majority  gates.  This  is  due  to  presence  of  three
AND/OR  operators  in  the  Eq.  1,  which  has  been
employed in all designs except the presented design by
Hashemi  and  her  coworkers,  which  also  used  three
majority
the  proposed  multiplexer
function.

functions

in

Table 2. The QCADesigner configuration for
simulating in Bistable mode.
Attributes
Number Of Samples
Convergence Tolerance
Radius of Effect [nm]
Relative Permittivity
Clock High
Clock Low
Clock Shift
Clock Amplitude Factor
Layer Separation
Maximum Iteration Per Sample

Values
12800
0.001000
65.000000
12.900000
9.800000e-022
3.800000e-023
0.000000e+000
2.000000
11.500000
100

In  terms  of  circuit  delay,  the  multiplexer  designed
by  Sabbaghi  and  Kianpour  with  0.5  clock  cycle  is  the
fastest circuit.  The  multiplexers designed by  B.  Sen et
al.  and  Roohi  et  al.,  both  have  latency  of  0.75  cycle.
The  multiplexer  which  is  automatically  designed  by
QCALG  has  the  latency  of  2.25  cycles  and  is  the
slowest  design.  All  other  investigated  circuits  produce
the  output  in  one  cycle.  In  terms  of  circuit  area,  the
proposed designs by Sen et al., Sabbagi and Kianpour,
Roohi el al., Kim et al., and  Hashemi et al., are under
0.1  µm2.  Two  designs  proposed  by  Sen  et  al.  and
Sabbaghi and Kianpour with 0.02 µm2 are minimum in
circuit  area.  Four  types  of  inverter  structure  can  be
observed in the investigated designs: 1) Inverter chain,
2)  Tougaw  inverter,  3)  Inverter  by  placing  two  cells
diagonally,  and  4)  In-wire  inverter  using  a  half-cell.
Comparing  the  type  of  inverter  against  complexity,
dimensions  and  area  of  the  circuits  shows  that  both
smallest  circuits  (B.  Sen  et  al.  and  S.  Hashemi  et  al.)
employ  diagonally  cell  placement  as  the  inversion
structure.

77

Majlesi Journal of Electrical Engineering                                                                             Vol. 11, No. 2, June 2017

Table 3. Presented multiplexers comparison

Multiplexer

V.A. Mardiris et al. [17]
T. Teodosio and L. Sousa
[18], manual
T. Teodosio and L. Sousa
[18], QCALG tool
K. Kim et al. [19]
S. Hashemi et al. [20]

A. Roohi et al. [21]

B. Sen et al. [22]

R. Sabbaghi and M.
Kianpour [23]

Complexity
(# cells)
67
84

151

46
36

27

19

26

Dimensions

14x18
22x14

29x22

9x13
8x13

9x8

7x7

6x8

Area
(µm2)
0.15
0.19

0.39

0.07
0.06

0.03

0.02

0.02

Latency (Clock
cycles)
1
1

Majority
gates
3
3

2.25

1
1

0.75

0.75

0.5

3

3
3

3

3

3

Inversion
structure
Inverter Chain
Tougaw

In-wire

Tougaw
Diagonally cell
placement
Diagonally cell
placement
Diagonally cell
placement
Tougaw

Layers

1
3

3

1
3

1

1

1

5. CONCLUSION

Multiplexers  are  important  part  of  most  logical
circuits  and  control  systems.  In  this  study,  various
proposed designs for QCA multiplexer  were reviewed.
At  first,  six  different  designs  were  presented  and  the
logic  of  the  circuits  was  discussed.  Afterward,  the
presented  circuits  were  compared  based  on  different
aspects  including  number  of  cells,  dimensions,  area,
latency, number of majority gates, type of inverter, and
number of layers. The circuit, which was automatically
designed  by  QCALG  software,  is  the  most  complex
and  the  largest  circuit  in  terms  of  dimensions.  In
addition,  the  circuit  also  has  the  most  latency.  The
proposed  multiplexer  by  Sen  and  his  coworkers,  with
the  least  number  of  cells  and  minimum  size  is  the
fastest circuit which is designed in a single layer. Four
types  of  inverter  structure  has  been  observed  in  the
investigated  designs:  1)  Inverter  chain,  2)  Tougaw
inverter,  3)  Inverter  by  placing  two  cells  diagonally,
and 4) In-wire inverter using a half-cell.

REFERENCES

[1]  C.  S.  Lent,  P.  D.  Tougaw,  and  W.  Porod,  “Bistable
saturation  in  coupled  quantum  dots  for  quantum
cellular automataˮ, Applied Physics Letters, Vol. 62,
pp. 714-716, 1993.

[2]  C.  G.  Smith,  “Computation  without  currentˮ,

Science, Vol. 284, p. 274, 1999.

in

of

Code

[3]  J.  Iqbal,  F.  Khanday,  and  N.  Shah,  “Efficient
(QCA)
Convertersˮ,
Information  Science  and

Quantum  Dot  Cellular  Automata
Implementation
Communications
Management Engineering, Vol. 3, p. 504, 2013.
[4]  M.  Kianpour,  R.  Sabbaghi-Nadooshan,  “Novel
Design of n-bit Controllable Inverter by Quantum-
dot  Cellular  Automataˮ,  International  Journal  of
Nanoscience  and  Nanotechnology,  Vol.  10,  pp.  117-
126, 2014.

[5]  S.  Rajkumar,  N.  K.  Goyal,  “Review  of  multistage
interconnection  networks  reliability  and  fault-
toleranceˮ, IETE Technical Review, pp. 1-8, 2015.
[6]  M.  I.  Salman,  M.  Q.  Abdulhasan,  C.  K.  Ng,  N.  K.
Noordin, A. Sali, and B. Mohd Ali, “Radio resource

78

management  for  green  3gpp  long  term  evolution
cellular  networks:  review  and  trade-offsˮ,  IETE
Technical Review, Vol. 30, pp. 257-269, 2013.

[7]  H. W. Chang, W.-Y. Liang, and C. W. Chiou, “Low
Cost  Dual-Basis  Multiplier  over  GF  (2  m)  Using
Multiplexer  Approachˮ,  in  Knowledge  Discovery
and Data Mining, ed: Springer, 2012, pp. 185-192.
[8]  S. Kamal, C. A. Azurdia-Meza, and K. Lee, “Family
to  Enhance  Orthogonal
of  Nyquist-I  Pulses
Frequency
System
Performanceˮ, IETE Technical Review, Vol. 33, pp.
187-198, 2016.

Division  Multiplexing

[9]  M.  P.  Kumar,  S.  Murali,  and  K.  Veezhinathan,
“Network-on-chips  on 3-D ICs: Past, present, and
futureˮ,  IETE  Technical  Review,  Vol.  29,  pp.  318-
335, 2012.

[10]  S. Rawat, A. Sah, and S. Pundir, “Implementation
of Boolean functions through multiplexers with the
help of Shannon expansion theoremˮ, International
Journal  of  Computer  Applications  (0975–8887),
2013.

[11]  K.  Walus,  T.  J.  Dysart,  G.  A.  Jullien,  and  R.  A.
Budiman,  “QCA  Designer:  A  rapid  design  and
simulation
cellular
automataˮ,  IEEE  Transactions  on  Nanotechnology,
Vol. 3, pp. 26-31, 2004.

quantum-dot

tool

for

[12]  C.  S.  Lent,  P.  D.  Tougaw,  W.  Porod,  and  G.  H.
automataˮ,

“Quantum

Bernstein,
Nanotechnology, vol. 4, p. 49, 1993.

cellular

[13]  C.  S.  Lent,  P.  D.  Tougaw,  and  W.  Porod,
“Quantum  cellular  automata:  the  physics  of
computing  with
of  quantum  dot
arrays
moleculesˮ,  in  Proceedings  of Workshop  on  Physics
and Computation, 1994. PhysComp'94. , 1994, pp. 5-
13.

[14]  A.  Safavi,  M.  Mosleh,  “An  Overview  of  Full
Adders in QCA Technologyˮ, International Journal
of Computer Science & Network Solutions, Vol. 1, pp.
12-35, 2013.

[15]  I.  Amlani,  A.  O.  Orlov,  G.  Toth,  G.  H.  Bernstein,
C.  S.  Lent,  and  G.  L.  Snider,  “Digital  logic  gate
using  quantum-dot  cellular  automataˮ,  science,
Vol. 284, pp. 289-291, 1999.

[16]  K.  Hennessy,  C.  S.  Lent,  “Clocking  of  molecular
quantum-dot  cellular  automataˮ,  Journal  of

Majlesi Journal of Electrical Engineering                                                                             Vol. 11, No. 2, June 2017

Vacuum  Science  &  Technology,  Vol.  19,  pp.  1752-
1755, 2001.

[17]  V. Mardiris, C. Mizas, L. Fragidis, and V. Chatzis,
“Design  and  simulation  of  a  QCA  2  to  1
multiplexerˮ,
International
Conference  on  COMPUTERS,  Heraklion,  Greece,
2008, pp. 572-576.

12th  WSEAS

in

layout

generation

[18]  T. Teodósio, L. Sousa,  “QCA-LG: A tool for the
of  QCA

automatic
combinational circuitsˮ, in Norchip, 2007, pp. 1-5.
[19]  K.  Kim,  K.  Wu,  and  R.  Karri,  “The  robust  QCA
adder  designs  using  composable  QCA  building
blocksˮ,
transactions  on  computer-aided
design of integrated circuits and systems, Vol. 1, pp.
176-183, 2007.

IEEE

in

Symposium

[20]  S.  Hashemi,  M.  R.  Azghadi,

and  A.
Zakerolhosseini,  “A  novel  QCA  multiplexer
designˮ,
on
International
Telecommunications, IST 2008., 2008, pp. 692-696.
[21]  A.  Roohi,  H.  Khademolhosseini,  S.  Sayedsalehi,
and  K.  Navi,  “A  novel  architecture  for  quantum-
dot  cellular  automata  multiplexerˮ,  International
Journal of Computer Science Issues, Vol. 8, 2011.
[22]  B. Sen, M. Dutta, D. K. Singh, D. Saran, and B. K.
Sikdar,  “QCA  multiplexer  based  design  of
reversible  ALUˮ,  in  IEEE  International  Conference
on Circuits and Systems (ICCAS), 2012, pp. 168-173.
[23]  R.  Sabbaghi-Nadooshan,  M.  Kianpour,  “A  novel
QCA  implementation  of  MUX-based  universal
shift
of  Computational
Journal
Electronics, Vol. 13, pp. 198-210, 2014.

registerˮ,

79

