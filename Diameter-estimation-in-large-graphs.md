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
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/100-0.001p.txt|16|1|3|1|1.6666666666666667|0:00:00:00|1.4|0:00:00:00|2|0:00:00:00|1.1818181818181819|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/100-0.001p.txt|16|1|3|10|1.4|0:00:00:00|1.23|0:00:00:00|2|0:00:00:00|1.1818181818181819|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/100-0.001p.txt|16|1|3|30|1.3555555555555558|0:00:00:00.001|1.2116666666666667|0:00:00:00.001|2|0:00:00:00|1.1818181818181819|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/100-0.001p.txt|16|0.8|5|1|1.4|0:00:00:00|1.0|0:00:00:00|2|0:00:00:00|1.1818181818181819|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/100-0.001p.txt|16|0.8|5|10|1.4000000000000001|0:00:00:00|1.1732142857142858|0:00:00:00|2|0:00:00:00|1.1818181818181819|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/100-0.001p.txt|16|0.8|5|30|1.4533333333333331|0:00:00:00.002|1.2111111111111115|0:00:00:00.002|2|0:00:00:00|1.1818181818181819|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/100-0.001p.txt|16|0.2|16|1|1.375|0:00:00:00|1.2380952380952381|0:00:00:00|2|0:00:00:00|1.1818181818181819|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/100-0.001p.txt|16|0.2|16|10|1.375|0:00:00:00|1.2335930735930734|0:00:00:00.001|2|0:00:00:00|1.1818181818181819|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/100-0.001p.txt|16|0.2|16|30|1.375|0:00:00:00.003|1.2384415584415585|0:00:00:00.001|2|0:00:00:00|1.1818181818181819|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/100-0.001p.txt|16|0.1|16|1|1.375|0:00:00:00|1.2380952380952381|0:00:00:00|2|0:00:00:00|1.1818181818181819|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/100-0.001p.txt|16|0.1|16|10|1.375|0:00:00:00|1.2301298701298697|0:00:00:00|2|0:00:00:00|1.1818181818181819|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/100-0.001p.txt|16|0.1|16|30|1.375|0:00:00:00.001|1.234978354978355|0:00:00:00.001|2|0:00:00:00|1.1818181818181819|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/200-0.001p.txt|53|1|4|1|1.5|0:00:00:00|1.0|0:00:00:00|3|0:00:00:00|1.205128205128205|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/200-0.001p.txt|53|1|4|10|1.4|0:00:00:00|1.1677380952380951|0:00:00:00|3|0:00:00:00|1.205128205128205|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/200-0.001p.txt|53|1|4|30|1.3916666666666666|0:00:00:00|1.1916402116402116|0:00:00:00.002|3|0:00:00:00|1.205128205128205|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/200-0.001p.txt|53|0.8|7|1|1.2857142857142858|0:00:00:00|1.2307692307692308|0:00:00:00|3|0:00:00:00|1.205128205128205|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/200-0.001p.txt|53|0.8|7|10|1.2857142857142858|0:00:00:00|1.2107070707070708|0:00:00:00|3|0:00:00:00|1.205128205128205|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/200-0.001p.txt|53|0.8|7|30|1.3523809523809522|0:00:00:00.001|1.1620117845117843|0:00:00:00.001|3|0:00:00:00|1.205128205128205|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/200-0.001p.txt|53|0.2|53|1|1.320754716981132|0:00:00:00|1.2162162162162162|0:00:00:00|3|0:00:00:00|1.205128205128205|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/200-0.001p.txt|53|0.2|53|10|1.3207547169811318|0:00:00:00.001|1.233675274737279|0:00:00:00.001|3|0:00:00:00|1.205128205128205|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/200-0.001p.txt|53|0.2|53|30|1.3207547169811322|0:00:00:00.004|1.2323881621296549|0:00:00:00.003|3|0:00:00:00|1.205128205128205|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/200-0.001p.txt|53|0.1|53|1|1.320754716981132|0:00:00:00|1.24|0:00:00:00.001|3|0:00:00:00|1.205128205128205|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/200-0.001p.txt|53|0.1|53|10|1.3207547169811318|0:00:00:00.001|1.2223336992211196|0:00:00:00.001|3|0:00:00:00|1.205128205128205|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/200-0.001p.txt|53|0.1|53|30|1.3207547169811322|0:00:00:00.003|1.2246649389115143|0:00:00:00.004|3|0:00:00:00|1.205128205128205|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/500-0.001p.txt|326|1|6|1|1.8333333333333333|0:00:00:00|1.5|0:00:00:00|5|0:00:00:00|1.624401913875598|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/500-0.001p.txt|326|1|6|10|2.3166666666666664|0:00:00:00|1.7175174825174828|0:00:00:00|5|0:00:00:00|1.624401913875598|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/500-0.001p.txt|326|1|6|30|2.1944444444444446|0:00:00:00.002|1.6626297157659047|0:00:00:00.001|5|0:00:00:00|1.624401913875598|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/500-0.001p.txt|326|0.8|10|1|2.2|0:00:00:00|2.1666666666666665|0:00:00:00|5|0:00:00:00|1.624401913875598|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/500-0.001p.txt|326|0.8|10|10|1.9299999999999997|0:00:00:00|1.6803603642734077|0:00:00:00|5|0:00:00:00|1.624401913875598|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/500-0.001p.txt|326|0.8|10|30|2.15|0:00:00:00.002|1.7248160480017052|0:00:00:00.002|5|0:00:00:00|1.624401913875598|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/500-0.001p.txt|326|0.2|145|1|1.9793103448275862|0:00:00:00|1.703601108033241|0:00:00:00|5|0:00:00:00|1.624401913875598|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/500-0.001p.txt|326|0.2|145|10|2.049655172413793|0:00:00:00.005|1.7473678864024915|0:00:00:00.004|5|0:00:00:00|1.624401913875598|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/500-0.001p.txt|326|0.2|145|30|2.023218390804598|0:00:00:00.015|1.7668617034807175|0:00:00:00.015|5|0:00:00:00|1.624401913875598|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/500-0.001p.txt|326|0.1|326|1|2.049079754601227|0:00:00:00|1.7548076923076923|0:00:00:00|5|0:00:00:00.001|1.624401913875598|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/500-0.001p.txt|326|0.1|326|10|2.0484662576687116|0:00:00:00.01|1.7707256235092825|0:00:00:00.012|5|0:00:00:00|1.624401913875598|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/500-0.001p.txt|326|0.1|326|30|2.0483640081799597|0:00:00:00.034|1.7640154416278442|0:00:00:00.035|5|0:00:00:00|1.624401913875598|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/800-0.001p.txt|639|1|7|1|4.571428571428571|0:00:00:00|3.9036144578313254|0:00:00:00|13|0:00:00:00.002|3.572519083969466|0:00:00:00.001|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/800-0.001p.txt|639|1|7|10|5.857142857142858|0:00:00:00.001|4.066685965082817|0:00:00:00|13|0:00:00:00.001|3.572519083969466|0:00:00:00.002|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/800-0.001p.txt|639|1|7|30|6.1380952380952385|0:00:00:00.003|4.036734025584286|0:00:00:00.002|13|0:00:00:00.002|3.572519083969466|0:00:00:00.001|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/800-0.001p.txt|639|0.8|11|1|8.181818181818182|0:00:00:00|4.397260273972603|0:00:00:00|13|0:00:00:00.001|3.572519083969466|0:00:00:00.001|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/800-0.001p.txt|639|0.8|11|10|5.9|0:00:00:00.001|3.8137010178199704|0:00:00:00.001|13|0:00:00:00.001|3.572519083969466|0:00:00:00.001|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/800-0.001p.txt|639|0.8|11|30|5.587878787878789|0:00:00:00.006|4.12604536354914|0:00:00:00.005|13|0:00:00:00.001|3.572519083969466|0:00:00:00.001|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/800-0.001p.txt|639|0.2|162|1|5.925925925925926|0:00:00:00.002|4.29419113054341|0:00:00:00.002|13|0:00:00:00.001|3.572519083969466|0:00:00:00.001|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/800-0.001p.txt|639|0.2|162|10|5.650617283950618|0:00:00:00.023|4.318587701548683|0:00:00:00.02|13|0:00:00:00.001|3.572519083969466|0:00:00:00.001|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/800-0.001p.txt|639|0.2|162|30|5.748148148148147|0:00:00:00.072|4.339359207484471|0:00:00:00.062|13|0:00:00:00.001|3.572519083969466|0:00:00:00.001|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/800-0.001p.txt|639|0.1|639|1|5.763693270735525|0:00:00:00.009|4.303911589355824|0:00:00:00.008|13|0:00:00:00.002|3.572519083969466|0:00:00:00.001|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/800-0.001p.txt|639|0.1|639|10|5.7643192488262915|0:00:00:00.094|4.30542893308738|0:00:00:00.081|13|0:00:00:00.001|3.572519083969466|0:00:00:00.001|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/800-0.001p.txt|639|0.1|639|30|5.761971830985915|0:00:00:00.283|4.298640365353662|0:00:00:00.241|13|0:00:00:00.001|3.572519083969466|0:00:00:00.001|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/1k-0.001p.txt|842|1|7|1|6.0|0:00:00:00|3.9885057471264367|0:00:00:00|13|0:00:00:00.003|3.7064781599493566|0:00:00:00.002|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/1k-0.001p.txt|842|1|7|10|6.342857142857143|0:00:00:00.001|4.214326409868579|0:00:00:00.003|13|0:00:00:00.002|3.7064781599493566|0:00:00:00.002|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/1k-0.001p.txt|842|1|7|30|6.995238095238095|0:00:00:00.005|4.251089839030106|0:00:00:00.004|13|0:00:00:00.003|3.7064781599493566|0:00:00:00.002|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/1k-0.001p.txt|842|0.8|11|1|8.363636363636363|0:00:00:00|3.5901639344262297|0:00:00:00|13|0:00:00:00.003|3.7064781599493566|0:00:00:00.002|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/1k-0.001p.txt|842|0.8|11|10|6.745454545454545|0:00:00:00.002|4.283913667494976|0:00:00:00.003|13|0:00:00:00.002|3.7064781599493566|0:00:00:00.002|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/1k-0.001p.txt|842|0.8|11|30|6.636363636363637|0:00:00:00.007|4.240780774493592|0:00:00:00.007|13|0:00:00:00.002|3.7064781599493566|0:00:00:00.003|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/1k-0.001p.txt|842|0.2|169|1|6.396449704142012|0:00:00:00.002|4.2998814697747925|0:00:00:00.003|13|0:00:00:00.002|3.7064781599493566|0:00:00:00.002|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/1k-0.001p.txt|842|0.2|169|10|6.673964497041419|0:00:00:00.03|4.259172094715248|0:00:00:00.027|13|0:00:00:00.002|3.7064781599493566|0:00:00:00.002|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/1k-0.001p.txt|842|0.2|169|30|6.712228796844182|0:00:00:00.088|4.254207907394014|0:00:00:00.078|13|0:00:00:00.002|3.7064781599493566|0:00:00:00.003|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/1k-0.001p.txt|842|0.1|674|1|6.666172106824926|0:00:00:00.011|4.324318787133784|0:00:00:00.011|13|0:00:00:00.002|3.7064781599493566|0:00:00:00.003|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/1k-0.001p.txt|842|0.1|674|10|6.707418397626112|0:00:00:00.116|4.2501921284882975|0:00:00:00.111|13|0:00:00:00.003|3.7064781599493566|0:00:00:00.002|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/1k-0.001p.txt|842|0.1|674|30|6.683481701285856|0:00:00:00.351|4.268335428548026|0:00:00:00.315|13|0:00:00:00.003|3.7064781599493566|0:00:00:00.002|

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