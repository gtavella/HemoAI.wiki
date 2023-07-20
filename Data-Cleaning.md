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


## Numeric
As you can clearly see, numeric Blood Values consitute the majority of our data, and it's pretty much what any blood test is all about. 


..     | ..      | ..      |  ..
--     | --      | --      | --      
.      |  .      | .       | .



## Non-numeric

..     | ..      | ..      |  ..
--     | --      | --      | --      
.      |  .      | .       | .



# Components map

| short                 |  long                                       |  type
|--                     |--                                           | -- 
| WBC                   | White Blood Count                           | numeric
| BC                    | Blood Count                                 | numeric 
| HGB                   | Hemoglobin                                  | numeric  
| HCT                   | Hematocrit                                  | numeric 
| MCV                   | Mean Corpuscular Volume                     | numeric 
| MCH                   | Mean Corpuscular Hemoglobin                 | numeric 
| MCHC                  | Mean Corpuscular Hemoglobin Concentration   | numeric 
| PLT                   | Platelets                                   | numeric 
| NEUT                  | Neutrophils                                 | numeric 
| LYMPH                 | Lymphocytes                                 | numeric 
| EOS                   | Eosinophils                                 | numeric 
| chol                  | Cholesterol                                 | numeric 
| ALT                   | Alanine Transaminase                        | numeric 
| AST                   | Aspartate Transferase                       | numeric 
| creat                 | Creatinine                                  | numeric 
| trigl                 | Triglycerides                               | numeric 
| prot_tot              | Total protein                               | numeric 
| ser_iron              | Serum iron                                  | numeric 
| anti_HCV	        | Hepatitis C virus Antibodies                | non-numeric
| HCVNAT	        | Nucleic Acid Amplification Testing for HCV  | non-numeric
| HIV_NAT               | Nucleic Acid Amplification for HIV          | non-numeric
| HBV_NAT               | Nucleic Acid Amplification for Hepatitis B virus      | non-numeric
| virology              | screening virology (HBsAg- HCV- HIV- syphilis) | non-numeric
| HIV_COMBO	        |  ?                                           | non-numeric
| anti_syph             | Syphilis Antibodies                         | non-numeric
| HBsAg                 | Hepatitis B surface antigen                  | non-numeric


# Reference scale

My hemoglobin is low - how do you know? You can only know based on the comparison you make between the hemoglobin value and the interval, or range, of the recommended, normal values. We call the latter a _Reference scale_. \

`component`  = long version of the blood component. Lymphocites, platelets, white blood cells etc. \
`measure`    = in what scale the component gets measured. 10^6/μl, mg/dl, μg/dl etc.	\
`min`	     = minimum value for this component    \
`max`        = maximum value for this component    


By default, I will use the Reference scale of my laboratory, where they do my analysis. Here:

Component   |  Measure  | Min       |  Max  
--          | --        | --        | --      
WBC         |  10^3/μl  | 3.70      | 10.00
BC          |  10^6/μl  | 4.06      | 6.00
HGB         |  x g/dl   | 12.00     | 16.50
HCT         |  %        | 37.00     | 50.00
MCV         |  fl       | 80.00     | 98.00
MCH         |  pg       | 26.00     | 31.20
MCHC        |  g/dl     | 31.00     | 36.00
PLT         |  10^3/μl  | 150.00    | 400.00
NEUT        |  %        | 40.00     | 70.00
LYMPH       |  %        | 20.00     | 40.00
EOS         |  %        | 0.00      | 7.00
chol        |  mg/dl    | 0.00      | 239.00
ALT         |  U/L      | 0.00      | 50.00
AST         |  U/L      | 17.00     | 59.00
creat       |  mg/dl    | 0.66      | 1.25
trigl       |  mg/dl    | 0.00      | 200.00
prot_tot    |  g/dl     | 6.30      | 8.30
ser_iron    |  μg/dl    | 37.00     | 158.00



