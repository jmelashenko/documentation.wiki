I have had this happen a couple of times, always because we've run out of disk space on the C:\ drive on Exchange.  The fix requires two steps.

1. Log into EMC (localhost access might be required for page to load.  Navigate to MailFlow/Receive Connectors and disable all receive connectors.

2. Follow the instructions on the following page:
[Rename Queue Folder](https://thepracticalsysadmin.com/exchange-transport-service-wont-start/)

Basically you need to rename the Queue folder, restart the Transport Service, which will create a new Queue folder and also successfully start the Transport Service.

3. Enable all Receive Connectors that were disabled in Step 1.
