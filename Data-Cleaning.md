Every new Blood Test contains different information.

It contains metadata about the blood itself (e.g. the blood type), about the test (e.g. when the blood was donated) and about the person (e.g. male or female).

Each Blood Test also contains the blood components values (e.g. hemoglobin) which is the whole point of analyzing blood in the first place.

Now, most components are numeric values (float), however some components also have string values (e.g. HIV COMBO) such as positive, negative etc.

Hence the following structure: 

**Blood Test > Metadata, Values**

As the name suggests Metadata is all about extra information or context.

**Metadata > Blood, Test, Person**
 
And the actual blood values. 

**Values > Numeric, Non-numeric**


Let's now better understand what we can consider as Metadata and what we consider as Values. This will help us have a crystal-clear view of what data to analyze, what data to leave out, what to do with what, and eventually have predictable data types to work with during development - regardless of user input. 


### Columns behavior - Metadata
There's a level of flexibility to how features/columns are called. While the developer will _always_ use `blood_type`, the user might a column called type blood, blood type, Type Blood etc.

As long as the difference is minor, thus there's only some extra whitespacing, an underscore or hyphen, it will read the column correctly. Thus, all of the following will work. The same applies for all other Metadata columns. These are all ok:
`blood type ` \
`BloodType` \
`blood Type` \
`  Blood-type` \
etc.

### Columns behavior - Values
With Values the situation is more strict. You need to type in **exactly** the component you mean, either in short or full name. Why? Because the software cannot recognize if that was a mistake, or if it's a new blood component. 

Spelling WBCF instead of `WBC` can mean two completely different things. Instead, if the software finds White Blood Cells, it's ok because it can recognize it. The software will _only_ read columns it knows and leave out the rest. 

Thus, whatever blood component was mispelled will be automatically be left out because it cannot find a corresponding component. Thus, before starting any analysis, make sure that all the data has been loaded correctly.


# Metadata

## Blood Metadata


| Features / Columns      |
| -------                 | 
| blood_type              | 
| rh_phenotype            |  
| kell_antigen            |  


## Test Metadata

| Features / Columns    |
| -------               | 
| date_test             | 
| id_test               |
| num_test              |  


## Person Metadata

| Features / Columns      |
| -------                 | 
| sex                     |  





# Values

As you can clearly see, numeric Blood Values consitute the majority of our data, and it's pretty much what any blood test is all about. 

Numeric



Non-numeric





