# Step 1- Create a SQL Server load table
<pre>
USE [FailedLogins]
GO

SET ANSI_NULLS ON
GO

SET QUOTED_IDENTIFIER ON
GO

CREATE TABLE [dbo].[XE_Trace_Load](
	[Timestamp] [DATETIME2](7) NULL,
	[Server_Instance_Name] [VARCHAR](100) NULL,
	[error_number] [VARCHAR](25) NULL,
	[client_hostname] [VARCHAR](50) NULL,
	[client_app_name] [VARCHAR](100) NULL,
	[database_name] [VARCHAR](255) NULL,
	[username] [VARCHAR](100) NULL,
	[severity] [INT] NULL,
	[message] [VARCHAR](512) NULL
) ON [PRIMARY]
GO

</pre>
