 Some go-bys on accessing information in the Staphopia tables.

### Finding samples by name

    SELECT id,strain from samples_sample WHERE sample_tag LIKE 'SRX004728';
    id   |                   strain                    
    -------+---------------------------------------------
    10912 | Staphylococcus aureus subsp. aureus 65-1119