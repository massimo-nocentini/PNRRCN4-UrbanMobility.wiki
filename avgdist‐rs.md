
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
*** |s| = 9
after 1, reachable pairs 578487312,average distance 106.04362379170038.
after 2, reachable pairs 1205202741,average distance 106.0892902566009.
after 3, reachable pairs 1754613518,average distance 104.24963590016067.
after 4, reachable pairs 2338214812,average distance 104.09777356332991.
after 5, reachable pairs 2498661517,average distance 100.87979460564927.
after 6, reachable pairs 2791589520,average distance 96.91152878092191.
after 7, reachable pairs 3424081697,average distance 98.27454266930127.
after 8, reachable pairs 3651653588,average distance 95.7840956125765.
after 9, reachable pairs 4020891682,average distance 92.88063818153856.
*** |s| = 10
after 1, reachable pairs 552297820,average distance 101.6202679742607.
after 2, reachable pairs 1139028403,average distance 101.60475472620853.
after 3, reachable pairs 1661243810,average distance 104.17123211432764.
after 4, reachable pairs 2040103600,average distance 97.21066266585677.
after 5, reachable pairs 2535925013,average distance 99.27647683878892.
after 6, reachable pairs 3134182194,average distance 99.8157129840423.
after 7, reachable pairs 3344285197,average distance 97.18482716472701.
after 8, reachable pairs 3918978532,average distance 98.08194271348461.
after 9, reachable pairs 4544563255,average distance 99.33868609845106.
after 10, reachable pairs 5127055248,average distance 99.53879895346897.
*** |s| = 11
after 1, reachable pairs 492625959,average distance 104.54192730838206.
after 2, reachable pairs 638746519,average distance 93.39343327364575.
after 3, reachable pairs 1262375285,average distance 100.1689042803147.
after 4, reachable pairs 1785814163,average distance 102.14616167707031.
after 5, reachable pairs 2400030951,average distance 102.8788146811695.
after 6, reachable pairs 2887704538,average distance 103.72036752778064.
after 7, reachable pairs 3229097463,average distance 99.04988666797637.
after 8, reachable pairs 3731343703,average distance 100.91660208794225.
after 9, reachable pairs 4129272477,average distance 97.57972657734109.
after 10, reachable pairs 4718933005,average distance 98.36350425958209.
after 11, reachable pairs 5179417592,average distance 99.76565125452044.
*** |s| = 12
after 1, reachable pairs 132400086,average distance 56.36023467537627.
after 2, reachable pairs 726574358,average distance 95.87926258471126.
after 3, reachable pairs 1342739103,average distance 98.36908446390869.
after 4, reachable pairs 1567630453,average distance 92.57938043514137.
after 5, reachable pairs 2007043336,average distance 95.56780183594401.
after 6, reachable pairs 2603961388,average distance 97.8386536236919.
after 7, reachable pairs 3008565683,average distance 93.33436788921853.
after 8, reachable pairs 3463752805,average distance 94.83660386671271.
after 9, reachable pairs 3951605918,average distance 96.20613908823486.
after 10, reachable pairs 4480058045,average distance 97.38556117859406.
after 11, reachable pairs 4938996122,average distance 98.2448476749381.
after 12, reachable pairs 5551122429,average distance 98.91463621906004.
*** |s| = 13
after 1, reachable pairs 601449458,average distance 105.63420498252407.
after 2, reachable pairs 801483763,average distance 94.03240028706608.
after 3, reachable pairs 1267448300,average distance 99.11094632183419.
after 4, reachable pairs 1560801199,average distance 92.4057738983067.
after 5, reachable pairs 2105004923,average distance 95.23878710520242.
after 6, reachable pairs 2569129881,average distance 97.05541835625087.
after 7, reachable pairs 2815381523,average distance 93.69263679933584.
after 8, reachable pairs 3284025059,average distance 95.17508022858239.
after 9, reachable pairs 3707462539,average distance 93.56478473483506.
after 10, reachable pairs 4102065312,average distance 90.71081343572718.
after 11, reachable pairs 4688992403,average distance 92.20631511247088.
after 12, reachable pairs 4774289577,average distance 91.32737876762434.
after 13, reachable pairs 5077063667,average distance 89.5590678798159.
*** |s| = 14
after 1, reachable pairs 366493118,average distance 66.81770554010785.
after 2, reachable pairs 844616969,average distance 90.0992190532227.
after 3, reachable pairs 1477750614,average distance 98.10133848673874.
after 4, reachable pairs 2060598095,average distance 99.62039104719254.
after 5, reachable pairs 2444047996,average distance 94.73869692041842.
after 6, reachable pairs 3007013732,average distance 96.65297911615922.
after 7, reachable pairs 3624888627,average distance 97.80811946667292.
after 8, reachable pairs 4251790041,average distance 99.3574826027022.
after 9, reachable pairs 4558543544,average distance 96.9198965438247.
after 10, reachable pairs 4751028757,average distance 95.31387493536066.
after 11, reachable pairs 5360190362,average distance 96.45672165700596.
after 12, reachable pairs 5839066205,average distance 97.08470735536042.
after 13, reachable pairs 6331668005,average distance 97.78062324068426.
after 14, reachable pairs 6774872335,average distance 98.60461923183973.
*** |s| = 15
after 1, reachable pairs 516148752,average distance 108.37792895796831.
after 2, reachable pairs 758616600,average distance 93.69467802049151.
after 3, reachable pairs 1066594877,average distance 84.93913182840086.
after 4, reachable pairs 1545562000,average distance 92.43683955480272.
after 5, reachable pairs 1888329321,average distance 87.5592288390887.
after 6, reachable pairs 2221354146,average distance 83.7917447536076.
after 7, reachable pairs 2756769571,average distance 87.20178223883914.
after 8, reachable pairs 3336221435,average distance 89.86774579757473.
after 9, reachable pairs 3678151100,average distance 87.56763785424694.
after 10, reachable pairs 4240199092,average distance 89.57429819382641.
after 11, reachable pairs 4679049580,average distance 91.30837069052814.
after 12, reachable pairs 5269834168,average distance 93.09690043836689.
after 13, reachable pairs 5363909804,average distance 92.25127905431872.
after 14, reachable pairs 5901692340,average distance 93.48374570776083.
after 15, reachable pairs 6492929090,average distance 94.16140953496844.
*** |s| = 16
after 1, reachable pairs 376170561,average distance 63.73263038784154.
after 2, reachable pairs 931187697,average distance 85.75510181165978.
after 3, reachable pairs 1394781047,average distance 92.97121565919873.
after 4, reachable pairs 1983280983,average distance 97.37860428927432.
after 5, reachable pairs 2333270647,average distance 92.90367144836414.
after 6, reachable pairs 2660683389,average distance 88.90899244757904.
after 7, reachable pairs 3188897072,average distance 91.49013181225688.
after 8, reachable pairs 3745556037,average distance 92.7499707720966.
after 9, reachable pairs 4100472234,average distance 90.4967063908181.
after 10, reachable pairs 4605047470,average distance 92.43241709992623.
after 11, reachable pairs 5212013817,average distance 93.5368984095692.
after 12, reachable pairs 5783189443,average distance 94.2471980660655.
after 13, reachable pairs 6363417347,average distance 95.18903900819379.
after 14, reachable pairs 6714574289,average distance 93.61822961074398.
after 15, reachable pairs 6918718125,average distance 92.52095159072549.
after 16, reachable pairs 7237150588,average distance 91.26304102918026.
*** |s| = 17
after 1, reachable pairs 293748306,average distance 59.04359847780705.
after 2, reachable pairs 389213069,average distance 54.83918917172846.
after 3, reachable pairs 671974162,average distance 58.06519466443414.
after 4, reachable pairs 1181454982,average distance 79.97548187070915.
after 5, reachable pairs 1338725186,average distance 76.7254909858699.
after 6, reachable pairs 1897436688,average distance 83.16437114079876.
after 7, reachable pairs 2524548624,average distance 88.9457194000158.
after 8, reachable pairs 2694185128,average distance 87.09052539317558.
after 9, reachable pairs 3278697714,average distance 90.88106906521605.
after 10, reachable pairs 3486161028,average distance 88.96538032293097.
after 11, reachable pairs 3808984452,average distance 86.3866046849382.
after 12, reachable pairs 4202695085,average distance 84.37986820283442.
after 13, reachable pairs 4810862817,average distance 86.73228207267752.
after 14, reachable pairs 5437532363,average distance 88.88706499400746.
after 15, reachable pairs 5949123952,average distance 90.37218209619849.
after 16, reachable pairs 6157276312,average distance 89.226104859593.
after 17, reachable pairs 6698782262,average distance 89.9983667197153.
*** |s| = 18
after 1, reachable pairs 608620492,average distance 104.01493601040302.
after 2, reachable pairs 1240463220,average distance 105.10685656766188.
after 3, reachable pairs 1757530888,average distance 103.99626799958693.
after 4, reachable pairs 2273040087,average distance 103.92949838856053.
after 5, reachable pairs 2589768267,average distance 99.02591341930285.
after 6, reachable pairs 3167667904,average distance 99.57683859684049.
after 7, reachable pairs 3507699688,average distance 96.28885729598412.
after 8, reachable pairs 3823188158,average distance 93.41249406537841.
after 9, reachable pairs 4064182899,average distance 91.4773797912681.
after 10, reachable pairs 4280538806,average distance 89.81498231533612.
after 11, reachable pairs 4470106495,average distance 88.46974282208907.
after 12, reachable pairs 4628294833,average distance 87.30611517721347.
after 13, reachable pairs 5212980839,average distance 89.31122587385363.
after 14, reachable pairs 5751389789,average distance 90.78715832817639.
after 15, reachable pairs 5868528432,average distance 90.09064167689799.
after 16, reachable pairs 6328940469,average distance 91.56931626733555.
after 17, reachable pairs 6898479646,average distance 92.3650800778198.
after 18, reachable pairs 7442807360,average distance 93.29639253070766.
*** |s| = 19
after 1, reachable pairs 621845101,average distance 103.21829639050256.
after 2, reachable pairs 734086718,average distance 96.57297134342103.
after 3, reachable pairs 1272016822,average distance 99.94416851509217.
after 4, reachable pairs 1703508196,average distance 98.58770669747925.
after 5, reachable pairs 2255755647,average distance 98.80176028347985.
after 6, reachable pairs 2788998627,average distance 99.98691527107732.
after 7, reachable pairs 3169670480,average distance 95.89858195133269.
after 8, reachable pairs 3761998188,average distance 97.76351659715367.
after 9, reachable pairs 4198425568,average distance 97.95975977440503.
after 10, reachable pairs 4819054848,average distance 99.2539838251702.
after 11, reachable pairs 5199150924,average distance 96.90321105919871.
after 12, reachable pairs 5575998144,average distance 94.85957310139305.
after 13, reachable pairs 5960557246,average distance 93.06235325400984.
after 14, reachable pairs 6555831184,average distance 94.1560108934007.
after 15, reachable pairs 6911559856,average distance 92.62686388127548.
after 16, reachable pairs 7122793203,average distance 91.63311093871161.
after 17, reachable pairs 7613525136,average distance 92.58099496251535.
after 18, reachable pairs 8163281255,average distance 93.86944842218351.
after 19, reachable pairs 8544052209,average distance 92.61330619813866.
*** |s| = 20
after 1, reachable pairs 218611594,average distance 58.1960160264876.
after 2, reachable pairs 603884385,average distance 61.06177500350502.
after 3, reachable pairs 933731305,average distance 61.98643203571289.
after 4, reachable pairs 1068643167,average distance 61.28541213327198.
after 5, reachable pairs 1425530628,average distance 62.225676300235904.
after 6, reachable pairs 1888032768,average distance 73.41365004688309.
after 7, reachable pairs 2375037808,average distance 80.37275120295685.
after 8, reachable pairs 2717400286,average distance 78.60570783129741.
after 9, reachable pairs 3004806277,average distance 77.18858750041143.
after 10, reachable pairs 3263955879,average distance 75.80174258109204.
after 11, reachable pairs 3773384332,average distance 80.74559555122465.
after 12, reachable pairs 3987190064,average distance 79.54694394623672.
after 13, reachable pairs 4539353057,average distance 82.30502456222585.
after 14, reachable pairs 4770053569,average distance 81.15419252978205.
after 15, reachable pairs 4939814584,average distance 80.24978042070576.
after 16, reachable pairs 5472290719,average distance 82.8755708415425.
after 17, reachable pairs 5865159091,average distance 81.67488715405418.
after 18, reachable pairs 6380452945,average distance 83.53398851012136.
after 19, reachable pairs 6540210551,average distance 82.81961184295211.
after 20, reachable pairs 6870788747,average distance 81.84043331757526.
*** |s| = 21
after 1, reachable pairs 513159509,average distance 106.84625582958846.
after 2, reachable pairs 1100250361,average distance 114.31018251217824.
after 3, reachable pairs 1367700471,average distance 103.8106109667341.
after 4, reachable pairs 1999556886,average distance 104.68435240906669.
after 5, reachable pairs 2533604644,average distance 103.98975283059198.
after 6, reachable pairs 2827573483,average distance 99.62887643334149.
after 7, reachable pairs 3314311443,average distance 100.47538913861814.
after 8, reachable pairs 3894936891,average distance 100.32169926703955.
after 9, reachable pairs 4486428993,average distance 100.70128321765685.
after 10, reachable pairs 5048385736,average distance 100.72201126431517.
after 11, reachable pairs 5536830742,average distance 101.18344343421867.
after 12, reachable pairs 5619756379,average distance 100.29918563717155.
after 13, reachable pairs 6123277233,average distance 100.84616681000111.
after 14, reachable pairs 6685722421,average distance 101.0213980334497.
after 15, reachable pairs 7064420046,average distance 99.09147946905648.
after 16, reachable pairs 7542413919,average distance 99.38770319057055.
after 17, reachable pairs 8038682287,average distance 99.73111999394534.
after 18, reachable pairs 8638311935,average distance 100.02374052170646.
after 19, reachable pairs 8683207612,average distance 99.71861585658468.
after 20, reachable pairs 8904140476,average distance 98.69714869635442.
after 21, reachable pairs 9259146478,average distance 97.32015444836556.
*** |s| = 22
after 1, reachable pairs 538005173,average distance 104.33546280418385.
after 2, reachable pairs 721560272,average distance 94.2269782960002.
after 3, reachable pairs 1190324866,average distance 99.7142415564727.
after 4, reachable pairs 1801408957,average distance 100.09763536054184.
after 5, reachable pairs 2372842130,average distance 100.85625734485758.
after 6, reachable pairs 2963336587,average distance 103.10286484611207.
after 7, reachable pairs 3580318588,average distance 102.97512958698746.
after 8, reachable pairs 4150885761,average distance 102.86973825825798.
after 9, reachable pairs 4756341327,average distance 102.79290595664183.
after 10, reachable pairs 5023743883,average distance 100.65071853644096.
after 11, reachable pairs 5657280306,average distance 101.23080653076623.
after 12, reachable pairs 6174794414,average distance 101.72267537407926.
after 13, reachable pairs 6709868159,average distance 101.83690097151431.
after 14, reachable pairs 7240484449,average distance 102.19643646761736.
after 15, reachable pairs 7566986500,average distance 100.49936761813966.
after 16, reachable pairs 8065647233,average distance 100.79836284057329.
after 17, reachable pairs 8651091571,average distance 100.99150223027965.
after 18, reachable pairs 9101610926,average distance 101.61650366233201.
after 19, reachable pairs 9705386589,average distance 101.79783925575683.
after 20, reachable pairs 10328261006,average distance 101.92395603533414.
after 21, reachable pairs 10617246010,average distance 100.82700831239382.
after 22, reachable pairs 11249623314,average distance 101.17461617017482.
*** |s| = 23
after 1, reachable pairs 489850554,average distance 109.57999631863231.
after 2, reachable pairs 687453674,average distance 95.34281138629859.
after 3, reachable pairs 1073420078,average distance 85.12022378251062.
after 4, reachable pairs 1522749474,average distance 91.94705582804227.
after 5, reachable pairs 1636469387,average distance 89.41988515425862.
after 6, reachable pairs 2018197397,average distance 85.01594918963222.
after 7, reachable pairs 2621727466,average distance 89.07982685680115.
after 8, reachable pairs 3169500855,average distance 90.96566992565143.
after 9, reachable pairs 3700601190,average distance 93.63089500303597.
after 10, reachable pairs 4215866408,average distance 95.12210786115592.
after 11, reachable pairs 4810119696,average distance 96.13704631977208.
after 12, reachable pairs 5214093235,average distance 94.18017376361702.
after 13, reachable pairs 5694128323,average distance 95.09348463431178.
after 14, reachable pairs 6061465302,average distance 93.1471144102245.
after 15, reachable pairs 6498979816,average distance 93.93186558051622.
after 16, reachable pairs 6609126600,average distance 93.16835357398057.
after 17, reachable pairs 7109146773,average distance 94.36493937849946.
after 18, reachable pairs 7611920389,average distance 95.04076615796566.
after 19, reachable pairs 8054522643,average distance 96.0925847340746.
after 20, reachable pairs 8589232318,average distance 96.55682352263044.
after 21, reachable pairs 8970077391,average distance 95.27493339326976.
after 22, reachable pairs 9214254308,average distance 94.33408331896455.
after 23, reachable pairs 9841473208,average distance 95.40308379824428.
*** |s| = 24
after 1, reachable pairs 633942938,average distance 107.04880935987333.
after 2, reachable pairs 1239357329,average distance 104.19793286105624.
after 3, reachable pairs 1829997343,average distance 103.92108456902825.
after 4, reachable pairs 2306003261,average distance 104.71572457112843.
after 5, reachable pairs 2670422761,average distance 99.61325900112787.
after 6, reachable pairs 2970116470,average distance 96.06775846537762.
after 7, reachable pairs 3459765279,average distance 97.52636751488713.
after 8, reachable pairs 4039239782,average distance 98.1993850079386.
after 9, reachable pairs 4651816088,average distance 99.15821848737714.
after 10, reachable pairs 4917147463,average distance 97.15356676521947.
```