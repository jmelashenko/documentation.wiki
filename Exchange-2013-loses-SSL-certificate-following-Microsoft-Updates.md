Following running Microsoft Updates on Exchange 2013, I noticed that the OWA or ECP pages would load a blank white screen following login.  Also, Outlook 2016 for Mac would not connect to Exchange.  There were numerous error messages with ID 15021 in the Event Log.  A quick search turned up the following very helpful article.  This solved the issues right away.

[Solution](http://adam1115sblog.blogspot.ca/2014/03/exchange-2013-blank-ecp-owa-screen.html)

Thanks to Adam1115 for saving me hours of work!  For my documentation purposes, I'll copy and paste the commands in this document.

In a command prompt, run the following:

`netsh http show sslcert`

Under IP:port   : 127.0.0.1:443, note the certificate hash and application ID

Then run:
`netsh http delete sslcert ipport=0.0.0.0:444` which deletes the reference to the offending SSL certificate.

Then run:
`netsh http add sslcert ipport=0.0.0.0:444 certhash=123123123123123 appid="{123123123123-1231231235}"` and replace the certhash and appid with the output in step 1.

I then restarted the server.