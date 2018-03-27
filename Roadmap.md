Classes that contain data are:

## TrialObject 
_-contains info of a single trial, all its outcomes as objects in an outcome list and all references as objects in reference list_

### protected attributes that contain data that the end user needs:

protected String **mainAuthor**; Name of main author 

protected int **year**; year the study was published 

protected String **aauthorYearLetter** = ""; for comparison with MeerKatBE

protected String **revManID**;//ID that ReviewManager uses to refer to the trial

protected String[] **references**; Array that contains all references as single Strings, does probably not need to be protected

protected boolean **crossoverTrial** = false; Is it a crossover trial? Info on trial design

protected boolean **paralellTrial** = false; info on trial design

protected boolean **factorialTrial** = false; see above

protected boolean **otherDesign** = false; see above

protected String **designProse**; this String contains extracted information on trial design before it was analysed and written to cleaned    variables

protected String **designAddedInfo**;sometimes, the prose design String contains additional info. this will be, if sucessful, stored in     here

protected String **countries** = ""; sll countries or the country where this trial was conducted, in alphabetic order

protected String **selectionBiasRandomSequenceJudgement**; Usually contains quotes that the review author extracted from the trial to       justify their judgement of bias on this item

protected String **selectionBiasRandomSequenceBiasRisk**; Can be High, Low or Unclear Risk

protected String **selectionBiasAllocationConcealmentBiasRisk**;

protected String **selectionBiasAllocationConcealmentJudgement**;

protected String **performanceBiasRisk**;

protected String **performanceBiasJudgement**;

protected String **detectionBiasRisk**;

protected String **detectionBiasJudgement**;

protected String **attritionBiasRisk**;

protected String **attritionBiasJudgement**;

protected String **reportingBiasRisk**;

protected String **reportingBiasJudgement**;

protected String **otherBiasRisk**;

protected String **otherBiasJudgement**;

protected String **meerKatCountry**; This displays country list in a diferent format so that its comparable to the MeerKatDB

protected **DichotomousOutcomeObject dobj**;//object that contains data of one outcome. It will be immediately dumped in the outcome list and re-filled with the next outcome 

protected **ContinuousOutcomeObject cobj**;//object that contains data of one outcome. It will be immediately dumped in the outcome list and re-filled with the next outcome 

protected Object **refObject**;/// for one reference, can be of different types. Procedure similar to outcomeObject. 

protected List<Object> **referenceList** = new ArrayList<>(); ///////List that will contain all referenceObjects , 

protected List<Object> **outcomeList** = new ArrayList<>();///array list that will contain all outcome objects and their data

Other attributes are going to be added, see Todo section for more info

### private attributes that are used for extraction and cleaning purposes only

private int breakBiasVerification;

	private Matcher m;

	private Pattern design = Pattern.compile("([Dd]esign)+");

	//parallel

	private Pattern parallelDesign = Pattern.compile("([pP]arallel)+|([Bb]etween\\s[Pp]atient(s)?)+|([Nn]on(-|\\s)[Cc]ross(ed)?-?\\s?[Oo](ver))+");

	private Pattern parallelDesignCleaner = Pattern.compile("([Dd]esign)+|([pP]arallel)+|([Gg]roup(s)?)+|([Ss]tud(y|ies))?+|[:(),.]+");

	//cross over, crossed over, crossover, cross-over, crossed-over + caps variations

	private Pattern crossoverDesign = Pattern.compile("([Cc]ross(ed)?-?\\s?[Oo](ver))+");

	private Pattern crossoverDesignCleaner = Pattern.compile("([Dd]esign)+|([Cc]ross(ed)?-?\\s?[Oo](ver))+|[:(),.]+");

	//factorial, fully crossed + caps variation

	private Pattern factorialDesign = Pattern.compile("(([Ff]actorial)|([Ff]ully\\s[Cc]rossed))+");

	private Pattern factorialDesignCleaner = Pattern.compile("([Dd]esign)+|(([Ff]actorial)|([Ff]ully\\s[Cc]rossed))+|[:(),.]+");

	
	//patterns for beginning/end of strings

	private Pattern beginningEndArray = Pattern.compile("^\\W+|[^\\w)]$"); //All special characters at beginning plus all special characters without closing brackets at end, because of factorial design

	private Pattern beginningEnd = Pattern.compile("^\\W+|\\W+$");	//All special chars at beginning and end

	private Pattern endPunctuationCleanerA = Pattern.compile("([^.!?\"']$)");	//matches when neither .!?"' at end of sentence. 

	private Pattern endPunctuationCleanerB = Pattern.compile("([^!?.][\"'])$");	//need to be applied after other punctuation regex. matches when there is no !?. before "'

	private Element qualityItemsElement;

	Element studyElement;

	private NodeList qualityItemList;

	private NodeList referencesList;

### Private Methods
- private void referenceExtracting()
- private void  designVerifyer(String str)
- private void String[] biasAnalyser(int index, String description)

## DichotomousOutcomeObject
_If an Outcome is dichotomous, its data will be stored in this kind of object_

### protected attributes that are interesting for end user

**protected String comparisonName**  	
e.g. VITAMIN E versus PLACEBO

**protected String outcomeName**  	
e.g. Tardive dyskinesia: 1. Not improved to a clinically important extent. This is not cleaned data, just prose

**protected String interventionGroupName**
Is cleaned. if more that one intervention occurrs, interventions should be separated by //, e.g. haloperidol//midazolam. Same for control
e.g. Vitamin E -> Group 1. Check if intervention is always group 1!!!!!!!!!!! Also: Vitamin e combination instead of drug name -> verify with prose

**protected String interventionProse** 
if additional prose cleaning happens this String contains the prose to double check cleaning manually

**protected String controlGroupName = "";**

**protected String controlProse = "";**

**protected String graphLabel1 = "";**

**protected String graphLabel2 = "";**

**protected String subgroupName ="";**
	
**protected int interventionEvents;**

**protected int controlEvents;**

**protected int interventionTotalN;**

**protected int controlTotalN;**
	
### private attributes to help with cleaning etc. 
	
	private Pattern invalidIC = Pattern.compile("(\\b[Ee]xperiment(al)?)|(\\b[Cc]ontrol(s)?)|(\\b[Cc]ombination(s)?|([Cc]omparison(s)?))");//checks the first string extracted for I/C 

	private Pattern addedInfoCombinationsIC = Pattern.compile("(\\b[Cc]ombination(s)?)[:-]\\s([\\w\\d+][.])?"); //if String includes "combination" in different variations, then either : or - followed by white space followed by either single letter or one or more digits followed by full stop

	private Pattern addedInfoOtherAntipsyIC = Pattern.compile("(\\b[Oo]ther\\s((a)?typic(al)?\\s)?(antipsychotic)(s)?)[:-]\\s([\\w\\d+][.])?");

	private Pattern splitPattern = Pattern.compile("(\\b[Vv]ersus)+|(\\b[Vv]s[.]?)+|(\\b[Cc]ompared\\s(with|to)+)");	//splits comparison name at word boundary plus Versus, versus, Vs., Vs, ...
	
	private Matcher m;

	private String[] splitComparison = new String[2];

	private String[] splitIC = new String[2];

### private methods:
private void interventionCleaner()
private void controlCleaner()
		

## ContinuousOutcomeObject
_If an Outcome is continuous, its data will be stored in this kind of object_

### protected attributes that are interesting for end user

**protected String comparisonName**  	
e.g. VITAMIN E versus PLACEBO

**protected String outcomeName**  	
e.g. Tardive dyskinesia: 1. Not improved to a clinically important extent. This is not cleaned data, just prose

**protected String interventionGroupName**
Is cleaned. if more that one intervention occurrs, interventions should be separated by //, e.g. haloperidol//midazolam. Same for control
e.g. Vitamin E -> Group 1. Check if intervention is always group 1!!!!!!!!!!! Also: Vitamin e combination instead of drug name -> verify with prose

**protected String interventionProse** 
if additional prose cleaning happens this String contains the prose to double check cleaning manually

**protected String controlGroupName = "";**

**protected String controlProse = "";**

**protected String graphLabel1 = "";**

**protected String graphLabel2 = "";**

**protected String subgroupName ="";**
	
**protected float interventionMean;**

**protected float controlMean;**

**protected float interventionSD;**

**protected float controlSD;**

**protected int interventionTotalN;**

**protected int controlTotalN;**
	
### private attributes to help with cleaning etc. 
	
	private Pattern invalidIC = Pattern.compile("(\\b[Ee]xperiment(al)?)|(\\b[Cc]ontrol(s)?)|(\\b[Cc]ombination(s)?|([Cc]omparison(s)?))");//checks the first string extracted for I/C 

	private Pattern addedInfoCombinationsIC = Pattern.compile("(\\b[Cc]ombination(s)?)[:-]\\s([\\w\\d+][.])?"); //if String includes "combination" in different variations, then either : or - followed by white space followed by either single letter or one or more digits followed by full stop

	private Pattern addedInfoOtherAntipsyIC = Pattern.compile("(\\b[Oo]ther\\s((a)?typic(al)?\\s)?(antipsychotic)(s)?)[:-]\\s([\\w\\d+][.])?");

	private Pattern splitPattern = Pattern.compile("(\\b[Vv]ersus)+|(\\b[Vv]s[.]?)+|(\\b[Cc]ompared\\s(with|to)+)");	//splits comparison name at word boundary plus Versus, versus, Vs., Vs, ...
	
	private Matcher m;

	private String[] splitComparison = new String[2];

	private String[] splitIC = new String[2];

### private methods:
private void interventionCleaner()
private void controlCleaner()
		