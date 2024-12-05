
# WebGraph in Rust

The [WebGraph](https://webgraph.di.unimi.it/) framework has been ported to [webgraph-rs](https://github.com/vigna/webgraph-rs) which is written in [Rust](https://www.rust-lang.org/) and we take the opportunity to experiment with it. First install the system with 
```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```
in order to load, compile and creating the `webgraph` executable, it needs to type the command 
```bash
cargo install webgraph
``` 

# Elias-Fano encodings

First of all we allow random access to successors by creating the Elias-Fano encoding of the graph with the command `webgraph build ef pg`:

```
             Type             Code  Improvement   Weight      Bytes             Bits
       outdegrees            Gamma       0.000%    0.000     0.000                 0
reference_offsets            Unary       0.000%    0.000     0.000                 0
     block_counts            Unary       0.000%    0.000     0.000                 0
           blocks            Unary         NaN%    0.000     0.000                 0
  interval_counts            Unary       5.991%    0.021     4.862M         38897857
  interval_starts    Zeta { k: 5 }      30.884%    0.191    44.900M        359197369
    interval_lens Golomb { b: 13 }       8.671%    0.011     2.683M         21464453
  first_residuals    Zeta { k: 5 }       4.537%    0.316    74.249M        593993096
        residuals            Unary      66.667%    0.461   108.208M        865667642

 Old bit size:      19435000014
 New bit size:      17555779597
   Saved bits:       1879220417
Old byte size:           2.429G
New byte size:           2.194G
  Saved bytes:         234.903M
  Improvement:           9.669%
```
Having the ability to traverse the graph backward, using transposed edges namely, is very important for the implementation of our algorithm; therefore, we create the necessary representations via the command `TMPDIR=/data/bitcoin webgraph transform transpose pg pg-t`. Consequently, we generate the Elias-Fano encoding for the transposed graph too via the command `webgraph build ef pg-t`:

```
             Type             Code  Improvement   Weight      Bytes             Bits
       outdegrees  Golomb { b: 2 }      12.084%    0.445    37.168M        297343088
reference_offsets            Unary       0.000%    0.000     0.000                 0
     block_counts            Unary       0.000%    0.000     0.000                 0
           blocks            Unary         NaN%    0.000     0.000                 0
  interval_counts            Unary       0.074%    0.000    24.270K           194160
  interval_starts    Zeta { k: 4 }      25.414%    0.010   794.136K          6353087
    interval_lens            Gamma       0.000%    0.000     0.000                 0
  first_residuals    Zeta { k: 5 }       3.609%    0.305    25.444M        203555022
        residuals    Zeta { k: 4 }       2.180%    0.241    20.091M        160731919

 Old bit size:      17629244059
 New bit size:      16961066783
   Saved bits:        668177276
Old byte size:           2.204G
New byte size:           2.120G
  Saved bytes:          83.522M
  Improvement:           3.790%
```

# Average distance

We version our implementation in [avgdist-rs](https://github.com/massimo-nocentini/avgdist-rs) repo, then load it with:
```
git clone git@github.com:massimo-nocentini/avgdist-rs.git
cd avgdist-rs
cargo build --release
```
then time the execution by `time target/release/avgdist-rs` yields:
```
,.
|V| = 668261953, |E| = 2162523341, |S| = 1, reachable pairs 527435415, average distance 106.10536190483151.

real	3m49.632s
user	3m37.414s
sys	0m12.210s
```
using a sample of size 1. A bigger instance with a sample of size 10 yields:

```
|V| = 668261953, |E| = 2162523341, |S| = 10, reachable pairs 3986126127, average distance 90.78557376240293.

real    50m59.700s
user    48m50.738s
sys     2m8.772s
```

A work in progress output:
```
|V| = 668261953, |E| = 2162523341, |S| = 2932.
*** |s| = 1
after 1, reachable pairs 524901267,average distance 106.6319164133395.
*** |s| = 2
after 1, reachable pairs 631911640,average distance 104.73082077582872.
after 2, reachable pairs 1194764795,average distance 102.77049131415025.
*** |s| = 3
after 1, reachable pairs 615277367,average distance 104.45228678304366.
after 2, reachable pairs 1159266821,average distance 104.1936943074126.
after 3, reachable pairs 1760924128,average distance 102.89052710509513.
*** |s| = 4
after 1, reachable pairs 248413170,average distance 58.55676277147464.
after 2, reachable pairs 559556393,average distance 60.05278262453879.
after 3, reachable pairs 1154618631,average distance 82.6238376193325.
after 4, reachable pairs 1743796826,average distance 90.28024111336465.
*** |s| = 5
after 1, reachable pairs 453864726,average distance 108.1130144535621.
after 2, reachable pairs 978474950,average distance 105.23293686363662.
after 3, reachable pairs 1403430066,average distance 99.35824871946274.
after 4, reachable pairs 2001064661,average distance 99.803249231435.
after 5, reachable pairs 2369282892,average distance 94.35856193275548.
*** |s| = 6
after 1, reachable pairs 581107609,average distance 101.81965923285648.
after 2, reachable pairs 1161006801,average distance 101.22870640531244.
after 3, reachable pairs 1739119224,average distance 101.71038394145197.
after 4, reachable pairs 2345826577,average distance 101.77078918310848.
after 5, reachable pairs 2874487367,average distance 101.94521091697669.
after 6, reachable pairs 3389815576,average distance 102.47202226083581.
*** |s| = 7
after 1, reachable pairs 586782079,average distance 106.37568686892362.
after 2, reachable pairs 748855256,average distance 94.65942726320398.
after 3, reachable pairs 1033428355,average distance 86.76654735683152.
after 4, reachable pairs 1621997683,average distance 92.90317240853913.
after 5, reachable pairs 2207969274,average distance 95.80897213382146.
after 6, reachable pairs 2412375181,average distance 92.7335081449754.
after 7, reachable pairs 2994233161,average distance 94.40014692262638.
*** |s| = 8
after 1, reachable pairs 620460219,average distance 106.47303268124593.
after 2, reachable pairs 1240760787,average distance 105.34274060596984.
after 3, reachable pairs 1713165399,average distance 105.09612320625675.
after 4, reachable pairs 2202313858,average distance 105.87555044345545.
after 5, reachable pairs 2519752606,average distance 100.34557728640762.
after 6, reachable pairs 2585624360,average distance 98.8357470518262.
after 7, reachable pairs 2853235839,average distance 95.52148038226012.
after 8, reachable pairs 3445765788,average distance 96.8582042587742.
```