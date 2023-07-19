###  Assumptions
1. In each test, there are specific features / columns for metadata or other information. Except for these columns, ALL other columns are for blood values
2. ALL these columns for blood values are numerical, integer or float
3. Be mindful when using pandas series or normal python lists. You need to specify that to the function concerned. 


# Tests
We call blood tests (or results) where we see our blood values. The one our laboratory or doctor hand us over.

This protocol defines how to work with this data.


**Non-blood features (metadata)** \
\
`id_test`   = id of this test  \
`date_test` = when the blood was donated (not when the test was delivered)               \
`num_test`  = sequential number of your personal donations                \
\
Provides information about each blood test. Not to be analyzed, it's just metadata



**Blood features** \
By specifying what are metadata or informative features, the remaining features are automatically treated as blood values.



# Reference scale

We can say that a blood value is high or low only based on a reference scale. \
\
`comp_short` = shortened version of the blood component. LYMPH, PLT, WBC etc.	\
`comp_long`  = long version of the blood component. Lymphocites, platelets, white blood cells etc. \
`measure`    = in what scale the component gets measured. 10^6/μl, mg/dl, μg/dl etc.	\
`min`	     = minimum value for this component    \
`max`        = maximum value for this component    \ 

# Components map

| Component (short)     |  Component (long)   |
|--                     |--                   |
| WBC                   | White Blood Count
| BC                    | Blood Count
| HGB                   | Hemoglobin
| HCT                   |
| MCV                   |
| MCH                   |
| MCHC                  |
| PLT                   |
| NEUT                  |
| LYMPH                 |
| EOS                   |
| chol                  |
| ALT                   |
| AST                   |
| creat                 |
| trigl                 |
| prot_tot              |
| ser_iron              |

We can use different to . LYMPH refers to lymphocites, WBC is White Blood Cells etc.





# Component




