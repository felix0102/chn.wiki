## Osaka <--> Jaddah
- Osaka vm 10.1.1.2  VCN-A 
- Jaddah vm 10.3.1.2 VCN-B 

### build connection step 

1. In Region Osaka
1. Create DRG-1
1. Create Remote Peering-1 
1. Attach VCN-A
1. Add DRG Route 10.3.0.0/16
1. In Region Jaddah
1. Create DRG-2
1. Create Remote Peering-2
1. Attach VCN-C
1. Add DRG Route 10.1.0.0/16
1. Establish remote peering connection from Osaka to Jaddah 

### traceroute private ip 10.3.1.2
```
traceroute to 10.3.1.2 (10.3.1.2), 30 hops max, 60 byte packets
 1  140.91.218.2 (140.91.218.2)  0.130 ms 140.91.218.7 (140.91.218.7)  0.093 ms  0.089 ms
 2  140.91.220.13 (140.91.220.13)  336.242 ms 140.91.220.3 (140.91.220.3)  336.195 ms  336.206 ms
 3  * * *
 4  * * *
```

### traceroute public ip 158.101.225.98
```
traceroute to 158.101.225.98 (158.101.225.98), 30 hops max, 60 byte packets
 1  140.91.218.2 (140.91.218.2)  0.140 ms 140.91.218.1 (140.91.218.1)  0.091 ms  0.085 ms
 2  140.91.220.5 (140.91.220.5)  336.302 ms 140.91.220.1 (140.91.220.1)  336.345 ms 140.91.220.2 (140.91.220.2)  336.021 ms
 3  * * *
 4  * * *
 5  * * *
```