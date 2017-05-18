# Functions

[snp_counts](#snp_counts)

[top_sequencing_centers](#top_sequencing_centers)

[top_sequence_types](#top_sequence_types)

[sccmec_status_by_st](#sccmec_status_by_st)

---

### snp_counts
Compare SNP counts of all samples against a subset of samples

###### Function Code

```

CREATE OR REPLACE FUNCTION snp_counts(_sample_array int[])
    RETURNS TABLE (
        snp_id   int,
        all_count   int,
        subset_count   bigint
    ) AS $func$
BEGIN

   RETURN QUERY
   SELECT c.snp_id, c.count, t.count_snp 
   FROM variant_snpcounts c 
   RIGHT JOIN (SELECT v.snp_id, count(v.snp_id) AS count_snp 
               FROM variant_tosnp v
               WHERE sample_id = ANY(_sample_array)
               GROUP BY v.snp_id) t
   ON t.snp_id=c.snp_id;

END
$func$  LANGUAGE plpgsql;

```

###### Example usage

```
select * from snp_counts(ARRAY(x,y,z,...));
```

Compare SNP counts of ST5 samples

```
SELECT * from snp_counts(
    (SELECT array(SELECT ("sample_id") 
                  FROM mlst_srst2 
                  WHERE st_stripped=5 and is_exact=True)
    )
);
```

---

### top_sequencing_centers
Returns the sequencing center and count of samples.

###### Function Code

```
CREATE OR REPLACE FUNCTION top_sequencing_centers(_published boolean default FALSE)
    RETURNS TABLE (
        sequencing_center   text,
        count   bigint
    ) AS $func$
BEGIN
   IF _published = TRUE THEN
        RETURN QUERY
        SELECT cn.name, count(cn.name) as center_count
        FROM ena_centernames cn
        RIGHT JOIN (
            SELECT s.center_name
            FROM ena_experiment s
            WHERE s.experiment_accession IN (
                SELECT DISTINCT p.experiment_accession FROM ena_topublication p
            )
        ) sm
        ON sm.center_name=cn.ena_name
        GROUP BY cn.name
        ORDER BY center_count DESC;
   ELSE
       RETURN QUERY
       SELECT cn.name, count(cn.name) as center_count
       FROM ena_centernames cn
       RIGHT JOIN (SELECT s.center_name
                   FROM ena_experiment s) sm
       ON sm.center_name=cn.ena_name
       GROUP BY cn.name
       ORDER BY center_count DESC;
   END IF;

END
$func$  LANGUAGE plpgsql;
```

###### Example Usage

```
select * from top_sequencing_centers();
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

---

### top_sequence_types

###### Function Code

```
CREATE OR REPLACE FUNCTION top_sequence_types(_limit int default 10, _published boolean default FALSE)
    RETURNS TABLE (
        sequence_type   int,
        count   bigint
    ) AS $func$
BEGIN
    IF _published = TRUE THEN
        RETURN QUERY
        SELECT m.st_stripped, count(m.st_stripped)
        FROM mlst_srst2 m
        WHERE is_exact=True AND sample_id IN (SELECT id FROM sample_sample WHERE is_published=TRUE)
        GROUP BY st_stripped 
        ORDER BY count DESC 
        LIMIT _limit;
    ELSE
        RETURN QUERY
        SELECT m.st_stripped, count(m.st_stripped)
        FROM mlst_srst2 m
        WHERE is_exact=True 
        GROUP BY st_stripped 
        ORDER BY count DESC 
        LIMIT _limit;
    END IF;

END
$func$  LANGUAGE plpgsql;
```

### sccmec_status_by_st

###### Function Code

```
CREATE OR REPLACE FUNCTION sccmec_status_by_st(_sequence_type int)
    RETURNS TABLE (
        sample_tag   text,
        st   int,
        meca_coverage   decimal,
        is_exact   boolean
    ) AS $func$
BEGIN

    RETURN QUERY
    SELECT DISTINCT ON (sa.id) 
        sa.sample_tag, m.st_stripped as st, s.meca_total, m.is_exact
    FROM mlst_srst2 m
    LEFT JOIN sccmec_coverage s
    ON m.sample_id=s.sample_id
    LEFT JOIN sample_metadata sa
    ON m.sample_id=sa.id
    WHERE m.st_stripped=_sequence_type;

END
$func$  LANGUAGE plpgsql;
```

### Illumina Total By Year
```
CREATE OR REPLACE FUNCTION illumina_by_year()
    RETURNS TABLE (
        year   int,
        total   bigint
    ) AS $func$
BEGIN
    RETURN QUERY
    select (first_year :: int), count(first_year) 
    from (
        select extract(year from date(first_public)) AS first_year
        from ena_run 
        where experiment_accession IN (
            SELECT experiment_accession 
            from ena_experiment 
            where instrument_platform='ILLUMINA'
        )
        order by first_year
    ) AS first_year 
    group by first_year;
END
$func$  LANGUAGE plpgsql;
```


### Published Illumina By Year
```
CREATE OR REPLACE FUNCTION published_illumina_by_year()
    RETURNS TABLE (
        year   int,
        total   bigint
    ) AS $func$
BEGIN
    RETURN QUERY
    select (first_year :: int), count(first_year) 
    from (
        select extract(year from date(first_public)) as first_year
        from ena_run 
        where experiment_accession IN (
            SELECT experiment_accession 
            from ena_experiment 
            where instrument_platform='ILLUMINA' AND experiment_accession IN (
                SELECT distinct experiment_accession 
                from ena_topublication
            )
        )
        order by first_year
    ) as first_year 
    group by first_year;
END
$func$  LANGUAGE plpgsql;
```

### Cluster Counts
CREATE OR REPLACE FUNCTION cluster_counts(_sample_array int[])
    RETURNS TABLE (
        cluster_size   bigint,
        count   bigint
    ) AS $func$
BEGIN

    RETURN QUERY
    SELECT r.cluster_size, count(r.cluster_size)
    FROM (
        SELECT count(cluster_id) AS cluster_size
        FROM (
            SELECT g.sample_id, g.cluster_id
            FROM gene_features g
            WHERE sample_id = ANY(_sample_array) AND "is_tRNA"=FALSE AND "is_rRNA"=FALSE
            GROUP BY sample_id, cluster_id
        ) t
        GROUP BY cluster_id
    ) r
    GROUP BY r.cluster_size
    ORDER by r.cluster_size ASC;

END
$func$  LANGUAGE plpgsql;
