

There are five data tables represented internally. Information about the original study and data providers is stored in *study*, the location and other notes about the sample site are in *field*, information about any treatments applied to the sample are in *treatment*, information about the measurements taken are in *measurement*, and finally the values of those measurements are in *sample*. 

Following our initial example above we would expect the following dataframes:

*study*

dataset_name | curator_name | curator_organization
-------------|--------------| --------------------
Rural urban divide | Mary Null | Money Pot 

*field*

fieldID | site_name | lat | lon | observation_date | biome | profile_name 
--------|--|----------|-----------|------|-------|--------------
1 | Super secret site | 45.65 | -69.65 | 2012-07-21 | aquatic | sediment_10
2 | Super secret site | 45.65 | -69.65 | 2012-07-21 | aquatic | sediment_30
3 | Town square | 40.75 | -73.98 | 2000-01-01 | urban | NA

*treatment*

treatmentID | method
------------|-------
1           | left on shelf for (yrs):10

*measurement*

measureID | var | method | unit
----------|-----|--------|-----
1         | soc | lab method 4 | g cm-3
2         | soc | lab method 6 | mg cm-3
3         | bd_sample | NA     | g cm-3
4         | pH   | NA      | NA

*sample*

 fieldID | treatmentID | measureID | value | sigma 
---------|-------------|-----------|-------|-------
 1       | NA          | 1         | 0.3   | 1.2   
 2       |  NA         | 1         |  0.1  | 2 
 1       | 1           | 2         |   0.3 | 1.2 
 1       | NA          | 3         | 1  | NA
 2       | NA          | 3         |1.02 | NA
 1       | 1           | 3         | 0.5  | NA
 1       | NA          | 4         | 7 | NA
 2       | NA          | 4         |3 | NA
 1       | 1           | 4         | 7  | NA