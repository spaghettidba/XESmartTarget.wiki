This Response type is used to group Extended Events, calculate aggregations and merge the data to a database table. The events are temporarily stored in memory before being written to the database at regular intervals.

The target table can be created manually upfront or you can let the `GroupedTableAppenderResponse` create a target table based on the attribute `OutputColumns`. The columns of the target table and the fields/actions of the events are mapped by name (case-insensitive).

## Properties
`GroupedTableAppenderResponse` is derived from `TableAppenderResponse`, which means that it inherits all its properties from that class. See the [wiki page of TableAppenderResponse](https://github.com/spaghettidba/XESmartTarget/wiki/TableAppenderResponse) for a detailed description of the availableb properties.

* `List<string>` **OutputColumns**: Specifies the list of columns to output from the events.<BR>**Aggregation columns** are supported: specify a column with the syntax `Expression AS ColumnName`. Expression must be an aggregate expression (example: `MAX(collection_time) AS last_occurrence`).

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
