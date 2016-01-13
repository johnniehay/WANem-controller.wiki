#Parameter list

Parameters without a config name is not yet implemented

Config Name|Form name|Web display name|Values
-----------|---------|----------------|------
 |txtLimit|Packet Limit|integer(default=1000)
 |selSym|Symmetrical Network|"Yes" or "No"
 |txtBandwidthAuto|Bandwidth  Choose BW|Long string values for set of defaults ie. "Modem - 9600 bps" (default=other)
bandwidth|txtBandwidth|Other: Specify BW(Kbps)|integer(default=0:no bandwidth limit)
delay|txtDelay|Delay time(ms)|integer(default=0:no delay)
loss|txtLoss|Loss(%)|integer(0-100)(default=0:no loss)
 |txtDup|Duplication(%)|integer(0-100)(default=0:no loss)
 |txtReorder|Reordering(%)|integer(0-100)(default=0:no reordering) requires a delay
 |txtCorrupt|Corruption(%)|integer(0-100)(default=0:no corrutpion)
jitter|txtDelayJitter|Jitter(ms)|integer(default=0:no jitter)
 |txtLossCorrelation|Loss: Correlation(%)|integer(0-100)(default=0:no loss correlation)
 |txtDupCorrelation|Duplication: Correlation(%)|integer(0-100)(default=0:no duplication correlation)
 |txtReorderCorrelation|Reordering: Correlation(%)|integer(0-100)(default=0:no reorder correlation)
 |txtDelayCorrelation|Delay: Correlation(%)|integer(0-100)(default=0:no delay correlation)
 |txtGap|Reordering: Gap(packets)|integer(default=0:no gap)
 |selDelayDistribution|Delay: Distribution|"-N/A-" or "normal" or "pareto" or "paretonormal"
 |selidtyp|Idle timer Disconnect: Type|
 |txtidtmr|Idle timer Disconnect: Idle Timer|
 |txtidsctmr|Idle timer Disconnect: Disconnect Timer|
 |selrndtyp|Random Disconnect: Type|
 |txtrndmttflo|Random Disconnect: MTTF Low
 |txtrndmttfhi|Random Disconnect: MTTF High
 |txtrndmttrlo|Random Disconnect: MTTR Low
 |txtrndmttrhi|Random Disconnect: MTTR High
 |selrcdtyp|Random connection Disconnect: Type
 |txtrcdmttflo|Random connection Disconnect: MTTF Low
 |txtrcdmttfhi|Random connection Disconnect: MTTF High
 |txtrcdmttrlo|Random connection Disconnect: MTTR Low
 |txtrcdmttrhi|Random connection Disconnect: MTTR High
 |txtSrc|IP source address|string ie."192.168.1.0"
 |txtSrcSub|IP source subnet|integer(subnet prefix) ie 24
 |txtDest|IP dest address|string ie."192.168.2.0"
 |txtDestSub|IP dest subnet|integer(subnet prefix) ie 24
 |txtPort|Application port if any|integer or (default="any")