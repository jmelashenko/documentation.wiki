Ran into a problem with our Windows 2012 DCs being out of sync, and 6 minutes faster than Mac clients.  This produced errors when users tried to login, change pw etc.

To resolve this issue, I used these resources:

[Do not sync VM DCs with Host Node](https://technet.microsoft.com/en-us/library/cc708332%28v=ws.10%29.aspx)

[SpiceWorks Initial Question](https://community.spiceworks.com/topic/374506-windows-2012-server-time-wrong)

Once I unchecked "Time Synchronization" in Integrated Servers of the VM (Hyper-V) and then ran the following commands, the time reset and was accurate on the VM DC.

`net stop w32time`

`w32tm /config /syncfromflags:manual /manualpeerlist:"time-a.nist.gov, time-b.nist.gov, time-c.nist.gov, time-d.nist.gov"`

`w32tm /config /reliable:yes`