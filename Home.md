Welcome to the Secure Bonfire wiki! 

This is a collaborative work between three active groups from the Frankfurt University of Applied Science, Technical University of Munich, and Tallinn University of Technology.

The Secure Bonfire is a branch of Project Bonfire that aims to abolish or mitigate some vulnerabilities of NoCs that could be leveraged by malicious users to disrupt the performance of a NoC-based MPSoC. 

The main architectural difference between Bonfire and Secure Bonfire (Baseline) is the packet structure. Bonfire's packet structure can be seen [here](https://github.com/Project-Bonfire/Bonfire/wiki/Packet-format) and Secure Bonfire's packet structure bellow:

[[/fig/packet_structure_v2_secure_bonfire.png|Packet Structure - Secure Bonfire]]

The router architecture remained the same, Bonfire's architecture can be found [here](https://github.com/Project-Bonfire/Bonfire/wiki/Baseline-router) and Secure Bonfire's (simplified version) below: 

[[/fig/router_architecture_secure_bonfire.png|Router Architecture - Secure Bonfire]]



Further releases target DoS attacks on Network-on-Chip-based System-on-Chips. So far the research has targeted the following topics:

1. attacker's [Collision Point Router Detection (CPRD)](https://github.com/Project-Bonfire/Secure_Bonfire/wiki/CPRD) Published in NORCAS 2018

1. attacker's [Collision Point Direction Detection (CPDD)](https://github.com/Project-Bonfire/Secure_Bonfire/wiki/CPDD) Published in Journal of Low Power Electronics and Applications 2019

For comparative results please refer to [results](https://github.com/Project-Bonfire/Secure_Bonfire/wiki/Results) page.

***
### Publications
The results of this work have been published in the following publications: 
* “A Distributed DoS Detection Scheme for NoC-based MPSoCs”, Cesar G. Chaves, Siavoosh Payandeh Azad, Thomas Hollstein, Johanna Sepulveda, NorCAS 2018
* “Diagnosing DoS Attacks in NoC-based MPSoCs“, Cesar Giovanni Chaves, Siavoosh Payandeh Azad, Thomas Hollstein and Johanna Sepúlveda, TUZ 2018
* “[DoS Attack Detection and Path Collision Localization in NoC-Based MPSoC Architectures](https://www.mdpi.com/2079-9268/9/1/7)”, Cesar Giovanni Chaves, Siavoosh Payandeh Azad, Thomas Hollstein and Johanna Sepúlveda,  Journal of Low Power Electronics and Applications 2019