```sql
USE HydroPoC;
DROP PROCEDURE IF EXISTS getSensorHistoryData;
GO
CREATE PROCEDURE getSensorHistoryData @time BIGINT, @interval SMALLINT, @sensor NVARCHAR(200)
    AS
        BEGIN
            DECLARE @end BIGINT = CAST(DATEDIFF(s, '1970-01-01 00:00:00.000', CAST(SYSDATETIME() AS NVARCHAR(200))) AS BIGINT);
            DECLARE @start BIGINT = @end - @time;
            EXECUTE sp_execute_external_script @language = N'R'
                , @script = N'OutputDataSet <- InputDataSet
                    measured = get(sensor, OutputDataSet)
                    print(measured)
                    min <- min(get(sensor, OutputDataSet))
                    max <- max(get(sensor, OutputDataSet))
                    median <- median(get(sensor, OutputDataSet))
                    min_row <- OutputDataSet[OutputDataSet[sensor] == min, ]
                    max_row <- OutputDataSet[OutputDataSet[sensor] == max, ]
                    min_timestamp <- sort(c(min_row$timestamp))[c(1)]
                    max_timestamp <- sort(c(max_row$timestamp))[c(1)]
                    OutputDataSet <- data.frame(
						min = min,
						max = max,
						median = median
					)'
                , @input_data_1 = N'SELECT *
                    FROM
                        (
                            SELECT *, ROW_NUMBER() OVER (ORDER BY timestamp) AS rownum
                            FROM sensordata
                            WHERE timestamp BETWEEN @start AND @end
                        )
                    AS t
                    WHERE t.rownum % @interval = 0
                    ORDER BY t.timestamp;'
                , @params = N'@end BIGINT OUTPUT, @start BIGINT OUTPUT, @interval SMALLINT OUTPUT, @sensor NVARCHAR(200) OUTPUT'
                , @end = @end
                , @start = @start
                , @interval = @interval
                , @sensor = @sensor
                WITH RESULT SETS(
                    (
					    [min] DECIMAL,
					    [max] DECIMAL,
					    [median] DECIMAL,
					    [measured] DECIMAL
                    )
                );
            RETURN;
        END;
        GO
EXEC getSensorHistoryData @time = 1655992181973, @interval = 30, @sensor = 'co2_level';';