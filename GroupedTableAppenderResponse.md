This Response type is used to group Extended Events, calculate aggregations and merge the data to a database table. The events are temporarily stored in memory before being written to the database at regular intervals.

The target table can be created manually upfront or you can let the `GroupedTableAppenderResponse` create a target table based on the attribute `OutputColumns`. The columns of the target table and the fields/actions of the events are mapped by name (case-insensitive).

## Properties
`GroupedTableAppenderResponse` is derived from `TableAppenderResponse`, which means that it inherits all its properties from that class. See the [wiki page of TableAppenderResponse](https://github.com/spaghettidba/XESmartTarget/wiki/TableAppenderResponse) for a detailed description of the available properties.

* `List<string>` **OutputColumns**: Specifies the list of columns to output from the events.<BR>**Aggregation columns** are supported: specify a column with the syntax `Expression AS ColumnName`. Expression must be an aggregate expression (example: `MAX(collection_time) AS last_occurrence`).
Make sure that the alias name used in column expressions doesn't match the name of any existing field or action from the event, otherwise you'll get an error. For instance, `MAX(collection_time) AS collection_time` will not work.

## Aggregates
`GroupedTableAppenderResponse` supports the following aggregates:
* `MIN(column)`
* `MAX(column)`
* `AVG(column)`
* `COUNT(column)` is supported, while `COUNT(*)` is **NOT** supported
* `SUM(column)`

## Merge behavior
`GroupedTableAppenderResponse` tried to aggregate the data in memory before writing it to the target table. It uses all non-aggregate columns as GROUP BY clause and uses the same columns to match any existing rows in the target table.

The aggregate columns are updated (if matched) according to the aggregate type, in the following way:
* `MIN(column)` - the column is updated to the new value if it is < the existing value
* `MAX(column)` - the column is updated to the new value if it is > the existing value
* `AVG(column)`  - the column is updated to `(new value + existing value) /2`. This is totally incorrect, but there is really no way to calculate the average when some data is already aggregated.
* `COUNT(column)` - the column is updated to `(new value + existing value)`
* `SUM(column)` - the column is updated to `(new value + existing value)`

## Example
Here is an example .json file to capture logon events and group them by database name, then calculate `MIN/MAX/COUNT` on `collection_time`. The data is then written to the target table `loginaudit` and merged with new data every 10 seconds. The result is the first/last logon date for each database, with the count of the logon events by database.

```json
{
    "Target": {
        "ServerName": "MyServer",
        "SessionName": "loginaudit",
        "FailOnProcessingError": false,
        "Responses": [
            {
                "__type": "GroupedTableAppenderResponse",
                "ServerName": "MyServer",
                "DatabaseName": "xedemo",
                "TableName": "loginaudit",
                "AutoCreateTargetTable": true,
                "UploadIntervalSeconds": 10,
                "Events": [
                    "login"
                ],
                "OutputColumns": [
                    "database_name",
                    "MIN(collection_time) AS firstseen", 
                    "MAX(collection_time) AS lastseen", 
                    "COUNT(collection_time) AS logoncount" 
                ]
            }
        ]
    }
}
```

The output looks like this:

| database_name |        firstseen        |        lastseen         | logoncount |
|---------------|-------------------------|-------------------------|------------|
| XEDemo        | 2018-09-27 11:46:43.423 | 2018-09-27 12:21:24.427 |        220 |
| master        | 2018-09-27 11:48:15.847 | 2018-09-27 12:18:19.107 |         15 |
| msdb          | 2018-09-27 11:50:00.830 | 2018-09-27 12:20:01.193 |         16 |
| master        | 2018-09-27 11:50:00.883 | 2018-09-27 12:20:01.060 |          4 |
| distribution  | 2018-09-27 11:50:00.890 | 2018-09-27 12:20:01.163 |          4 |
| msdb          | 2018-09-27 11:50:00.913 | 2018-09-27 12:20:01.200 |          8 |
| master        | 2018-09-27 11:57:10.723 | 2018-09-27 12:03:29.763 |         17 |
| master        | 2018-09-27 11:57:31.957 | 2018-09-27 11:57:39.767 |          4 |
| master        | 2018-09-27 11:57:32.243 | 2018-09-27 11:57:32.243 |          1 |
| master        | 2018-09-27 11:57:32.367 | 2018-09-27 11:57:33.307 |          2 |
| master        | 2018-09-27 11:57:33.327 | 2018-09-27 11:57:33.327 |          1 |
| master        | 2018-09-27 11:57:33.477 | 2018-09-27 11:57:33.477 |          2 |
| msdb          | 2018-09-27 12:01:42.050 | 2018-09-27 12:01:42.050 |          1 |