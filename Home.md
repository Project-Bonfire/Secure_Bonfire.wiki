Welcome to the Secure Bonfire wiki! 

This is a collaborative work between three active groups from Frankfurt University of Applied Science, Technical University of Munich and Tallinn University of Technology.

This work targets the problem of DoS attacks on Network-on-Chip based System-on-Chips. So far the research has targeted the following topics:

1. attacker's [Collision Point Router Detection (CPRD)](https://github.com/Project-Bonfire/Secure_Bonfire/wiki/CPRD) Published in NORCAS 2018

***
### Publications
The results of this work has been published in the following publications: 
* “A Distributed DoS Detection Scheme for NoC-based MPSoCs”, Cesar G. Chaves, Siavoosh Payandeh Azad, Thomas Hollstein, Johanna Sepulveda, NorCAS 2018

***
### Synthesis results: 

All the synthesis is done for 0.18 micro-m AMS library and Synopsys design vision at 200 MHz. 

|Version   | Sequential  | Combinatorial | Total  |  Overhead (%) | Critical Path Delay (ns)|
|---|---|---|---|---|---|
|Baseline      |  48378.7  | 42669.0  | 91047.8   | --    | 4.82 |
|CPRD Router   |  52033.7  |  55129.9 | 107163.7  | 17.7  | 4.8  |


### Power results:

the power consumption of the proposed methods and the baseline architecture has been evaluated for random uniform traffic with a packet injection rate of $0.01$ (without presence of attacker).

|Version       | Switching (mW)  |  Internal (mW) | Leakage (mW)  |  Total (mW)  | Overhead (%)|
|---|---|---|---|---|---|
|Baseline      | 0.151      | 3.663     | 0.261    |  3.814  | -- |
|CPRD Router   | 0.273      | 3.374     | 0.327    |  4.008  | 5% |

***
## For Developers

### Rules for Publishing code and results:

In this work we use two repositories; one being the ongoing research repository which is private and another which is used to publish the code and results (this github repo). The following shows how we manage our publishing:
```
                                        new branch: o-----o--...
                                                    |
                  new branch: o----o--.....---o-----o------o
                              |                            |
  Private Repo    o---o...o---o- accepted--o               |
                  ^           ^            |               |
                  |       submission       |               |
  ................|........................|...............v.......
                  |                        |   new branch: o--->
                  |                        v               |
                  |            new branch: o---------------'
  Github  Repo  --o------------------------'               V2.0
                baseline                   V1.0
                version
```
* Each research project is on a separate branch in the private repo.
* The code for each project is published once the paper has been accepted. 
* We release each version on github on a new branch (or as continuation of some previous branch). So we can update and publish patches.
* Each release must have accompanied synthesis and power results.