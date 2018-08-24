## MS SQL Server Installation

1. Download and install MS SQL Server express from the [official website](https://www.microsoft.com/en-us/sql-server/sql-server-editions-express). Skip this step if you already have it installed. During the installation:
    1. Choose **Custom** installation type
    1. Select **New SQL Server stand-alone installation or add features to an existing installation** option.
    1. During installation steps choose **Mixed Mode (SQL Server authentication and Windows authentication)**. Remember password for **sa** user.
      ![sql-server-setup-auth-mode](images/sql-server-setup-auth-mode.png)
    1. Finish MS SQL Server installation.
1. Install SQL Server Management studio by either clicking **Install SQL Server Management tools** in the installation wizard or by downloading this software from the [official site](https://docs.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms?view=sql-server-2017).
![mssql-install-tools](images/mssql-install-tools.png)

Now, after we have MS SQL Server and SQL Server Management studio installed, we need to enable access to SQL Server via TCP/IP connections. This option is turned off by default, so we need to enable it.

1. Run SQL Server Configuration manager and enable TCP/IP protocol.
1. Double click on TCP/IP protocol would open its properties page. On this page:
    1. Make IP4 active.
    1. Turn off **TCP Dynamic ports** by clearing this field value
    1. Set **TCP port** value to 1433 in IPAll section.
      ![mssql-network-configuration](images/mssql-network-configuration.png)

You might need to configure Windows firewall as well, to make the connection possible. However, in default firewall configuration this is not required.

[next →](Northwind-Application-Overview)