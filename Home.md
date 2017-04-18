
Welcome to the RED-with-In-and-Out-RIO-queue-discipline wiki!

## Project Overview
1.**Project** : Implementation of RIO in ns3

2.**Students** : Varsha D, Matthew George  Kallarackal, Anjan Kumar.

3.**Mentors** : Mohit P Tahiliani

4.**Project Code** : [RIO Code](https://github.com/varshadyavaiah/RED-with-In-and-Out-RIO-queue-discipline)

5.**Reference** : Explicit Allocation of Best-Effort Packet Delivery Service ([pdf](https://groups.csail.mit.edu/ana/Publications/PubPDFs/Explicit%20allocation%20of%20best-effort%20packet%20delivery%20service.pdf))

6.**About Us** : All three are pursuing B.Tech in Computer Science from National Institute of Technology Karnataka, Surathkal, India.
## Overview of RED with In and Out

RED with In and Out or simply "RIO" is an active queue management technique in which packets are categorized into In or Out packets and two different RED algorithms are run on each type of the packet with different set of parameters. The parameters are set in such a way that in times of congestion Out packets are favored over In packets for dropping. A Differentiated Services Code Point (DSCP) is used to decide whether a packet as In or Out. 

## Weekly Progress

### Week 1

+went through the Internet draft  "An Approach to Service Allocation in the Internet"([pdf](https://tools.ietf.org/html/draft-clark-diff-svc-alloc-00
)) and made a document summarizing it.

+went through the implementation of RIO in ns2

### Week 2

