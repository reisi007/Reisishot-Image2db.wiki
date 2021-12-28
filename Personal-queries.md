# These queries exclude Canon Powershots

## Grouped by ISO speed rating
```sql
SELECT iso AS iso, COUNT(*) AS 'Number of pictures'
FROM image
WHERE camera IN (SELECT id
                 FROM camera
                 WHERE model NOT LIKE '%Power%'
                   AND model NOT LIKE 'realme%')
GROUP BY iso
```