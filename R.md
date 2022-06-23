```sql
USE HydroPoC;
DECLARE @start1 BIGINT = CAST(DATEDIFF(s, '1970-01-01 00:00:00.000', CAST(SYSDATETIME() AS NVARCHAR(200))) AS BIGINT);
DECLARE @end1 BIGINT = (CAST(DATEDIFF(s, '1970-01-01 00:00:00.000', CAST(SYSDATETIME() AS NVARCHAR(200))) AS BIGINT) -86400) ;
EXECUTE sp_execute_external_script @language = N'R'
    , @script = N'OutputDataSet <- InputDataSet;
        print(mean(c(OutputDataSet$temperature_water)));
        print(start-end); print(end);'
    , @input_data_1 = N'SELECT *
        FROM
            (
                SELECT *, ROW_NUMBER() OVER (ORDER BY timestamp) AS rownum
                FROM sensordata
                WHERE timestamp BETWEEN 1 AND @end
            )
        AS t
        WHERE t.rownum % 1 = 0
        ORDER BY t.timestamp;'
    ,@params = N'@start BIGINT OUTPUT, @end BIGINT OUTPUT'
    ,@start = @start1
    ,@end = @end1
    WITH RESULT SETS(
        (
            [ID] INT NOT NULL,
            [temperature_water] DECIMAL NOT NULL,
            [temperature_air] DECIMAL NOT NULL,
            [humidity] DECIMAL NOT NULL,
            [co2_level] DECIMAL NOT NULL,
            [ph_value] DECIMAL NOT NULL,
            [ec_value] DECIMAL NOT NULL,
            [swimmer_1] INT NOT NULL,
            [swimmer_2] INT NOT NULL,
            [swimmer_3] INT NOT NULL,
            [timestamp] BIGINT NOT NULL,
            [rownum] INT NOT NULL
        )
    );
`