# Attributes that could be added
_For info on variations of information and further info see wikipage on characteristics and structure!_

**protected String doi**;document object identifier

**protected int crgID**; 
or other unique ID to refer to the study. This might be added from an external source, most likely the groups trial register (Access database with unique IDs for each study. This could be archieved by linking the 2 databases)

**multicentre**
boolean, take from trial design and countries list

**SexFemales**
String since it could be percentages

**sexMales**
String since it could be percentages

**Duration of trial** 
-> could be taken from subgroups(with care, because different subgroups have different durations of intervention. This attribute represents the whole trials length! Durations for each outcome are stored in outcome object) and/or characteristics of included studies table (Methods) 
Should be there as 2 attributes -> prose and cleaned

**Allocation** 
-> from Methods prose of included studies table. can be verified or extracted also from risk of bias table. this would be more precise. 
Should be there as 2 attributes -> prose and cleaned

**Design**
until now, trial design is 3 separate boolean. Enum could make more sense here.

**Blinding**
-> methods or possibly also participants section of characteristics table prose. With support of risk of bias table, similar to "allocation"
Should be there as 2 attributes -> prose and cleaned

**Setting**
-> From prose, 
Should be there as 2 attributes -> prose and cleaned.from char of included studies table. Cleaned could be Enum -> inpatients, outpatients, in- and outpatients, not clear.


**Sex:**
How many males/ Females. Make 2 attributes, cleaned and prose. Think about how the cleaned attribute should look like, e.g. should it say female or wom[ae]n? saying only female and male could be less complicated
Should be there as 2 attributes -> prose and cleaned

**Boolean rct**
that gives info on whether this trial is an RCT. info could be derived from trial design or prose. Need more info whether all paralell/crossover and factorial designs are RCTs

**Diagnosis:**
to be analysed.Could use some specific regexes for cleaning
Should be 3 attributes, cleaned diagnosis, cleaned assesment criteria and prose
String[] with all cleaned diagnosis and eventually number of parients with the specific diagnosis, String[] with diagnostic criteria (e.g. DSM OR ICD version)

**History:**
to be analysed. mean age of onset or other info on history of disease. cleaning migh be hard

**Characteristics of included participants**
->to be analysed. one precise prose String might make sense here, variation might be too big . some cleaning regex could be applied anyway, but we need to know exactly for what to screen and what to change

**Characteristics of excluded participants:**
same as characteristics of included

**Number of participants:** 
int n. to be analysed.  beware that analysed numbers for each outcome may vary and not add up. therefore try to extract this number anyway from prose

Other outcome objects to be stored in the outcome list: **O-E and variance, Generic Inverse Variance, Other Data**