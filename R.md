```sql
USE HydroPoC;
DROP PROCEDURE IF EXISTS getSensorData;
GO
CREATE PROCEDURE getSensorData @time BIGINT, @interval SMALLINT, @sensor NVARCHAR(200)
    AS
        BEGIN
            DECLARE @end BIGINT = CAST(DATEDIFF(s, '1970-01-01 00:00:00.000', CAST(SYSDATETIME() AS NVARCHAR(200))) AS BIGINT);
            DECLARE @start BIGINT = @end - @time;
            EXECUTE sp_execute_external_script @language = N'R'
                , @script = N'OutputDataSet <- InputDataSet
                print(class(OutputDataSet))
                    OutputDataSet <- as.data.frame(summary(OutputDataSet[sensor]))'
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
            RETURN;
        END;
        GO
EXEC getSensorData @time = 300000, @interval = 30, @sensor = 'temperature_air';