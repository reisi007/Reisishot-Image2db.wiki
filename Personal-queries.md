# These queries exclude Canon Powershots

## Grouped by ISO speed rating
```sql
select iso as ISO, count(*) as 'Number of pictures'
from Image
where camera in (select id
                 from Camera
                 where model NOT LIKE '%Power%')
group by ISO
```