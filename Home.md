# Welcome to the ThesisCode wiki!
## Todos
### Trial Object
 
  protected String doi;document object identifier
  
	protected int crgID; unique ID to refer to the study
  
  For info on varioations of information and further info see characteristics file!
  
  Duration of trial -> could be taken from subgroups, characteristics of included studies table (Methods) Should be there as 2      attributes -> prose and cleaned
  
  Allocation -> from Methods prose of included studies table. can be verified or extracted also from risk of bias table. this would be more precise
  
  Blinding -> methods or possibly also participants prose. With support of risk of bias table, see "allocation"
  
  Patients -> in or outpatients? or both?  From prose
  
  Sex : How many males/ Females. Make 2 attributes, cleaned and prose. Think about how the cleaned attribute should look like, e.g. should it say female or wom[ae]n? female could be less complicated
  
  Boolean that gives info on whether this trial is an RCT. info could be derived from trial design or prose. Need mor info whether all paralell/crossover and factorial designs are RCTs 
  
  Other outcome objects to be stored in the outcome list: 
  O-E and variance
  Generic Inverse Variance
  Other Data
