#Config format

 *time interface [subconfig] parameter=value[;parameter=value]*
>10 eth0 1 delay=100;jitter=50

Part|Description
----------|------------------------------------
*time*|Time the event should happen, from start of wanemrun.py
*interface*|The interface on which the settings should be applied, WANem works on outgoing traffic by default
*subconfig*|*Optional* Subconfig number in multipart config, starts from 1 (default=1)
*parameter=value*|Parameter to set see [Parameter List](https://github.com/johnniehay/WANem-controller/wiki/Parameter-list)
*;parameter=value*|More parameters can be added separated with a semicolon(;)
###OR

*time* command "*command string*"
>10 command "iperf -c 192.168.0.1"

Part|Description
----------|------------------------------------
*time*|Time the event should happen, from start of wanemrun.py
command|Keyword "command" tells wanemconf.py that this is a shell command
"*command string*"|The shell command to be executed (should preferably be quoted)