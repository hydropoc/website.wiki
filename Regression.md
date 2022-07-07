```sql
USE HydroPoC;
--PARTITION gruppiert nur alle gleichen Werte in einer Spalte. Sobald sich der Wert ändert, beginnt neue Pratition!
--LAG wählt vorherige Spalten
--LEAD wählt nachfolgende Spalten
DECLARE @groupSize TINYINT = 4;
WITH RESULTS AS (
    SELECT temperature_air,
        RowID = Row_Number() OVER(ORDER BY timestamp)
    FROM sensordata
)
SELECT *, RowID, GroupID = (RowID -1) / @groupSize +1
FROM RESULTS;