### Accessing the database through terminal.
You can access Staphopia's database through the Django command *dbshell*.

# Step 1: Login into Merlin
Using your terminal of choice ssh into *merlin.genetics.emory.edu'

    ssh rpetit@merlin.genetics.emory.edu

# Step 2: Navigate to staphopia.com repository

    cd /staphopia/ebs/staphopia.com/

# Step 3: Execute the dbshell command
From the staphopia.com repository, execute the following command. After execution, a password prompt will appear. Use the following password to login into the database: **ca1e0a1ac201e4**.  

*__Disclaimer:__ This password is only for the local instance of staphopia (not www.staphopia.com or dev.staphopia.com), but you still have full permissions to execute all SQL statements.* 

    python manage.py dbshell
    # Password prompt, enter the following password: ca1e0a1ac201e4

# Step 4: Execute SQL queries
You will now have full access to execute SQL queries against the Staphopia database.

# Django Models to SQL tables
Django's has apps then those apps have models which have model fields. Using this feature Django creates tables based on the app and model. Django's ORM would convert the following App and its Models to look like the following:

    # Django App
    AppName
       - ModelForBigData
       - ModelForSmallData

    # SQL tables
    appname_modelforbigdata
    appname_modelforsmalldata



# Example: Accessing the Variant tables
At the moment all tables related to variant analysis are included in the [analysis app](https://github.com/rpetit3/staphopia.com/tree/master/analysis). In this folder there is a [models.py](https://github.com/rpetit3/staphopia.com/blob/master/analysis/models.py) file. This file houses all the models for the app as separate Python classes.


    class VariantAnnotation(models.Model):

        """ GenBank annotations of a reference genome. """

        reference = models.ForeignKey('VariantReference', on_delete=models.CASCADE)
        locus_tag = models.CharField(max_length=24)
        protein_id = models.CharField(max_length=24)
        gene = models.CharField(max_length=12)
        db_xref = models.TextField()
        product = models.TextField()
        note = models.TextField()

With the above class, you could execute the following SQL queries:
 
    SELECT * FROM analysis_variantannotation WHERE gene='mecA';
    SELECT gene FROM analysis_variantannotation;
    SELECT locus_tag FROM analysis_variantannotation WHERE id > 100;
    SELECT gene FROM analysis_variantannotation LIMIT 10;

A few notes:

1. Unless a primary key is explicitly stated in the model class, all primary keys are stored in an **id** field.
2. All foreign keys have **_id** appended to the field name. See example below.

---

    # Example reference above
    reference = models.ForeignKey('VariantReference', on_delete=models.CASCADE) 
   
    # In the database the reference field would be accessed like so:
    SELECT reference_id FROM analysis_variantannotation WHERE gene='mecA'
