Here I will explain how config.json have to be configured.

There are various sections:

> ### Logging
> This section is the less important of the configuration. <br>
> **TraceExceptions**: can be set to 0 or 1. It's a boolean that tells the server to write exceptions inside EventViewer<br>
> **TraceSourceName**: The source name of the exception.<br>
> **UseTrace**: trace what is not an exception

> ### Application
> For the moment it is blank because we don't have application-level configuration variables.

> ### Database
> This is the most important section.<br>
> **Type**: 0 means MySql, 1 means SqlServer ([reference](https://github.com/LuigiElleBalotta/ElleRealTime/blob/master/ElleRealTime/ElleFramework.Utils/Utility/Config.cs#L8))<br>
> **Host**: Database Server address (ex. 127.0.0.1)<br>
> **User**: Database Server username (ex. root)<br>
> **Password**: Database Server password<br>
> **Name**: Database name<br>
> **Port**: Database Server port (usually 3306 for MySql and 1433 for SqlServer)<br>
> **DAOAssembly**: Name of the assembly that contains specific query for the selected database (can be ElleRealTime.MySql or ElleRealTime.SqlServer)<br>
> **DbConnectionPoolSize**: number of concurrent connections. Integer value.<br>
> **DBCmdTimeout**: Timeout while executing a command (query). -1 to disable<br>
> **ProviderName**: this is VERY important. When using MySql db use "MySql.Data.MySqlClient", when using SqlServer use "System.Data.SqlClient".