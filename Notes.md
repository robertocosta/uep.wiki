# LT encoder/decoder
- **TODO:** the block id must loop back after it reaches the max value. What threshold to use for the distance? TCP uses recv window size. Half the space?
- The Boost Graph lib. has an adjacency-list implementation -> replace the bipartite graph?
- The message passing is run from scratch at each new packet. Optimize? What happens to the proofs on the sparsity and the required packets?

# Raw packets
The fountain_packets are converted sending in this order:
- packet type = 0 | 8 bits
- block number | 16 bits
- seq number | 16 bits
- block seed | 32 bits
- data length | 16 bits
- encoded data | 8*length bits    

Other needed packets:  
block ACK(blockno)  
packets to setup the connctions:  
request_data(data_dip, data_dport, params?, data_uri?),  
response(data_sip?, data_sport?)