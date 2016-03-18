To clear the DNS cache on your local Mac do the following in Terminal:

`sudo dscacheutil -flushcache;sudo killall -HUP mDNSResponder; say cache flushed`