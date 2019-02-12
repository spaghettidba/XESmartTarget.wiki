This Response type is used to write Extended Events to a CSV file on disk. 

## Properties

* `string` **OutputFile**: Path to the output file.

* `bool` **Overwrite**: When `true`, XESmartTarget will overwrite any existing file.

* `List<string>` **OutputColumns**: Specifies the list of columns to output from the events. XESmartTarget will capture in memory and write to the target table only the columns (fields or targets) that are present in this list. Fields and actions are matched in a case-sensitive manner.<BR>**Expression columns** are supported too: specify a column with `ColumnName AS Expression` to add an expression column (Example: `Total AS Reads + Writes`)

## Example

Here is an example file that uses `CsvAppenderResponse`:

```JSON
{
    "Target": {
        "ServerName": "MyServer",
        "SessionName": "SomeSession",
        "Responses": [
            {
                "__type": "CsvAppenderResponse",
                "OutputFile": "c:\\temp\\output.csv",
                "OverWrite": "true",
                "OutputColumns": [
                    "database_name",
                    "collection_time",
                    "batch_text"
                ]
            }
        ]
    }
}
```