This Response type executes a T-SQL command against a target database whenever an event is recorded.

## Properties

* `string` **ServerName**: Name of the target SQL Server instance

* `string` **UserName**: User name to use for SQL Server authentication. When blank, Windows authentication will be used instead.

* `string` **Password**: Password for SQL Server authentication. Only needed when User Name is specified.

* `string` **DatabaseName**: Name of the initial catalog to connect to. Statements will be replayed by changing database to the same database where the event was originally captured, so this property only controls the initial database to connect to.

* `string` **TSQL**: The T-SQL command to execute. This string can contain placeholders for properties taken from the events. Placeholders are in the form `{PropertyName}`, where PropertyName is one of the fields or actions available in the Event object. 