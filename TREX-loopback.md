# Testing Hardware
* Mainboard: [SuperMicro X10SDV-8C-TLN4F+](https://www.supermicro.com/en/products/motherboard/X10SDV-8C-TLN4F+) 
* CPU: [Intel® Xeon® processor D-1537](https://ark.intel.com/content/www/us/en/ark/products/91196/intel-xeon-processor-d-1537-12m-cache-1-70-ghz.html)
* NICs: 2 x Intel X552 10 GbE SFP+
* RAM: 16 GB

# Test Setup
For this test [TREX](https://trex-tgn.cisco.com/) from Cisco was used.
```
+--------+         
|        |--------+
| TREX   |        |
|        |--------+
+--------+         
```
The test transmitted packets from TREX out of the first interface and looping back to the second via the connected Fibre cable.
This is to test the capabilities of the Traffic generator on this specific hardware as a baseline.

# Theoretical Maximums
The theoretical maximums are calculated for a 10Gbps link.
```
+--------------------+--------------------+
| Frame Size (bytes) | Packet Rate (pps)  |
+--------------------+--------------------+
|   64 bytes         | 14,880,952         |
|  128 bytes         | 8,445,946          |
|  256 bytes         | 4,528,986          |
|  512 bytes         | 2,349,624          |
| 1024 bytes         | 1,197,318          |
| 1280 bytes         |   961,538          |
| 1440 bytes         |   856,164          |
| 1518 bytes         |   812,744          |
+--------------------+--------------------+
```

# Results
These are the results which was achieved during the loopback test.
```
+--------------------+--------------------+
| Frame Size (bytes) | Packet Rate (pps)  |
+--------------------+--------------------+
|   64 bytes         |  14.570 Mpps       |
|  128 bytes         |   8.466 Mpps       |
|  256 bytes         |   4.542 Mpps       |
|  512 bytes         |   2.354 Mpps       |
| 1024 bytes         |   1.200 Mpps       |
| 1280 bytes         | 965.042 kpps       |
| 1440 bytes         | 857.795 kpps       |
| 1518 bytes         | 814.690 kpps       |
+--------------------+--------------------+
```