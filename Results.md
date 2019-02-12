### Synthesis results: 

All the synthesis is done for 0.18 micro-m AMS library and Synopsys design vision at 200 MHz. 

|Version   | Sequential  | Combinatorial | Total  |  Overhead (%) | Critical Path Delay (ns)|
|---|---|---|---|---|---|
|Baseline      |  48378.7  | 42669.0  | 91047.8   | --    | 4.82 |
|CPRD Router   |  52033.7  |  55129.9 | 107163.7  | 17.7  | 4.8  |
|CPDD Router   |  58313.6  |  53873.9 | 112187.5  | 23.2  | 4.79 |


### Power results:

the power consumption of the proposed methods and the baseline architecture has been evaluated for random uniform traffic with a packet injection rate of $0.01$ (without presence of attacker).

|Version       | Switching (mW)  |  Internal (mW) | Leakage (mW)  |  Total (mW)  | Overhead (%)|
|---|---|---|---|---|---|
|Baseline      | 0.151      | 3.663     | 0.261    |  3.814  | -- |
|CPRD Router   | 0.273      | 3.374     | 0.327    |  4.008  | 5% |
|CPDD Router   | 0.269      | 3.905     | 0.346    |  4.174  | 9.4% | 