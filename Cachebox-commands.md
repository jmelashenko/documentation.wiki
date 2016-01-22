The following are some commands specific to terminal work on the Appliansys Cachebox 100 and 200.

`sudo appliance_cli -c service_disable squid` forces a failover to wire on the Cachebox.  This will allow for traffic to flow and bypass the cacheing appliance completely.