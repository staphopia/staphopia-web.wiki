### Top Sequencing Centers
Returns the sequencing center and count of samples.

###### Function Code

```
CREATE OR REPLACE FUNCTION top_sequencing_centers(_limit int)
    RETURNS TABLE (
        sequencing_center   text,
        count   bigint
    ) AS $func$
BEGIN

   RETURN QUERY
   SELECT s.sequencing_center, count(s.sequencing_center) 
   FROM sample_metadata s
   GROUP BY s.sequencing_center 
   ORDER BY count DESC
   LIMIT _limit;

END
$func$  LANGUAGE plpgsql;
```

###### Example Usage

```
select * from top_sequencing_centers(NUMBER_OF_ENTRIES_TO_RETURN);
```

Return top 10 sequencing centers
```
staphopia=> select * from top_sequencing_centers(10);
    sequencing_center     | count
--------------------------+-------
 SC                       | 17237
 BI                       |  5106
 UNIVERISTY OF OXFORD     |  1127
 Emory University         |   216
 TGEN-NORTH               |   115
 UNIMELB                  |    83
 TGEN                     |    79
 University of Melbourne  |    59
 UBC                      |    49
 University of Washington |    46
(10 rows)
```

Return the top sequencing center
```
staphopia=> select * from top_sequencing_centers(1);
 sequencing_center | count
-------------------+-------
 SC                | 17237
```