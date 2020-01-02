# All focus lengths for every lens
```sql
select * from (select focallength,lens, count(*) as cnt from Image
   group by focallength,lens
   order by focallength asc,cnt desc,lens asc) 
where cnt >= 0
```
# Number of photos for every lens
```sql
select lens,cnt
from (
       select lens, count(*) as cnt from Image group by lens having cnt > 1 and lens is not null
     )
order by cnt desc
```
# Most used focus length (with crop factor!)
```sql
select  realfocuslength, count(*) as cnt from (
	select i.focalLength * c.cropfactor as realfocuslength, i.focalLength  from Image i join Camera c on i.Camera = c.id
) group by realfocuslength order by cnt desc
```
# Focus length grouped in 5mm intervals
7mm is rounded to 5mm and 8mm is rounded to 10mm.
```sql
select focallength || ' mm' as focalLength, count(*) as Count from (
	select cast(round(focallength/5.0)*5 as INT) as focallength from image
	) group by focallength order by Count DESC
```
# Focus length grouped in 5mm intervals (with crop factor)
7mm is rounded to 5mm and 8mm is rounded to 10mm.
```sql
select  realfocuslength, count(*) as cnt from (
                                                  select cast(round(i.focalLength * c.cropfactor/5.0)*5 as INT) as realfocuslength, i.focalLength  from Image i join Camera c on i.Camera = c.id
                                              ) group by realfocuslength order by cnt desc
```


# Most used focal length (ignoring crop factor)
```sql
select focallength || ' mm' as lensFocalLength
 count(*) as images
 from Image i left join Camera c on i.camera = c.id group by lensFocalLength order by Images DESC limit 10
```

# Used lens for a specific camera per month
```sql
select strftime('%Y', captureDate) as year, strftime('%m', captureDate) as month, lens, count(*) as cnt
from Image i
where i.camera in (select id from Camera where model like "%**<CAMERA MODEL>**")
  and year = '2018'
group by year, month, lens
order by year DESC, month DESC, cnt DESC, lens ASC
```

# Grouped by ISO speed rating
```sql
select iso as ISO, count(*) as 'Number of pictures'
from Image
group by ISO
```

# Aperture (with crop factor)
```sql
select round(i.av*c.cropfactor,1) as Blende, count(*) as "Anzahl Bilder" from Image i join Camera c on i.camera = c.id
group by Blende
```