# The proposed algorithm

Let $G = (V, E)$ be a directed, *acyclic* graph where $V$ and $E$ are the sets of vertices and edges, respectively.
Let $G^{T} = (V, E^{T})$ be the *transposed* of $G$, where

$$ E^{T} = \lbrace (v, u): (u, v)\in E \rbrace$$

Define also $n = |V|$ and $R = |\lbrace (u, v) : u, v\in V \rbrace|$ such that there exists a path from $u$ to $v$ in the graph $G$. Let $S_k = (v_1, ..., v_k)$ be a sample of $k$ vertices uniformly choosen from $V$. For each $v_i \in S_k$ choose at random $u_i \in N_{E^{T}}(v_i)$, where $N_{E^{T}}: V \rightarrow 2^{V}$ denotes the neighborhood of a vertex in the transposed graph. The collection composed of each $u_i$, for all $\lbrace i\in{1,...,k}\rbrace$, is our sample $U_k$ of vertices. To estimate the diameter, for each $u \in U_k$ compute $B_u = BFS(u, G)$ where $B_u=\lbrace (v, d) \in V \times \mathbb{N} \rbrace$ is a set of distances; then accumulate 

$$
\sum_{(v, d)\in B_u}{d}
$$

and $|B_u|$ in two variables $D$ and $C$, respectively initialized both to $0$. The ratio $\frac{D}{C}$ is the desired estimation of the diameter.

## A sketch in Smalltalk

<p align="center">
<img src="https://github.com/massimo-nocentini/PNRRCN4-UrbanMobility/blob/master/images/PNRRCN4FruitTestCase-testExportCompiledMethods-sampling.svg">
</p>

<p align="center">
<img src="https://github.com/massimo-nocentini/PNRRCN4-UrbanMobility/blob/master/images/PNRRCN4FruitTestCase-testExportCompiledMethods-bfs.svg">
</p>

<p align="center">
<img src="https://github.com/massimo-nocentini/PNRRCN4-UrbanMobility/blob/master/images/PNRRCN4FruitTestCase-testExportCompiledMethods-diameter.svg">
</p>

# Random graphs generation

For the sake of testing, we set up a benchmark of experiments on directed graph randomly generated with networkx's [erdos_renyi_graph](https://networkx.org/documentation/stable/reference/generated/networkx.generators.random_graphs.erdos_renyi_graph.html#networkx.generators.random_graphs.erdos_renyi_graph) function.

On one hand, the [Python script](https://github.com/massimo-nocentini/PNRRCN4-UrbanMobility/blob/master/lua/random-graph.py) calls that function and prints on the standard out each edge, line by line. On the other hand, the [Lua script](https://github.com/massimo-nocentini/PNRRCN4-UrbanMobility/blob/master/lua/diameter.lua) actually consumes the edges and compute the approximation of the diameter according to the proposed algorithm.

The next sections report outputs of the [Lua benchmark script](https://github.com/massimo-nocentini/PNRRCN4-UrbanMobility/blob/master/lua/bench.lua). To the line with the structure

$$
f\quad v\quad e\quad \epsilon\quad k\quad n\quad s\quad D\quad d
$$

we attach a meaning according to the table:

|field|meaning|
|---|---|
|$f$|the filename containing the sequence of edges|
|$v$|the number of vertices in the graph|
|$e$|the number of edges in the graph|
|$\epsilon$|the absolute error we accept to admit|
|$k$|the size of the vertices sample|
|$n$|the number of repetition to do for the diameter estimation|
|$s$|the computation elapsed time in seconds|
|$D$|the *true* graph diameter|
|$d$|the estimated graph diameter|

and each section corresponds to the probability $p$ of edge creation among two nodes.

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
../data/erdos-renyi/100-0.618p.txt	88	94	0.8	7	1	0.0	9	3.2638888888889
../data/erdos-renyi/100-0.618p.txt	88	94	0.8	7	10	0.0	9	2.8760343683412
../data/erdos-renyi/100-0.618p.txt	88	94	0.8	7	30	0.0	9	2.7931461255971
../data/erdos-renyi/100-0.618p.txt	88	94	0.2	88	1	0.0	9	2.9041095890411
../data/erdos-renyi/100-0.618p.txt	88	94	0.2	88	10	0.0	9	2.8442326341181
../data/erdos-renyi/100-0.618p.txt	88	94	0.2	88	30	0.0	9	2.8556526555086
../data/erdos-renyi/100-0.618p.txt	88	94	0.1	88	1	0.0	9	2.8828671328671
../data/erdos-renyi/100-0.618p.txt	88	94	0.1	88	10	0.0	9	2.8378971767804
../data/erdos-renyi/100-0.618p.txt	88	94	0.1	88	30	0.0	9	2.8577095715871
../data/erdos-renyi/200-0.618p.txt	197	384	0.8	9	1	0.0	17	5.7329992841804
../data/erdos-renyi/200-0.618p.txt	197	384	0.8	9	10	0.0	17	6.1785767535083
../data/erdos-renyi/200-0.618p.txt	197	384	0.8	9	30	0.0	17	6.1488403683216
../data/erdos-renyi/200-0.618p.txt	197	384	0.2	133	1	0.0	17	6.0200330441966
../data/erdos-renyi/200-0.618p.txt	197	384	0.2	133	10	0.0	17	6.1081440791997
../data/erdos-renyi/200-0.618p.txt	197	384	0.2	133	30	0.0	17	6.1000602975297
../data/erdos-renyi/200-0.618p.txt	197	384	0.1	197	1	0.0	17	6.0964496836865
../data/erdos-renyi/200-0.618p.txt	197	384	0.1	197	10	0.0	17	6.1211627199685
../data/erdos-renyi/200-0.618p.txt	197	384	0.1	197	30	0.0	17	6.0911970762251
../data/erdos-renyi/500-0.618p.txt	499	2513	0.8	10	1	0.0	8	3.780202020202
../data/erdos-renyi/500-0.618p.txt	499	2513	0.8	10	10	0.0	8	3.8683434343434
../data/erdos-renyi/500-0.618p.txt	499	2513	0.8	10	30	0.0	8	3.8444107744108
../data/erdos-renyi/500-0.618p.txt	499	2513	0.2	156	1	0.0	8	3.8665630665631
../data/erdos-renyi/500-0.618p.txt	499	2513	0.2	156	10	0.0	8	3.8660165760166
../data/erdos-renyi/500-0.618p.txt	499	2513	0.2	156	30	0.0	8	3.8634684451351
../data/erdos-renyi/500-0.618p.txt	499	2513	0.1	499	1	0.0	8	3.8760753830894
../data/erdos-renyi/500-0.618p.txt	499	2513	0.1	499	10	0.0	8	3.8638841319002
../data/erdos-renyi/500-0.618p.txt	499	2513	0.1	499	30	1.0	8	3.87141731274
../data/erdos-renyi/800-0.618p.txt	800	6391	0.8	11	1	1.0	7	3.3859369666629
../data/erdos-renyi/800-0.618p.txt	800	6391	0.8	11	10	0.0	7	3.368483331437
../data/erdos-renyi/800-0.618p.txt	800	6391	0.8	11	30	0.0	7	3.3821026282854
../data/erdos-renyi/800-0.618p.txt	800	6391	0.2	168	1	0.0	7	3.3975728589308
../data/erdos-renyi/800-0.618p.txt	800	6391	0.2	168	10	0.0	7	3.3842928660826
../data/erdos-renyi/800-0.618p.txt	800	6391	0.2	168	30	0.0	7	3.3853147287284
../data/erdos-renyi/800-0.618p.txt	800	6391	0.1	669	1	0.0	7	3.3909726470495
../data/erdos-renyi/800-0.618p.txt	800	6391	0.1	669	10	1.0	7	3.3838074873113
../data/erdos-renyi/800-0.618p.txt	800	6391	0.1	669	30	0.0	7	3.3855435263187
../data/erdos-renyi/1k-0.618p.txt	1000	10023	0.8	11	1	3.0	6	3.1717272727273
../data/erdos-renyi/1k-0.618p.txt	1000	10023	0.8	11	10	0.0	6	3.2038727272727
../data/erdos-renyi/1k-0.618p.txt	1000	10023	0.8	11	30	0.0	6	3.1997727272727
../data/erdos-renyi/1k-0.618p.txt	1000	10023	0.2	173	1	0.0	6	3.1972485549133
../data/erdos-renyi/1k-0.618p.txt	1000	10023	0.2	173	10	0.0	6	3.2027849710983
../data/erdos-renyi/1k-0.618p.txt	1000	10023	0.2	173	30	0.0	6	3.20675761079
../data/erdos-renyi/1k-0.618p.txt	1000	10023	0.1	691	1	0.0	6	3.1955745296671
../data/erdos-renyi/1k-0.618p.txt	1000	10023	0.1	691	10	1.0	6	3.2035492040521
../data/erdos-renyi/1k-0.618p.txt	1000	10023	0.1	691	30	1.0	6	3.2046929570671
```

## $p = 0.001$

```
../data/erdos-renyi/100-0.618p.txt	19	10	0.8	5	1	0.0	2	1.0
../data/erdos-renyi/100-0.618p.txt	19	10	0.8	5	10	0.0	2	1.1285714285714
../data/erdos-renyi/100-0.618p.txt	19	10	0.8	5	30	0.0	2	1.0730158730159
../data/erdos-renyi/100-0.618p.txt	19	10	0.2	19	1	0.0	2	1.0952380952381
../data/erdos-renyi/100-0.618p.txt	19	10	0.2	19	10	0.0	2	1.0952380952381
../data/erdos-renyi/100-0.618p.txt	19	10	0.2	19	30	0.0	2	1.0952380952381
../data/erdos-renyi/100-0.618p.txt	19	10	0.1	19	1	0.0	2	1.0952380952381
../data/erdos-renyi/100-0.618p.txt	19	10	0.1	19	10	0.0	2	1.0952380952381
../data/erdos-renyi/100-0.618p.txt	19	10	0.1	19	30	0.0	2	1.0952380952381
../data/erdos-renyi/200-0.618p.txt	67	42	0.8	7	1	0.0	2	1.2222222222222
../data/erdos-renyi/200-0.618p.txt	67	42	0.8	7	10	0.0	2	1.1384654234654
../data/erdos-renyi/200-0.618p.txt	67	42	0.8	7	30	0.0	2	1.1539015614016
../data/erdos-renyi/200-0.618p.txt	67	42	0.2	67	1	0.0	2	1.1698113207547
../data/erdos-renyi/200-0.618p.txt	67	42	0.2	67	10	0.0	2	1.1691795349775
../data/erdos-renyi/200-0.618p.txt	67	42	0.2	67	30	0.0	2	1.1698722825402
../data/erdos-renyi/200-0.618p.txt	67	42	0.1	67	1	0.0	2	1.1698113207547
../data/erdos-renyi/200-0.618p.txt	67	42	0.1	67	10	0.0	2	1.1698173665516
../data/erdos-renyi/200-0.618p.txt	67	42	0.1	67	30	0.0	2	1.1697674887271
../data/erdos-renyi/500-0.618p.txt	315	240	0.8	9	1	0.0	7	1.7
../data/erdos-renyi/500-0.618p.txt	315	240	0.8	9	10	0.0	7	1.5859691621707
../data/erdos-renyi/500-0.618p.txt	315	240	0.8	9	30	0.0	7	1.7600308581787
../data/erdos-renyi/500-0.618p.txt	315	240	0.2	144	1	0.0	7	1.929347826087
../data/erdos-renyi/500-0.618p.txt	315	240	0.2	144	10	0.0	7	1.8589066561783
../data/erdos-renyi/500-0.618p.txt	315	240	0.2	144	30	0.0	7	1.8643905576483
../data/erdos-renyi/500-0.618p.txt	315	240	0.1	315	1	0.0	7	1.8403465346535
../data/erdos-renyi/500-0.618p.txt	315	240	0.1	315	10	0.0	7	1.8501200888754
../data/erdos-renyi/500-0.618p.txt	315	240	0.1	315	30	0.0	7	1.8481692978826
../data/erdos-renyi/800-0.618p.txt	633	626	0.8	11	1	0.0	13	3.6477272727273
../data/erdos-renyi/800-0.618p.txt	633	626	0.8	11	10	0.0	13	2.8246287339872
../data/erdos-renyi/800-0.618p.txt	633	626	0.8	11	30	0.0	13	3.3522508412573
../data/erdos-renyi/800-0.618p.txt	633	626	0.2	162	1	0.0	13	3.4070891514501
../data/erdos-renyi/800-0.618p.txt	633	626	0.2	162	10	0.0	13	3.4877153719829
../data/erdos-renyi/800-0.618p.txt	633	626	0.2	162	30	0.0	13	3.3918664531012
../data/erdos-renyi/800-0.618p.txt	633	626	0.1	633	1	0.0	13	3.4215392303848
../data/erdos-renyi/800-0.618p.txt	633	626	0.1	633	10	0.0	13	3.3953290512034
../data/erdos-renyi/800-0.618p.txt	633	626	0.1	633	30	0.0	13	3.4013543697774
../data/erdos-renyi/1k-0.618p.txt	837	955	0.8	11	1	0.0	21	7.2405063291139
../data/erdos-renyi/1k-0.618p.txt	837	955	0.8	11	10	0.0	21	5.96110929953
../data/erdos-renyi/1k-0.618p.txt	837	955	0.8	11	30	0.0	21	5.1797783054741
../data/erdos-renyi/1k-0.618p.txt	837	955	0.2	169	1	0.0	21	5.6549391069012
../data/erdos-renyi/1k-0.618p.txt	837	955	0.2	169	10	0.0	21	5.317302673127
../data/erdos-renyi/1k-0.618p.txt	837	955	0.2	169	30	0.0	21	5.4691604188387
../data/erdos-renyi/1k-0.618p.txt	837	955	0.1	673	1	0.0	21	5.3201117318436
../data/erdos-renyi/1k-0.618p.txt	837	955	0.1	673	10	0.0	21	5.4863619872667
../data/erdos-renyi/1k-0.618p.txt	837	955	0.1	673	30	0.0	21	5.4700137071957
```