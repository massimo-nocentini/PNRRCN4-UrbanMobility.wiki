# Random graphs generation


Generation of directed graph with networkx's [erdos_renyi_graph](https://networkx.org/documentation/stable/reference/generated/networkx.generators.random_graphs.erdos_renyi_graph.html#networkx.generators.random_graphs.erdos_renyi_graph) function.

On one hand, the Python [script](https://github.com/massimo-nocentini/PNRRCN4-UrbanMobility/blob/master/lua/random-graph.py) calls that function and prints on the standard out each edge, line by line. On the other hand, the Lua [script](https://github.com/massimo-nocentini/PNRRCN4-UrbanMobility/blob/master/lua/diameter.lua) actually consumes the edges and compute the approximation of the diameter according to the proposed algorithm.

## $p = 0.5$


```
../data/erdos-renyi/100-0.618p.txt	100	6133	0.8	8	1	1.0	2	1.40125
../data/erdos-renyi/100-0.618p.txt	100	6133	0.8	8	10	0.0	2	1.380375
../data/erdos-renyi/100-0.618p.txt	100	6133	0.8	8	30	0.0	2	1.3853333333333
../data/erdos-renyi/100-0.618p.txt	100	6133	0.2	100	1	0.0	2	1.3957
../data/erdos-renyi/100-0.618p.txt	100	6133	0.2	100	10	0.0	2	1.38121
../data/erdos-renyi/100-0.618p.txt	100	6133	0.2	100	30	0.0	2	1.3817966666667
../data/erdos-renyi/100-0.618p.txt	100	6133	0.1	100	1	0.0	2	1.3818
../data/erdos-renyi/100-0.618p.txt	100	6133	0.1	100	10	0.0	2	1.38503
../data/erdos-renyi/100-0.618p.txt	100	6133	0.1	100	30	0.0	2	1.38315
../data/erdos-renyi/200-0.618p.txt	200	24594	0.8	9	1	21.0	2	1.3983333333333
../data/erdos-renyi/200-0.618p.txt	200	24594	0.8	9	10	0.0	2	1.3889444444444
../data/erdos-renyi/200-0.618p.txt	200	24594	0.8	9	30	0.0	2	1.3869074074074
../data/erdos-renyi/200-0.618p.txt	200	24594	0.2	133	1	0.0	2	1.3818796992481
../data/erdos-renyi/200-0.618p.txt	200	24594	0.2	133	10	0.0	2	1.3830112781955
../data/erdos-renyi/200-0.618p.txt	200	24594	0.2	133	30	0.0	2	1.3835275689223
../data/erdos-renyi/200-0.618p.txt	200	24594	0.1	200	1	0.0	2	1.387625
../data/erdos-renyi/200-0.618p.txt	200	24594	0.1	200	10	0.0	2	1.38416
../data/erdos-renyi/200-0.618p.txt	200	24594	0.1	200	30	0.0	2	1.3837766666667
../data/erdos-renyi/500-0.618p.txt	500	154221	0.8	10	1	1042.0	2	1.378
../data/erdos-renyi/500-0.618p.txt	500	154221	0.8	10	10	0.0	2	1.386
../data/erdos-renyi/500-0.618p.txt	500	154221	0.8	10	30	0.0	2	1.3829
../data/erdos-renyi/500-0.618p.txt	500	154221	0.2	156	1	0.0	2	1.3823205128205
../data/erdos-renyi/500-0.618p.txt	500	154221	0.2	156	10	0.0	2	1.3825166666667
../data/erdos-renyi/500-0.618p.txt	500	154221	0.2	156	30	0.0	2	1.3827170940171
../data/erdos-renyi/500-0.618p.txt	500	154221	0.1	500	1	0.0	2	1.382924
../data/erdos-renyi/500-0.618p.txt	500	154221	0.1	500	10	0.0	2	1.3824052
../data/erdos-renyi/500-0.618p.txt	500	154221	0.1	500	30	1.0	2	1.3823381333333
```

## $p = 0.01$


```
../data/erdos-renyi/100-0.618p.txt	90	91	0.8	8	1	0.0	11	4.1142857142857
../data/erdos-renyi/100-0.618p.txt	90	91	0.8	8	10	0.0	11	4.653633571017
../data/erdos-renyi/100-0.618p.txt	90	91	0.8	8	30	0.0	11	4.3502717194105
../data/erdos-renyi/100-0.618p.txt	90	91	0.2	90	1	0.0	11	4.6401209677419
../data/erdos-renyi/100-0.618p.txt	90	91	0.2	90	10	0.0	11	4.6616617560699
../data/erdos-renyi/100-0.618p.txt	90	91	0.2	90	30	0.0	11	4.6510637101432
../data/erdos-renyi/100-0.618p.txt	90	91	0.1	90	1	0.0	11	4.6755102040816
../data/erdos-renyi/100-0.618p.txt	90	91	0.1	90	10	0.0	11	4.6481530237977
../data/erdos-renyi/100-0.618p.txt	90	91	0.1	90	30	0.0	11	4.6380310517041
../data/erdos-renyi/200-0.618p.txt	194	385	0.8	9	1	0.0	17	6.1894108873975
../data/erdos-renyi/200-0.618p.txt	194	385	0.8	9	10	0.0	17	6.3811773569816
../data/erdos-renyi/200-0.618p.txt	194	385	0.8	9	30	0.0	17	6.4504441790313
../data/erdos-renyi/200-0.618p.txt	194	385	0.2	132	1	0.0	17	6.4197114928348
../data/erdos-renyi/200-0.618p.txt	194	385	0.2	132	10	0.0	17	6.4208821628575
../data/erdos-renyi/200-0.618p.txt	194	385	0.2	132	30	0.0	17	6.4396420918427
../data/erdos-renyi/200-0.618p.txt	194	385	0.1	194	1	0.0	17	6.4793048250629
../data/erdos-renyi/200-0.618p.txt	194	385	0.1	194	10	0.0	17	6.4404078106822
../data/erdos-renyi/200-0.618p.txt	194	385	0.1	194	30	0.0	17	6.426432378258
../data/erdos-renyi/500-0.618p.txt	500	2485	0.8	10	1	0.0	9	3.9333333333333
../data/erdos-renyi/500-0.618p.txt	500	2485	0.8	10	10	0.0	9	3.8909036144578
../data/erdos-renyi/500-0.618p.txt	500	2485	0.8	10	30	0.0	9	3.9285073627845
../data/erdos-renyi/500-0.618p.txt	500	2485	0.2	156	1	0.0	9	3.923874987128
../data/erdos-renyi/500-0.618p.txt	500	2485	0.2	156	10	0.0	9	3.9093952734013
../data/erdos-renyi/500-0.618p.txt	500	2485	0.2	156	30	0.0	9	3.9185425462534
../data/erdos-renyi/500-0.618p.txt	500	2485	0.1	500	1	0.0	9	3.9177510040161
../data/erdos-renyi/500-0.618p.txt	500	2485	0.1	500	10	0.0	9	3.9232791164659
../data/erdos-renyi/500-0.618p.txt	500	2485	0.1	500	30	1.0	9	3.9249215528782
```

# SNAP

Another source of graphs is [SNAP](https://snap.stanford.edu/snap/index.html)