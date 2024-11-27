# The proposed algorithm

<p align="center">
<img src="https://github.com/massimo-nocentini/PNRRCN4-UrbanMobility/blob/master/images/PNRRCN4FruitTestCase-testExportCompiledMethods-pdf.svg">
</p>

## A sketch in Smalltalk

On one hand, the sampling of vertices can be computed by the compiled method

<p align="center">
<img src="https://github.com/massimo-nocentini/PNRRCN4-UrbanMobility/blob/master/images/PNRRCN4FruitTestCase-testExportCompiledMethods-sampling.svg">
</p>

that depends on

<p align="center">
<img src="https://github.com/massimo-nocentini/PNRRCN4-UrbanMobility/blob/master/images/PNRRCN4FruitTestCase-testExportCompiledMethods-bfs-back.svg">
</p>
which is an abstraction over the core BFS implementation:

<p align="center">
<img src="https://github.com/massimo-nocentini/PNRRCN4-UrbanMobility/blob/master/images/PNRRCN4FruitTestCase-testExportCompiledMethods-bfs-gen.svg">
</p>


On the other hand, the diameter can be approximated using the method

<p align="center">
<img src="https://github.com/massimo-nocentini/PNRRCN4-UrbanMobility/blob/master/images/PNRRCN4FruitTestCase-testExportCompiledMethods-diameter.svg">
</p>

that depends on

<p align="center">
<img src="https://github.com/massimo-nocentini/PNRRCN4-UrbanMobility/blob/master/images/PNRRCN4FruitTestCase-testExportCompiledMethods-bfs.svg">
</p>

in parallel to its companion backward method.


|filename|vertices|epsilon|sample size|repetitions|estim diameter|elapsed time|estim avg distance|elapsed time|true diameter|elapsed time|true avg distance|elapsed time|
|---|---|---|---|---|---|---|---|---|---|---|---|---|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/1k-0.001p.txt|842|1|7|1|6.285714285714286|0:00:00:00|4.4772727272727275|0:00:00:00|13|0:00:00:00.004|3.7064781599493566|0:00:00:00.002|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/1k-0.001p.txt|842|1|7|10|6.271428571428571|0:00:00:00.001|4.061137237843513|0:00:00:00.001|13|0:00:00:00.003|3.7064781599493566|0:00:00:00.002|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/1k-0.001p.txt|842|1|7|30|6.928571428571428|0:00:00:00.005|3.9553709184784878|0:00:00:00.003|13|0:00:00:00.003|3.7064781599493566|0:00:00:00.002|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/1k-0.001p.txt|842|0.8|11|1|7.454545454545454|0:00:00:00|4.180952380952381|0:00:00:00|13|0:00:00:00.002|3.7064781599493566|0:00:00:00.003|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/1k-0.001p.txt|842|0.8|11|10|6.827272727272728|0:00:00:00.001|4.001847950383183|0:00:00:00.001|13|0:00:00:00.003|3.7064781599493566|0:00:00:00.002|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/1k-0.001p.txt|842|0.8|11|30|6.636363636363635|0:00:00:00.006|4.149070337369451|0:00:00:00.006|13|0:00:00:00.002|3.7064781599493566|0:00:00:00.002|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/1k-0.001p.txt|842|0.2|169|1|6.372781065088757|0:00:00:00.003|4.122775800711744|0:00:00:00.002|13|0:00:00:00.002|3.7064781599493566|0:00:00:00.003|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/1k-0.001p.txt|842|0.2|169|10|6.88579881656805|0:00:00:00.028|4.294466711702997|0:00:00:00.025|13|0:00:00:00.002|3.7064781599493566|0:00:00:00.003|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/1k-0.001p.txt|842|0.2|169|30|6.636489151873767|0:00:00:00.08|4.2662933545112915|0:00:00:00.075|13|0:00:00:00.002|3.7064781599493566|0:00:00:00.003|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/1k-0.001p.txt|842|0.1|674|1|6.6335311572700295|0:00:00:00.01|4.265105336327665|0:00:00:00.011|13|0:00:00:00.003|3.7064781599493566|0:00:00:00.002|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/1k-0.001p.txt|842|0.1|674|10|6.716913946587536|0:00:00:00.106|4.258931776246479|0:00:00:00.095|13|0:00:00:00.002|3.7064781599493566|0:00:00:00.002|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/1k-0.001p.txt|842|0.1|674|30|6.697725024727991|0:00:00:00.312|4.267028999521485|0:00:00:00.289|13|0:00:00:00.002|3.7064781599493566|0:00:00:00.003|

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

## $p = 0.1$


```
../data/erdos-renyi/100-0.1p.txt        100     1011    0.8     8       1       0.0     4       2.45125
../data/erdos-renyi/100-0.1p.txt        100     1011    0.8     8       10      0.0     4       2.344125
../data/erdos-renyi/100-0.1p.txt        100     1011    0.8     8       30      0.0     4       2.3160833333333
../data/erdos-renyi/100-0.1p.txt        100     1011    0.2     100     1       0.0     4       2.3174
../data/erdos-renyi/100-0.1p.txt        100     1011    0.2     100     10      0.0     4       2.3174
../data/erdos-renyi/100-0.1p.txt        100     1011    0.2     100     30      0.0     4       2.3174
../data/erdos-renyi/100-0.1p.txt        100     1011    0.1     100     1       0.0     4       2.3174
../data/erdos-renyi/100-0.1p.txt        100     1011    0.1     100     10      0.0     4       2.3174
../data/erdos-renyi/100-0.1p.txt        100     1011    0.1     100     30      0.0     4       2.3174
../data/erdos-renyi/200-0.1p.txt        200     3960    0.8     9       1       1.0     3       2.05
../data/erdos-renyi/200-0.1p.txt        200     3960    0.8     9       10      5.0     3       2.0522222222222
../data/erdos-renyi/200-0.1p.txt        200     3960    0.8     9       30      6.0     3       2.0565740740741
../data/erdos-renyi/200-0.1p.txt        200     3960    0.2     133     1       1.0     3       2.0633834586466
../data/erdos-renyi/200-0.1p.txt        200     3960    0.2     133     10      1.0     3       2.0544210526316
../data/erdos-renyi/200-0.1p.txt        200     3960    0.2     133     30      0.0     3       2.0538596491228
../data/erdos-renyi/200-0.1p.txt        200     3960    0.1     200     1       0.0     3       2.05355
../data/erdos-renyi/200-0.1p.txt        200     3960    0.1     200     10      0.0     3       2.05355
../data/erdos-renyi/200-0.1p.txt        200     3960    0.1     200     30      0.0     3       2.05355
../data/erdos-renyi/500-0.1p.txt        500     24794   0.8     10      1       46.0    3       1.9144
../data/erdos-renyi/500-0.1p.txt        500     24794   0.8     10      10      230.0   3       1.92128
../data/erdos-renyi/500-0.1p.txt        500     24794   0.8     10      30      456.0   3       1.9221333333333
../data/erdos-renyi/500-0.1p.txt        500     24794   0.2     156     1       197.0   3       1.9220769230769
../data/erdos-renyi/500-0.1p.txt        500     24794   0.2     156     10      377.0   3       1.9236525641026
../data/erdos-renyi/500-0.1p.txt        500     24794   0.2     156     30      5.0     3       1.9225858974359
../data/erdos-renyi/500-0.1p.txt        500     24794   0.1     500     1       0.0     3       1.922652
../data/erdos-renyi/500-0.1p.txt        500     24794   0.1     500     10      0.0     3       1.922652
../data/erdos-renyi/500-0.1p.txt        500     24794   0.1     500     30      1.0     3       1.922652
```

## $p = 0.01$


```
../data/erdos-renyi/100-0.01p.txt       84      97      0.8     7       1       0.0     18      7.9656862745098
../data/erdos-renyi/100-0.01p.txt       84      97      0.8     7       10      0.0     18      7.1743433095336
../data/erdos-renyi/100-0.01p.txt       84      97      0.8     7       30      0.0     18      7.3081653144026
../data/erdos-renyi/100-0.01p.txt       84      97      0.2     84      1       0.0     18      7.3699864803966
../data/erdos-renyi/100-0.01p.txt       84      97      0.2     84      10      0.0     18      7.3699864803966
../data/erdos-renyi/100-0.01p.txt       84      97      0.2     84      30      0.0     18      7.3699864803966
../data/erdos-renyi/100-0.01p.txt       84      97      0.1     84      1       0.0     18      7.3699864803966
../data/erdos-renyi/100-0.01p.txt       84      97      0.1     84      10      0.0     18      7.3699864803966
../data/erdos-renyi/100-0.01p.txt       84      97      0.1     84      30      0.0     18      7.3699864803966
../data/erdos-renyi/200-0.01p.txt       199     424     0.8     9       1       0.0     16      9.1980392156863
../data/erdos-renyi/200-0.01p.txt       199     424     0.8     9       10      1.0     16      8.786583728608
../data/erdos-renyi/200-0.01p.txt       199     424     0.8     9       30      0.0     16      9.1811195978457
../data/erdos-renyi/200-0.01p.txt       199     424     0.2     133     1       0.0     16      9.1468781759533
../data/erdos-renyi/200-0.01p.txt       199     424     0.2     133     10      0.0     16      9.0678977493011
../data/erdos-renyi/200-0.01p.txt       199     424     0.2     133     30      0.0     16      9.075230022523
../data/erdos-renyi/200-0.01p.txt       199     424     0.1     199     1       0.0     16      9.0787492249092
../data/erdos-renyi/200-0.01p.txt       199     424     0.1     199     10      0.0     16      9.0787492249092
../data/erdos-renyi/200-0.01p.txt       199     424     0.1     199     30      0.0     16      9.0787492249092
../data/erdos-renyi/500-0.01p.txt       500     2523    0.8     10      1       0.0     9       5.270101010101
../data/erdos-renyi/500-0.01p.txt       500     2523    0.8     10      10      2.0     9       5.0170101010101
../data/erdos-renyi/500-0.01p.txt       500     2523    0.8     10      30      3.0     9       4.9892943628706
../data/erdos-renyi/500-0.01p.txt       500     2523    0.2     156     1       1.0     9       5.010489374652
../data/erdos-renyi/500-0.01p.txt       500     2523    0.2     156     10      3.0     9       5.0379510814883
../data/erdos-renyi/500-0.01p.txt       500     2523    0.2     156     30      0.0     9       5.0006043588569
../data/erdos-renyi/500-0.01p.txt       500     2523    0.1     500     1       0.0     9       5.0113735995119
../data/erdos-renyi/500-0.01p.txt       500     2523    0.1     500     10      0.0     9       5.0113735995119
../data/erdos-renyi/500-0.01p.txt       500     2523    0.1     500     30      1.0     9       5.0113735995119
../data/erdos-renyi/800-0.01p.txt       800     6379    0.8     11      1       3.0     6       3.8761363636364
../data/erdos-renyi/800-0.01p.txt       800     6379    0.8     11      10      13.0    6       3.7515227272727
../data/erdos-renyi/800-0.01p.txt       800     6379    0.8     11      30      32.0    6       3.7840037878788
../data/erdos-renyi/800-0.01p.txt       800     6379    0.2     168     1       13.0    6       3.7961235119048
../data/erdos-renyi/800-0.01p.txt       800     6379    0.2     168     10      44.0    6       3.7925863095238
../data/erdos-renyi/800-0.01p.txt       800     6379    0.2     168     30      5.0     6       3.7856029265873
../data/erdos-renyi/800-0.01p.txt       800     6379    0.1     669     1       0.0     6       3.7809529147982
../data/erdos-renyi/800-0.01p.txt       800     6379    0.1     669     10      0.0     6       3.7787511210762
../data/erdos-renyi/800-0.01p.txt       800     6379    0.1     669     30      1.0     6       3.7803208769307
../data/erdos-renyi/1k-0.01p.txt        1000    10016   0.8     11      1       7.0     6       3.7704545454545
../data/erdos-renyi/1k-0.01p.txt        1000    10016   0.8     11      10      36.0    6       3.7140363636364
../data/erdos-renyi/1k-0.01p.txt        1000    10016   0.8     11      30      88.0    6       3.7152333333333
../data/erdos-renyi/1k-0.01p.txt        1000    10016   0.2     173     1       37.0    6       3.7528959537572
../data/erdos-renyi/1k-0.01p.txt        1000    10016   0.2     173     10      158.0   6       3.7527242774566
../data/erdos-renyi/1k-0.01p.txt        1000    10016   0.2     173     30      31.0    6       3.7492541425819
../data/erdos-renyi/1k-0.01p.txt        1000    10016   0.1     691     1       1.0     6       3.7519261939219
../data/erdos-renyi/1k-0.01p.txt        1000    10016   0.1     691     10      0.0     6       3.7486538350217
../data/erdos-renyi/1k-0.01p.txt        1000    10016   0.1     691     30      1.0     6       3.7425085383502
```

## $p = 0.001$

```
../data/erdos-renyi/100-0.001p.txt      16      9       0.8     5       1       0.0     2       1.2857142857143
../data/erdos-renyi/100-0.001p.txt      16      9       0.8     5       10      0.0     2       1.264880952381
../data/erdos-renyi/100-0.001p.txt      16      9       0.8     5       30      0.0     2       1.2785052910053
../data/erdos-renyi/100-0.001p.txt      16      9       0.2     16      1       0.0     2       1.2727272727273
../data/erdos-renyi/100-0.001p.txt      16      9       0.2     16      10      0.0     2       1.2727272727273
../data/erdos-renyi/100-0.001p.txt      16      9       0.2     16      30      0.0     2       1.2727272727273
../data/erdos-renyi/100-0.001p.txt      16      9       0.1     16      1       0.0     2       1.2727272727273
../data/erdos-renyi/100-0.001p.txt      16      9       0.1     16      10      0.0     2       1.2727272727273
../data/erdos-renyi/100-0.001p.txt      16      9       0.1     16      30      0.0     2       1.2727272727273
../data/erdos-renyi/200-0.001p.txt      53      32      0.8     7       1       0.0     3       1.125
../data/erdos-renyi/200-0.001p.txt      53      32      0.8     7       10      0.0     3       1.2508508158508
../data/erdos-renyi/200-0.001p.txt      53      32      0.8     7       30      0.0     3       1.2382938357938
../data/erdos-renyi/200-0.001p.txt      53      32      0.2     53      1       0.0     3       1.2727272727273
../data/erdos-renyi/200-0.001p.txt      53      32      0.2     53      10      0.0     3       1.2727272727273
../data/erdos-renyi/200-0.001p.txt      53      32      0.2     53      30      0.0     3       1.2727272727273
../data/erdos-renyi/200-0.001p.txt      53      32      0.1     53      1       0.0     3       1.2727272727273
../data/erdos-renyi/200-0.001p.txt      53      32      0.1     53      10      0.0     3       1.2727272727273
../data/erdos-renyi/200-0.001p.txt      53      32      0.1     53      30      0.0     3       1.2727272727273
../data/erdos-renyi/500-0.001p.txt      326     249     0.8     10      1       0.0     5       1.8571428571429
../data/erdos-renyi/500-0.001p.txt      326     249     0.8     10      10      0.0     5       1.604455026455
../data/erdos-renyi/500-0.001p.txt      326     249     0.8     10      30      0.0     5       1.8613216618553
../data/erdos-renyi/500-0.001p.txt      326     249     0.2     145     1       0.0     5       1.9549356223176
../data/erdos-renyi/500-0.001p.txt      326     249     0.2     145     10      0.0     5       1.9121753745849
../data/erdos-renyi/500-0.001p.txt      326     249     0.2     145     30      0.0     5       1.8978857417742
../data/erdos-renyi/500-0.001p.txt      326     249     0.1     326     1       0.0     5       1.9215481171548
../data/erdos-renyi/500-0.001p.txt      326     249     0.1     326     10      0.0     5       1.9215481171548
../data/erdos-renyi/500-0.001p.txt      326     249     0.1     326     30      0.0     5       1.9215481171548
../data/erdos-renyi/800-0.001p.txt      639     653     0.8     11      1       0.0     13      4.9132947976879
../data/erdos-renyi/800-0.001p.txt      639     653     0.8     11      10      0.0     13      4.6332399318161
../data/erdos-renyi/800-0.001p.txt      639     653     0.8     11      30      0.0     13      4.6109645436399
../data/erdos-renyi/800-0.001p.txt      639     653     0.2     162     1       0.0     13      5.020030816641
../data/erdos-renyi/800-0.001p.txt      639     653     0.2     162     10      0.0     13      4.9282570846196
../data/erdos-renyi/800-0.001p.txt      639     653     0.2     162     30      0.0     13      4.9499429309315
../data/erdos-renyi/800-0.001p.txt      639     653     0.1     639     1       0.0     13      4.9125409165303
../data/erdos-renyi/800-0.001p.txt      639     653     0.1     639     10      0.0     13      4.9125409165303
../data/erdos-renyi/800-0.001p.txt      639     653     0.1     639     30      0.0     13      4.9125409165303
../data/erdos-renyi/1k-0.001p.txt       842     950     0.8     11      1       0.0     13      5.0
../data/erdos-renyi/1k-0.001p.txt       842     950     0.8     11      10      0.0     13      4.6569332340045
../data/erdos-renyi/1k-0.001p.txt       842     950     0.8     11      30      0.0     13      4.8670567210879
../data/erdos-renyi/1k-0.001p.txt       842     950     0.2     169     1       0.0     13      4.6744186046512
../data/erdos-renyi/1k-0.001p.txt       842     950     0.2     169     10      0.0     13      4.8222268430704
../data/erdos-renyi/1k-0.001p.txt       842     950     0.2     169     30      0.0     13      4.7803271313
../data/erdos-renyi/1k-0.001p.txt       842     950     0.1     674     1       0.0     13      4.789465244929
../data/erdos-renyi/1k-0.001p.txt       842     950     0.1     674     10      0.0     13      4.8014512965395
../data/erdos-renyi/1k-0.001p.txt       842     950     0.1     674     30      0.0     13      4.7968120964175
```