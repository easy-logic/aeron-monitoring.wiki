Currently AeronStat outputs:
```
00:32:54 - Aeron Stat (CnC v14), pid 29346

======================================================================
  0:          292,870,080 - Bytes sent
  1:          292,881,312 - Bytes received
  2:                    0 - Failed offers to ReceiverProxy
  3:                    0 - Failed offers to SenderProxy
  4:                    0 - Failed offers to DriverConductorProxy
  5:                    0 - NAKs sent
  6:                    0 - NAKs received
  7:                7,230 - Status Messages sent
  8:                7,230 - Status Messages received
  9:                    2 - Heartbeats sent
 10:                    2 - Heartbeats received
 11:                    0 - Retransmits sent
 12:                    0 - Flow control under runs
 13:                    0 - Flow control over runs
 14:                    0 - Invalid packets
 15:                    0 - Errors
 16:                    0 - Short sends
 17:                    0 - Failed attempts to free log buffers
 18:                    2 - Sender flow control limits applied
 19:                    0 - Unblocked Publications
 20:                    0 - Unblocked Control Commands
 21:                    0 - Possible TTL Asymmetry
 22:                    0 - ControllableIdleStrategy status
 23:                    0 - Loss gap fills
 24:                    1 - snd-channel: aeron:udp?endpoint=localhost:40124
 25:          146,473,280 - snd-pos: 2 -669231888 10 aeron:udp?endpoint=localhost:40124
 26:          146,598,592 - snd-lmt: 2 -669231888 10 aeron:udp?endpoint=localhost:40124
 27:          134,142,496 - pub-pos (sample): 2 -669231888 10 aeron:udp?endpoint=localhost:40124
 28:          154,865,344 - pub-lmt: 2 -669231888 10 aeron:udp?endpoint=localhost:40124
 29:    1,537,738,373,872 - client-heartbeat: 1
 30:                    1 - snd-channel: aeron:udp?endpoint=localhost:40123
 31:          146,482,208 - snd-pos: 3 -669231887 10 aeron:udp?endpoint=localhost:40123
 32:          146,598,880 - snd-lmt: 3 -669231887 10 aeron:udp?endpoint=localhost:40123
 33:          134,142,208 - pub-pos (sample): 3 -669231887 10 aeron:udp?endpoint=localhost:40123
 34:          154,874,272 - pub-lmt: 3 -669231887 10 aeron:udp?endpoint=localhost:40123
 35:    1,537,738,373,899 - client-heartbeat: 0
 36:                    1 - rcv-channel: aeron:udp?endpoint=localhost:40123
 37:                    1 - rcv-channel: aeron:udp?endpoint=localhost:40124
 38:          146,491,712 - sub-pos: 5 -669231888 10 aeron:udp?endpoint=localhost:401 @0st
 39:          146,492,864 - rcv-hwm: 6 -669231888 10 aeron:udp?endpoint=localhost:40124
 40:          146,493,728 - rcv-pos: 6 -669231888 10 aeron:udp?endpoint=localhost:40124
 41:          146,495,744 - sub-pos: 4 -669231887 10 aeron:udp?endpoint=localhost:401 @0st
 42:          146,497,472 - rcv-hwm: 7 -669231887 10 aeron:udp?endpoint=localhost:40123
 43:          146,498,624 - rcv-pos: 7 -669231887 10 aeron:udp?endpoint=localhost:40123
--
```

We should be able to take the world the info above with number of GET HTTP requests. 

**/api/v1/** the root.
* **/api/v1/cnc**  It gets the full info above in different formats. It has a parameter `format` which has values [ `json`(by default), `plain`(as AeronStat) ]  
    * **/api/v1/cnc/version** gets the current version of the cnc-file 
    * **/api/v1/cnc/counters** gets in JSON `counter id`, `value` and `label` for every counter in CnC file.
        * **/api/v1/cnc/counters/max** gets the maximum counter id which can be supported given the length of the values buffer.
        * **/api/v1/cnc/counters/{id}** gets in JSON `counter id`, `value` and `label` for the counter with given id 
        * **/api/v1/cnc/counters/{id}/label** gets the label for a given counter id.
        * **/api/v1/cnc/counters/{id}/state** gets the state for a given counter id. Values [`RECORD_UNUSED`, `RECORD_ALLOCATED`, `RECORD_RECLAIMED`]  (format? Int or Enum?)
        * **/api/v1/cnc/counters/{id}/value** gets the value for a given counter id 
        * **/api/v1/cnc/counters/{id}/deadline** gets the deadline (in milliseconds) for when a given counter id may be reused.

# Q&A
