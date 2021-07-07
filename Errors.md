### Serverless SQL pool is currently not available
If you get this error, refer to [Self-help for serverless SQL pool](https://docs.microsoft.com/en-us/azure/synapse-analytics/sql/resources-self-help-sql-on-demand) for tips.

It's also possible that it's truly a temporary situation. Wait a few minutes and click on refresh and it may be resolved on its own.
![Serverless SQL pool not available](https://github.com/microsoft/OpenEduAnalytics/blob/main/docs/pics/errors/serverless-sql-not-available.PNG)

***

### Unable to connect to serverless SQL pool because of a network/firewall issue.
The first thing to check is certainly the firewall setting for your Synapse workspace (in Azure portal).
But the issue could also be your local machine, potentially resulting from a recent update. You should try rebooting your machine or try connecting from another machine.
![Serverless SQL pool not available](https://github.com/microsoft/OpenEduAnalytics/blob/main/docs/pics/errors/unable_to_connect_to_serverless_sql.png)
