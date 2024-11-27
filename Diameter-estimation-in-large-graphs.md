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

in parallel to its companion backward method. The current implementation yields the following tables, the former for $p = 0.01$:


|filename|vertices|epsilon|sample size|repetitions|estim diameter|elapsed time|estim avg distance|elapsed time|true diameter|elapsed time|true avg distance|elapsed time|
|---|---|---|---|---|---|---|---|---|---|---|---|---|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/100-0.01p.txt|84|1|5|1|14.6|0:00:00:00|6.6231884057971016|0:00:00:00|18|0:00:00:00|5.678270042194093|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/100-0.01p.txt|84|1|5|10|10.739999999999998|0:00:00:00.001|6.357636131771548|0:00:00:00|18|0:00:00:00|5.678270042194093|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/100-0.01p.txt|84|1|5|30|10.593333333333334|0:00:00:00.002|6.081090640134394|0:00:00:00.002|18|0:00:00:00|5.678270042194093|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/100-0.01p.txt|84|0.8|7|1|10.714285714285714|0:00:00:00|6.021621621621621|0:00:00:00|18|0:00:00:00|5.678270042194093|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/100-0.01p.txt|84|0.8|7|10|10.7|0:00:00:00|6.034904253119659|0:00:00:00.001|18|0:00:00:00|5.678270042194093|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/100-0.01p.txt|84|0.8|7|30|11.552380952380956|0:00:00:00.002|6.170293277224448|0:00:00:00.002|18|0:00:00:00|5.678270042194093|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/100-0.01p.txt|84|0.2|84|1|11.392857142857142|0:00:00:00|6.4109947643979055|0:00:00:00.001|18|0:00:00:00|5.678270042194093|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/100-0.01p.txt|84|0.2|84|10|11.492857142857142|0:00:00:00.003|6.308983295355479|0:00:00:00.005|18|0:00:00:00|5.678270042194093|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/100-0.01p.txt|84|0.2|84|30|11.453968253968254|0:00:00:00.008|6.302655503059045|0:00:00:00.015|18|0:00:00:00|5.678270042194093|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/100-0.01p.txt|84|0.1|84|1|11.511904761904763|0:00:00:00|6.439792835563228|0:00:00:00|18|0:00:00:00|5.678270042194093|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/100-0.01p.txt|84|0.1|84|10|11.460714285714285|0:00:00:00.003|6.360196261408796|0:00:00:00.005|18|0:00:00:00|5.678270042194093|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/100-0.01p.txt|84|0.1|84|30|11.450793650793653|0:00:00:00.008|6.222691223129376|0:00:00:00.015|18|0:00:00:00|5.678270042194093|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/200-0.01p.txt|199|1|6|1|14.333333333333334|0:00:00:00.001|6.5857002938295786|0:00:00:00.001|16|0:00:00:00.02|6.480171383021124|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/200-0.01p.txt|199|1|6|10|14.55|0:00:00:00.009|6.343853757017193|0:00:00:00.013|16|0:00:00:00.014|6.480171383021124|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/200-0.01p.txt|199|1|6|30|14.755555555555553|0:00:00:00.025|6.446146311010799|0:00:00:00.029|16|0:00:00:00.005|6.480171383021124|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/200-0.01p.txt|199|0.8|9|1|13.555555555555555|0:00:00:00.003|6.670588235294118|0:00:00:00.002|16|0:00:00:00.024|6.480171383021124|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/200-0.01p.txt|199|0.8|9|10|14.277777777777775|0:00:00:00.015|6.338862325743269|0:00:00:00.02|16|0:00:00:00.015|6.480171383021124|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/200-0.01p.txt|199|0.8|9|30|14.781481481481482|0:00:00:00.041|6.43080155935034|0:00:00:00.037|16|0:00:00:00.005|6.480171383021124|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/200-0.01p.txt|199|0.2|133|1|14.789473684210526|0:00:00:00.027|6.3445942958213575|0:00:00:00.022|16|0:00:00:00.01|6.480171383021124|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/200-0.01p.txt|199|0.2|133|10|14.794736842105266|0:00:00:00.079|6.528843153555608|0:00:00:00.078|16|0:00:00:00|6.480171383021124|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/200-0.01p.txt|199|0.2|133|30|14.755388471177945|0:00:00:00.183|6.471306772413572|0:00:00:00.195|16|0:00:00:00|6.480171383021124|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/200-0.01p.txt|199|0.1|199|1|14.78894472361809|0:00:00:00.034|6.5217288546190435|0:00:00:00.021|16|0:00:00:00.008|6.480171383021124|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/200-0.01p.txt|199|0.1|199|10|14.735175879396985|0:00:00:00.105|6.443017977899059|0:00:00:00.108|16|0:00:00:00|6.480171383021124|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/200-0.01p.txt|199|0.1|199|30|14.749916247906198|0:00:00:00.228|6.46020042228464|0:00:00:00.294|16|0:00:00:00|6.480171383021124|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/500-0.01p.txt|500|1|7|1|7.857142857142857|0:00:00:00.013|4.13044733044733|0:00:00:00.015|9|0:00:00:00.51|4.004337098655784|0:00:00:00.003|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/500-0.01p.txt|500|1|7|10|7.799999999999999|0:00:00:00.115|3.9908802308802307|0:00:00:00.134|9|0:00:00:00.429|4.004337098655784|0:00:00:00.003|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/500-0.01p.txt|500|1|7|30|7.785714285714286|0:00:00:00.271|4.012256641650756|0:00:00:00.3|9|0:00:00:00.304|4.004337098655784|0:00:00:00.003|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/500-0.01p.txt|500|0.8|10|1|7.8|0:00:00:00.019|4.135353535353535|0:00:00:00.022|9|0:00:00:00.5|4.004337098655784|0:00:00:00.003|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/500-0.01p.txt|500|0.8|10|10|7.85|0:00:00:00.142|4.021656565656565|0:00:00:00.178|9|0:00:00:00.395|4.004337098655784|0:00:00:00.003|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/500-0.01p.txt|500|0.8|10|30|7.756666666666667|0:00:00:00.342|4.011663337746958|0:00:00:00.919|9|0:00:00:00.246|4.004337098655784|0:00:00:00.003|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/500-0.01p.txt|500|0.2|156|1|7.814102564102564|0:00:00:00.229|3.9996373996373995|0:00:00:00.252|9|0:00:00:00.33|4.004337098655784|0:00:00:00.003|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/500-0.01p.txt|500|0.2|156|10|7.796794871794873|0:00:00:00.778|4.0018167714398025|0:00:00:00.569|9|0:00:00:00.016|4.004337098655784|0:00:00:00.003|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/500-0.01p.txt|500|0.2|156|30|7.811965811965811|0:00:00:01.148|4.003077767976573|0:00:00:00.919|9|0:00:00:00|4.004337098655784|0:00:00:00.003|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/500-0.01p.txt|500|0.1|500|1|7.8|0:00:00:00.632|4.010573609208778|0:00:00:00.317|9|0:00:00:00.176|4.004337098655784|0:00:00:00.003|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/500-0.01p.txt|500|0.1|500|10|7.8058|0:00:00:01.721|4.003691685686492|0:00:00:00.929|9|0:00:00:00|4.004337098655784|0:00:00:00.004|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/500-0.01p.txt|500|0.1|500|30|7.807733333333335|0:00:00:02.125|4.0053323478878164|0:00:00:02.741|9|0:00:00:00|4.004337098655784|0:00:00:00.003|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/800-0.01p.txt|800|1|7|1|5.428571428571429|0:00:00:00.069|3.450892857142857|0:00:00:00.07|6|0:00:00:03.833|3.456653629536921|0:00:00:00.006|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/800-0.01p.txt|800|1|7|10|5.485714285714285|0:00:00:00.573|3.414410714285714|0:00:00:00.627|6|0:00:00:03.375|3.456653629536921|0:00:00:00.006|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/800-0.01p.txt|800|1|7|30|5.457142857142857|0:00:00:01.536|3.434916666666667|0:00:00:01.511|6|0:00:00:02.566|3.456653629536921|0:00:00:00.006|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/800-0.01p.txt|800|0.8|11|1|5.2727272727272725|0:00:00:00.109|3.529659090909091|0:00:00:00.108|6|0:00:00:03.782|3.456653629536921|0:00:00:00.006|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/800-0.01p.txt|800|0.8|11|10|5.436363636363636|0:00:00:00.893|3.433613636363637|0:00:00:01.484|6|0:00:00:03.254|3.456653629536921|0:00:00:00.008|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/800-0.01p.txt|800|0.8|11|30|5.47878787878788|0:00:00:02.445|3.4558257575757585|0:00:00:02.272|6|0:00:00:02.248|3.456653629536921|0:00:00:00.007|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/800-0.01p.txt|800|0.2|168|1|5.398809523809524|0:00:00:01.455|3.4681026785714284|0:00:00:01.394|6|0:00:00:02.853|3.456653629536921|0:00:00:00.007|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/800-0.01p.txt|800|0.2|168|10|5.4851190476190474|0:00:00:06.568|3.4577313988095235|0:00:00:02.718|6|0:00:00:00.321|3.456653629536921|0:00:00:00.007|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/800-0.01p.txt|800|0.2|168|30|5.490674603174602|0:00:00:07.905|3.4594707341269837|0:00:00:03.172|6|0:00:00:00.016|3.456653629536921|0:00:00:00.008|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/800-0.01p.txt|800|0.1|669|1|5.473841554559043|0:00:00:04.989|3.4571917040358744|0:00:00:02.431|6|0:00:00:01.26|3.456653629536921|0:00:00:00.007|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/800-0.01p.txt|800|0.1|669|10|5.485052316890883|0:00:00:08.959|3.4544525411061278|0:00:00:03.313|6|0:00:00:00|3.456653629536921|0:00:00:00.007|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/800-0.01p.txt|800|0.1|669|30|5.481963129048332|0:00:00:12.359|3.457095914299951|0:00:00:05.555|6|0:00:00:00|3.456653629536921|0:00:00:00.007|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/1k-0.01p.txt|1000|1|7|1|5.285714285714286|0:00:00:00.17|3.2645714285714287|0:00:00:00.181|6|0:00:00:12.388|3.256462|0:00:00:00.017|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/1k-0.01p.txt|1000|1|7|10|5.214285714285715|0:00:00:01.474|3.252757142857143|0:00:00:02.177|6|0:00:00:11.119|3.256462|0:00:00:00.017|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/1k-0.01p.txt|1000|1|7|30|5.261904761904761|0:00:00:03.516|3.258952380952381|0:00:00:04.228|6|0:00:00:09.337|3.256462|0:00:00:00.018|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/1k-0.01p.txt|1000|0.8|11|1|5.454545454545454|0:00:00:00.231|3.2117272727272725|0:00:00:00.276|6|0:00:00:13.14|3.256462|0:00:00:00.018|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/1k-0.01p.txt|1000|0.8|11|10|5.272727272727272|0:00:00:01.96|3.2533454545454545|0:00:00:02.415|6|0:00:00:10.826|3.256462|0:00:00:00.017|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/1k-0.01p.txt|1000|0.8|11|30|5.233333333333334|0:00:00:05.192|3.271736363636364|0:00:00:05.678|6|0:00:00:07.989|3.256462|0:00:00:00.017|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/1k-0.01p.txt|1000|0.2|173|1|5.22543352601156|0:00:00:03.828|3.2517687861271676|0:00:00:03.728|6|0:00:00:09.701|3.256462|0:00:00:00.018|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/1k-0.01p.txt|1000|0.2|173|10|5.216184971098266|0:00:00:16.063|3.2547317919075147|0:00:00:08.367|6|0:00:00:01.405|3.256462|0:00:00:00.017|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/1k-0.01p.txt|1000|0.2|173|30|5.21907514450867|0:00:00:21.677|3.251685741811175|0:00:00:05.929|6|0:00:00:00|3.256462|0:00:00:00.018|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/1k-0.01p.txt|1000|0.1|691|1|5.243125904486252|0:00:00:11.199|3.2614732272069467|0:00:00:08.453|6|0:00:00:04.764|3.256462|0:00:00:00.017|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/1k-0.01p.txt|1000|0.1|691|10|5.207235890014472|0:00:00:23.037|3.254271201157743|0:00:00:06.07|6|0:00:00:00|3.256462|0:00:00:00.017|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/1k-0.01p.txt|1000|0.1|691|30|5.216787264833576|0:00:00:29.814|3.2563057404727456|0:00:00:07.588|6|0:00:00:00|3.256462|0:00:00:00.017|

computed in 0:00:06:10.133, and the latter for $p = 0.001$:

|filename|vertices|epsilon|sample size|repetitions|estim diameter|elapsed time|estim avg distance|elapsed time|true diameter|elapsed time|true avg distance|elapsed time|
|---|---|---|---|---|---|---|---|---|---|---|---|---|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/100-0.001p.txt|16|1|3|1|1.0|0:00:00:00|1.25|0:00:00:00.003|2|0:00:00:00|1.1818181818181819|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/100-0.001p.txt|16|1|3|10|1.4666666666666666|0:00:00:00.001|1.105|0:00:00:00.001|2|0:00:00:00|1.1818181818181819|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/100-0.001p.txt|16|1|3|30|1.3555555555555558|0:00:00:00.001|1.2549999999999997|0:00:00:00.001|2|0:00:00:00|1.1818181818181819|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/100-0.001p.txt|16|0.8|5|1|1.2|0:00:00:00|1.1666666666666667|0:00:00:00|2|0:00:00:00|1.1818181818181819|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/100-0.001p.txt|16|0.8|5|10|1.44|0:00:00:00|1.303373015873016|0:00:00:00|2|0:00:00:00|1.1818181818181819|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/100-0.001p.txt|16|0.8|5|30|1.4533333333333331|0:00:00:00.001|1.2191798941798941|0:00:00:00.001|2|0:00:00:00|1.1818181818181819|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/100-0.001p.txt|16|0.2|16|1|1.375|0:00:00:00|1.3333333333333333|0:00:00:00|2|0:00:00:00|1.1818181818181819|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/100-0.001p.txt|16|0.2|16|10|1.375|0:00:00:00|1.2540039162464791|0:00:00:00|2|0:00:00:00|1.1818181818181819|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/100-0.001p.txt|16|0.2|16|30|1.375|0:00:00:00.001|1.272226325077584|0:00:00:00.001|2|0:00:00:00|1.1818181818181819|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/100-0.001p.txt|16|0.1|16|1|1.375|0:00:00:00|1.2380952380952381|0:00:00:00|2|0:00:00:00|1.1818181818181819|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/100-0.001p.txt|16|0.1|16|10|1.375|0:00:00:00|1.2559663982089613|0:00:00:00|2|0:00:00:00|1.1818181818181819|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/100-0.001p.txt|16|0.1|16|30|1.375|0:00:00:00.001|1.266235836994037|0:00:00:00.001|2|0:00:00:00|1.1818181818181819|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/200-0.001p.txt|53|1|4|1|1.25|0:00:00:00|1.0|0:00:00:00|3|0:00:00:00|1.205128205128205|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/200-0.001p.txt|53|1|4|10|1.475|0:00:00:00|1.1966666666666668|0:00:00:00|3|0:00:00:00|1.205128205128205|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/200-0.001p.txt|53|1|4|30|1.3333333333333333|0:00:00:00|1.1461904761904762|0:00:00:00|3|0:00:00:00|1.205128205128205|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/200-0.001p.txt|53|0.8|7|1|1.4285714285714286|0:00:00:00|1.2222222222222223|0:00:00:00|3|0:00:00:00|1.205128205128205|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/200-0.001p.txt|53|0.8|7|10|1.2714285714285716|0:00:00:00|1.278152403152403|0:00:00:00|3|0:00:00:00|1.205128205128205|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/200-0.001p.txt|53|0.8|7|30|1.3428571428571432|0:00:00:00|1.2624698912198913|0:00:00:00.001|3|0:00:00:00|1.205128205128205|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/200-0.001p.txt|53|0.2|53|1|1.320754716981132|0:00:00:00|1.2738095238095237|0:00:00:00|3|0:00:00:00|1.205128205128205|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/200-0.001p.txt|53|0.2|53|10|1.3207547169811318|0:00:00:00|1.3110500639905958|0:00:00:00.001|3|0:00:00:00|1.205128205128205|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/200-0.001p.txt|53|0.2|53|30|1.3207547169811322|0:00:00:00.001|1.3302225594858421|0:00:00:00.004|3|0:00:00:00|1.205128205128205|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/200-0.001p.txt|53|0.1|53|1|1.320754716981132|0:00:00:00|1.2692307692307692|0:00:00:00|3|0:00:00:00|1.205128205128205|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/200-0.001p.txt|53|0.1|53|10|1.3207547169811318|0:00:00:00|1.3225921443384312|0:00:00:00.001|3|0:00:00:00|1.205128205128205|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/200-0.001p.txt|53|0.1|53|30|1.3207547169811322|0:00:00:00.001|1.324037873290409|0:00:00:00.004|3|0:00:00:00|1.205128205128205|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/500-0.001p.txt|326|1|6|1|1.8333333333333333|0:00:00:00|1.8888888888888888|0:00:00:00|5|0:00:00:00|1.624401913875598|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/500-0.001p.txt|326|1|6|10|2.1333333333333333|0:00:00:00|1.6284676434676435|0:00:00:00|5|0:00:00:00|1.624401913875598|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/500-0.001p.txt|326|1|6|30|1.9722222222222223|0:00:00:00.001|1.8492694247300114|0:00:00:00.001|5|0:00:00:00|1.624401913875598|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/500-0.001p.txt|326|0.8|10|1|2.3|0:00:00:00|1.4166666666666667|0:00:00:00|5|0:00:00:00|1.624401913875598|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/500-0.001p.txt|326|0.8|10|10|2.1399999999999997|0:00:00:00|1.8967428382763274|0:00:00:00|5|0:00:00:00|1.624401913875598|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/500-0.001p.txt|326|0.8|10|30|2.0199999999999996|0:00:00:00.001|1.711810404345896|0:00:00:00.001|5|0:00:00:00|1.624401913875598|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/500-0.001p.txt|326|0.2|145|1|2.075862068965517|0:00:00:00|2.0399113082039912|0:00:00:00.001|5|0:00:00:00|1.624401913875598|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/500-0.001p.txt|326|0.2|145|10|2.028965517241379|0:00:00:00.001|1.9469452055102416|0:00:00:00.009|5|0:00:00:00|1.624401913875598|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/500-0.001p.txt|326|0.2|145|30|2.0434482758620685|0:00:00:00.005|2.0122551230336954|0:00:00:00.028|5|0:00:00:00|1.624401913875598|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/500-0.001p.txt|326|0.1|326|1|2.042944785276074|0:00:00:00|2.0195167286245352|0:00:00:00.003|5|0:00:00:00|1.624401913875598|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/500-0.001p.txt|326|0.1|326|10|2.0484662576687116|0:00:00:00.003|2.0093178226190562|0:00:00:00.034|5|0:00:00:00|1.624401913875598|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/500-0.001p.txt|326|0.1|326|30|2.0464212678936606|0:00:00:00.01|1.9813804426715336|0:00:00:00.11|5|0:00:00:00|1.624401913875598|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/800-0.001p.txt|639|1|7|1|6.0|0:00:00:00|4.183098591549296|0:00:00:00|13|0:00:00:00.001|3.572519083969466|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/800-0.001p.txt|639|1|7|10|6.671428571428571|0:00:00:00.001|4.56832993136354|0:00:00:00.001|13|0:00:00:00|3.572519083969466|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/800-0.001p.txt|639|1|7|30|5.733333333333333|0:00:00:00.003|4.064614952723019|0:00:00:00.002|13|0:00:00:00|3.572519083969466|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/800-0.001p.txt|639|0.8|11|1|6.363636363636363|0:00:00:00|3.682242990654206|0:00:00:00|13|0:00:00:00.001|3.572519083969466|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/800-0.001p.txt|639|0.8|11|10|6.109090909090909|0:00:00:00.001|4.677180053086121|0:00:00:00.001|13|0:00:00:00|3.572519083969466|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/800-0.001p.txt|639|0.8|11|30|5.954545454545454|0:00:00:00.002|4.427557369654556|0:00:00:00.003|13|0:00:00:00.001|3.572519083969466|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/800-0.001p.txt|639|0.2|162|1|5.716049382716049|0:00:00:00.001|4.885382662314109|0:00:00:00.002|13|0:00:00:00|3.572519083969466|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/800-0.001p.txt|639|0.2|162|10|5.658641975308642|0:00:00:00.005|4.633911727159396|0:00:00:00.025|13|0:00:00:00|3.572519083969466|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/800-0.001p.txt|639|0.2|162|30|5.761522633744856|0:00:00:00.015|4.7270667218008295|0:00:00:00.074|13|0:00:00:00|3.572519083969466|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/800-0.001p.txt|639|0.1|639|1|5.738654147104851|0:00:00:00.003|4.737278816355094|0:00:00:00.018|13|0:00:00:00|3.572519083969466|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/800-0.001p.txt|639|0.1|639|10|5.764632237871675|0:00:00:00.016|4.743242910820543|0:00:00:00.163|13|0:00:00:00|3.572519083969466|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/800-0.001p.txt|639|0.1|639|30|5.758737610850286|0:00:00:00.04|4.707918703258608|0:00:00:00.48|13|0:00:00:00|3.572519083969466|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/1k-0.001p.txt|842|1|7|1|5.142857142857143|0:00:00:00|3.507936507936508|0:00:00:00|13|0:00:00:00.002|3.7064781599493566|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/1k-0.001p.txt|842|1|7|10|6.514285714285714|0:00:00:00.001|4.128828027209494|0:00:00:00.001|13|0:00:00:00.005|3.7064781599493566|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/1k-0.001p.txt|842|1|7|30|6.533333333333332|0:00:00:00.002|4.465274183010271|0:00:00:00.003|13|0:00:00:00.001|3.7064781599493566|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/1k-0.001p.txt|842|0.8|11|1|6.636363636363637|0:00:00:00|4.503846153846154|0:00:00:00|13|0:00:00:00.001|3.7064781599493566|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/1k-0.001p.txt|842|0.8|11|10|6.636363636363636|0:00:00:00.001|4.480915738349665|0:00:00:00.002|13|0:00:00:00.005|3.7064781599493566|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/1k-0.001p.txt|842|0.8|11|30|6.963636363636363|0:00:00:00.003|4.307852322717933|0:00:00:00.008|13|0:00:00:00|3.7064781599493566|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/1k-0.001p.txt|842|0.2|169|1|5.887573964497041|0:00:00:00.001|4.353639487660106|0:00:00:00.004|13|0:00:00:00.005|3.7064781599493566|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/1k-0.001p.txt|842|0.2|169|10|6.688165680473373|0:00:00:00.011|4.450068368877958|0:00:00:00.043|13|0:00:00:00|3.7064781599493566|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/1k-0.001p.txt|842|0.2|169|30|6.739842209072979|0:00:00:00.025|4.476353194089336|0:00:00:00.118|13|0:00:00:00|3.7064781599493566|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/1k-0.001p.txt|842|0.1|674|1|6.682492581602374|0:00:00:00.004|4.43062774890044|0:00:00:00.024|13|0:00:00:00|3.7064781599493566|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/1k-0.001p.txt|842|0.1|674|10|6.708753709198814|0:00:00:00.024|4.445405012721378|0:00:00:00.203|13|0:00:00:00|3.7064781599493566|0:00:00:00|
|pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/1k-0.001p.txt|842|0.1|674|30|6.699950544015825|0:00:00:00.054|4.497339888000038|0:00:00:00.6|13|0:00:00:00|3.7064781599493566|0:00:00:00|

computed in 0:00:00:02.357.

```

|filename|vertices|epsilon|sample size|repetitions|estim diameter|elapsed time|estim avg distance|elapsed time|true diameter|elapsed time|true avg distance|elapsed time|
|---|---|---|---|---|---|---|---|---|---|---|---|---|
pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/100-0.001p.txt	16	1	3	1	1.0	0:00:00:00	1.25	0:00:00:00	2	0:00:00:00	1.1818181818181819	0:00:00:00
pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/100-0.001p.txt	16	1	3	10	1.4666666666666666	0:00:00:00.001	1.12	0:00:00:00.001	2	0:00:00:00	1.1818181818181819	0:00:00:00
pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/100-0.001p.txt	16	1	3	30	1.3555555555555558	0:00:00:00.002	1.2466666666666666	0:00:00:00.002	2	0:00:00:00	1.1818181818181819	0:00:00:00
pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/100-0.001p.txt	16	0.8	5	1	1.2	0:00:00:00	1.1666666666666667	0:00:00:00	2	0:00:00:00	1.1818181818181819	0:00:00:00
pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/100-0.001p.txt	16	0.8	5	10	1.44	0:00:00:00	1.2726190476190475	0:00:00:00	2	0:00:00:00	1.1818181818181819	0:00:00:00
pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/100-0.001p.txt	16	0.8	5	30	1.4533333333333331	0:00:00:00.001	1.2187169312169308	0:00:00:00.001	2	0:00:00:00	1.1818181818181819	0:00:00:00
pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/100-0.001p.txt	16	0.2	16	1	1.375	0:00:00:00	1.2380952380952381	0:00:00:00	2	0:00:00:00	1.1818181818181819	0:00:00:00
pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/100-0.001p.txt	16	0.2	16	10	1.375	0:00:00:00	1.2698433039119539	0:00:00:00.001	2	0:00:00:00	1.1818181818181819	0:00:00:00
pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/100-0.001p.txt	16	0.2	16	30	1.375	0:00:00:00.001	1.2476356874256997	0:00:00:00.001	2	0:00:00:00	1.1818181818181819	0:00:00:00
pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/100-0.001p.txt	16	0.1	16	1	1.375	0:00:00:00	1.36	0:00:00:00	2	0:00:00:00	1.1818181818181819	0:00:00:00
pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/100-0.001p.txt	16	0.1	16	10	1.375	0:00:00:00	1.2467437368123864	0:00:00:00	2	0:00:00:00	1.1818181818181819	0:00:00:00
pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/100-0.001p.txt	16	0.1	16	30	1.375	0:00:00:00.001	1.2380776538554614	0:00:00:00.001	2	0:00:00:00	1.1818181818181819	0:00:00:00
pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/200-0.001p.txt	53	1	4	1	1.25	0:00:00:00	1.0	0:00:00:00	3	0:00:00:00	1.205128205128205	0:00:00:00
pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/200-0.001p.txt	53	1	4	10	1.475	0:00:00:00	1.1866666666666665	0:00:00:00	3	0:00:00:00	1.205128205128205	0:00:00:00
pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/200-0.001p.txt	53	1	4	30	1.3333333333333333	0:00:00:00	1.1702910052910052	0:00:00:00	3	0:00:00:00	1.205128205128205	0:00:00:00
pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/200-0.001p.txt	53	0.8	7	1	1.4285714285714286	0:00:00:00	1.3	0:00:00:00	3	0:00:00:00	1.205128205128205	0:00:00:00
pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/200-0.001p.txt	53	0.8	7	10	1.2714285714285716	0:00:00:00	1.266111111111111	0:00:00:00	3	0:00:00:00	1.205128205128205	0:00:00:00
pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/200-0.001p.txt	53	0.8	7	30	1.3428571428571432	0:00:00:00	1.2592002006707892	0:00:00:00.001	3	0:00:00:00	1.205128205128205	0:00:00:00
pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/200-0.001p.txt	53	0.2	53	1	1.320754716981132	0:00:00:00	1.3626373626373627	0:00:00:00	3	0:00:00:00	1.205128205128205	0:00:00:00
pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/200-0.001p.txt	53	0.2	53	10	1.3207547169811318	0:00:00:00.001	1.3820040671577427	0:00:00:00.001	3	0:00:00:00	1.205128205128205	0:00:00:00
pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/200-0.001p.txt	53	0.2	53	30	1.3207547169811322	0:00:00:00.001	1.3124434144853927	0:00:00:00.004	3	0:00:00:00	1.205128205128205	0:00:00:00
pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/200-0.001p.txt	53	0.1	53	1	1.320754716981132	0:00:00:00	1.313953488372093	0:00:00:00	3	0:00:00:00	1.205128205128205	0:00:00:00
pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/200-0.001p.txt	53	0.1	53	10	1.3207547169811318	0:00:00:00	1.3078335359377096	0:00:00:00.002	3	0:00:00:00	1.205128205128205	0:00:00:00
pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/200-0.001p.txt	53	0.1	53	30	1.3207547169811322	0:00:00:00.001	1.324842876934948	0:00:00:00.004	3	0:00:00:00	1.205128205128205	0:00:00:00
pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/500-0.001p.txt	326	1	6	1	1.8333333333333333	0:00:00:00	1.4666666666666666	0:00:00:00	5	0:00:00:00	1.624401913875598	0:00:00:00
pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/500-0.001p.txt	326	1	6	10	2.1333333333333333	0:00:00:00	1.6079504155974742	0:00:00:00	5	0:00:00:00	1.624401913875598	0:00:00:00
pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/500-0.001p.txt	326	1	6	30	1.9722222222222223	0:00:00:00.001	1.6982551468814286	0:00:00:00.001	5	0:00:00:00	1.624401913875598	0:00:00:00
pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/500-0.001p.txt	326	0.8	10	1	2.3	0:00:00:00	1.25	0:00:00:00	5	0:00:00:00	1.624401913875598	0:00:00:00
pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/500-0.001p.txt	326	0.8	10	10	2.1399999999999997	0:00:00:00	1.8864659951060976	0:00:00:00	5	0:00:00:00	1.624401913875598	0:00:00:00
pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/500-0.001p.txt	326	0.8	10	30	2.0199999999999996	0:00:00:00.001	1.7160856968055294	0:00:00:00.001	5	0:00:00:00	1.624401913875598	0:00:00:00
pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/500-0.001p.txt	326	0.2	145	1	2.075862068965517	0:00:00:00	2.0103734439834025	0:00:00:00.001	5	0:00:00:00	1.624401913875598	0:00:00:00
pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/500-0.001p.txt	326	0.2	145	10	2.028965517241379	0:00:00:00.002	1.9682184771465487	0:00:00:00.011	5	0:00:00:00	1.624401913875598	0:00:00:00
pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/500-0.001p.txt	326	0.2	145	30	2.0434482758620685	0:00:00:00.005	1.993896565098459	0:00:00:00.031	5	0:00:00:00	1.624401913875598	0:00:00:00
pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/500-0.001p.txt	326	0.1	326	1	2.042944785276074	0:00:00:00.001	1.9466911764705883	0:00:00:00.003	5	0:00:00:00	1.624401913875598	0:00:00:00
pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/500-0.001p.txt	326	0.1	326	10	2.0484662576687116	0:00:00:00.003	2.0065253637004483	0:00:00:00.037	5	0:00:00:00	1.624401913875598	0:00:00:00
pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/500-0.001p.txt	326	0.1	326	30	2.0464212678936606	0:00:00:00.011	1.9764056227327431	0:00:00:00.11	5	0:00:00:00	1.624401913875598	0:00:00:00
pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/800-0.001p.txt	639	1	7	1	6.0	0:00:00:00	5.572519083969466	0:00:00:00	13	0:00:00:00.002	3.572519083969466	0:00:00:00
pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/800-0.001p.txt	639	1	7	10	6.671428571428571	0:00:00:00.001	4.359373952658466	0:00:00:00.001	13	0:00:00:00	3.572519083969466	0:00:00:00
pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/800-0.001p.txt	639	1	7	30	5.733333333333333	0:00:00:00.002	3.9683345239174677	0:00:00:00.004	13	0:00:00:00	3.572519083969466	0:00:00:00
pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/800-0.001p.txt	639	0.8	11	1	6.363636363636363	0:00:00:00	5.207865168539326	0:00:00:00	13	0:00:00:00.001	3.572519083969466	0:00:00:00
pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/800-0.001p.txt	639	0.8	11	10	6.109090909090909	0:00:00:00.001	4.982622539522481	0:00:00:00.001	13	0:00:00:00	3.572519083969466	0:00:00:00
pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/800-0.001p.txt	639	0.8	11	30	5.954545454545454	0:00:00:00.002	4.706624077136796	0:00:00:00.003	13	0:00:00:00	3.572519083969466	0:00:00:00
pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/800-0.001p.txt	639	0.2	162	1	5.716049382716049	0:00:00:00.001	4.79936418226775	0:00:00:00.004	13	0:00:00:00	3.572519083969466	0:00:00:00
pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/800-0.001p.txt	639	0.2	162	10	5.658641975308642	0:00:00:00.006	4.645483072610446	0:00:00:00.025	13	0:00:00:00	3.572519083969466	0:00:00:00
pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/800-0.001p.txt	639	0.2	162	30	5.761522633744856	0:00:00:00.014	4.701240011738145	0:00:00:00.075	13	0:00:00:00	3.572519083969466	0:00:00:00
pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/800-0.001p.txt	639	0.1	639	1	5.738654147104851	0:00:00:00.004	4.744892058596761	0:00:00:00.017	13	0:00:00:00	3.572519083969466	0:00:00:00
pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/800-0.001p.txt	639	0.1	639	10	5.764632237871675	0:00:00:00.016	4.675029714100947	0:00:00:00.166	13	0:00:00:00	3.572519083969466	0:00:00:00
pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/800-0.001p.txt	639	0.1	639	30	5.758737610850286	0:00:00:00.042	4.710756925253713	0:00:00:00.495	13	0:00:00:00	3.572519083969466	0:00:00:00
pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/1k-0.001p.txt	842	1	7	1	5.142857142857143	0:00:00:00	3.5375	0:00:00:00	13	0:00:00:00.003	3.7064781599493566	0:00:00:00
pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/1k-0.001p.txt	842	1	7	10	6.514285714285714	0:00:00:00.001	4.052938276524281	0:00:00:00.001	13	0:00:00:00.001	3.7064781599493566	0:00:00:00
pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/1k-0.001p.txt	842	1	7	30	6.533333333333332	0:00:00:00.005	4.25698811135546	0:00:00:00.003	13	0:00:00:00.001	3.7064781599493566	0:00:00:00
pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/1k-0.001p.txt	842	0.8	11	1	6.636363636363637	0:00:00:00	4.546925566343042	0:00:00:00	13	0:00:00:00.005	3.7064781599493566	0:00:00:00
pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/1k-0.001p.txt	842	0.8	11	10	6.636363636363636	0:00:00:00.001	4.3934591145587225	0:00:00:00.001	13	0:00:00:00.001	3.7064781599493566	0:00:00:00
pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/1k-0.001p.txt	842	0.8	11	30	6.963636363636363	0:00:00:00.006	4.276526420235668	0:00:00:00.004	13	0:00:00:00	3.7064781599493566	0:00:00:00
pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/1k-0.001p.txt	842	0.2	169	1	5.887573964497041	0:00:00:00.001	4.2985964912280705	0:00:00:00.005	13	0:00:00:00.001	3.7064781599493566	0:00:00:00
pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/1k-0.001p.txt	842	0.2	169	10	6.688165680473373	0:00:00:00.014	4.521382987485195	0:00:00:00.044	13	0:00:00:00	3.7064781599493566	0:00:00:00
pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/1k-0.001p.txt	842	0.2	169	30	6.739842209072979	0:00:00:00.024	4.48372115508839	0:00:00:00.119	13	0:00:00:00	3.7064781599493566	0:00:00:00
pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/1k-0.001p.txt	842	0.1	674	1	6.682492581602374	0:00:00:00.006	4.507945656648826	0:00:00:00.023	13	0:00:00:00	3.7064781599493566	0:00:00:00
pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/1k-0.001p.txt	842	0.1	674	10	6.708753709198814	0:00:00:00.026	4.480059414356265	0:00:00:00.206	13	0:00:00:00	3.7064781599493566	0:00:00:00
pharo-local/iceberg/massimo-nocentini/PNRRCN4-UrbanMobility/data/erdos-renyi/1k-0.001p.txt	842	0.1	674	30	6.699950544015825	0:00:00:00.054	4.47862797692316	0:00:00:00.616	13	0:00:00:00	3.7064781599493566	0:00:00:00
```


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