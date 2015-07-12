 Some go-bys on accessing information in the Staphopia tables.

### Finding samples by name

    SELECT id,strain from samples_sample WHERE sample_tag LIKE 'SRX004728';
    id   |                   strain                    
    -------+---------------------------------------------
    10912 | Staphylococcus aureus subsp. aureus 65-1119

### Looking up the variant call id

    SELECT * from analysis_variant WHERE sample_id = 10912;
      id   | sample_id | version_id 
    -------+-----------+------------
     10911 |     10912 |         29
