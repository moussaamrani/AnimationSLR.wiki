# SLR Process [ Petersen et al - 2008]
# 1. Introduction
# 2. PROCEDURE
## Research Objectives
* Our research concerns the different approaches used in the literature to define behavioral semantics in an animation way. 
* Our objective is to facilitate to identify the ways to build an animation engine for model transformation and to identify/analysis of key future MED research opportunities of animation to handel testing, debugging, monitoring and simulation.
*  We formulate our research objectives with the following two research questions:
* -> **RQ1:** What are the publication trend of research in behavioral semantic animation ?
* -> **RQ2:** What are the different approaches to animate the behavioral semantics ?
* -> **RQ3:** What are the different types of animation consumption in model transformation?

* **Animation (our definition) :** _Animation is any kind of change over the time on dynamic properties of graphical elements (like color, font, position, etc.) that captures properties defining the behavioral semantics for purposes such as debugging, tracing and simulation of the models through starting, stopping or modifying of this animation_.

## Selection of Sources:
### Search strings: 
* ("Model driven engineering" OR "Model driven software" OR "Model based software" OR "DSL"  OR "Metamodel" ) AND ("visualization" OR "animation" OR "gamification") AND ("model" OR "transformation")
### **Electronic database source (Digital Libraries)**
* Google Scholar, SpringerLink, IEEE XPlore DL, ACM DL, Semantic Scholar, Scopus, Elsevier ScienceDirect, Scopus: coverages than specific publishers (such as IEEE Xplore and Springer Link)
### **Conferences**
* the International Conference on Model Transformation (ICMT)
* International Conference on Graph Transformation (ICGT)
* the European Conference on Modelling Foundations and Applications (ECMFA)
* the International Conference on Model Driven Engineering Languages and Systems (MODELS)
* Modelsward: 32 Results
* the International Conference on Software Language Engineering (SLE) 
* Software Technologies: Applications and Foundations (STAF)
* International Conference on Theory and Practice of Model Transformations (ICMT)

### **Journals**
* Transactions on Software Engineering (TSE): 
* Transactions on Software Engineering and Methodology (ToSEM): 
* the Journal on Software and Systems Modeling (SOSYM): 
# 2.1. Screening Procedure
* Stage 1: automatic filtering
* Stage 2: title and abstract screening
* Paper was screened by two reviewers independently. 
* After reading (Confidence Score, Relevance Score, Cross-Reading, Decision)
* Cross reading
* Results of screened papers: ? , excluded: ?, included: ?, received conflicting ratings: ?
* cases of conflict: ->  a physical discussion is required. 
* If the conflict is still unresolved ->??
* cases when: confusion between animation ? and visualization, animation is not well explained ? in the paper, MDE for animation ? 
## Inclusion/Exclusion Criteria:
### Inclusion Criteria: (paper must...)
* If its title or abstract explicitly mentions a model transformation in its peculiar context.
### Exclusion Criteria: (paper must NOT..) 
* If the animation is defined at the code level.
* If papers not in the software engineering domain (the terms "Model driven engineering", "Model driven software", "Model based software", "DSL"  or "Metamodel" appear in the papers) 
* The paper does not concern the topic of the transformation
* If papers are not published between 2007 and 2022 (the covered period), not written in English.

# 2.2. Classification scheme: 
1.  Designing animation engine
2. Just use animation engine as black box (invoke, API,..)
3. Animation consumption on model transformation (e.g. understanding, debugging, verification, teaching purpose)

* **Approche to animate the behavioral semantic:** -> classify all retained papers along different
categories in order to answer our research questions:
* A. Animation based on GEMOC Sirius Animator
* B. Animation based on translation
  ->  Animation based on Pro-B
  -> Animation based on Visual Language (Petri net)
* C. Animation based on Graph Transformations 

--> Figure to shows the Classification scheme inside the Famous diagram of Model transformation  

* **Visual languages/Tools for animations:**
--> Simulation and Animation of Visual Languages (domain-specific visual languages): -> Meta-tools DIAGEN/DIAMETA (a follow-up of DiaGen), GenGED, AToM3, DEViL, Tiger, MetaEdit. 
* Defined behavioral semantic in a graphical manner without any programming skills/animated visual language.
* Summary of Model animator tools ( e.g. GEMOC, ProB, BMotionWeb, PredicateB, PredicateB++, ...)

# 3. SELECTION
## 3.1. Paper Identification
* Candidate papers that satisfy the search query:
* After filtering:
* Papers was considered for the screening phase:
### Sources Selection and Results:
### **Electronic database source (Digital Libraries)**
* Google Scholar: **38 000** results
* SpringerLink: **5 541** Results
* IEEE XPlore DL: Conferences (**205**), Journals (**14**), Magazines (**1**)
* ACM DL/ **1 701** Results
* Semantic Scholar: **972** results
* Scopus: **3 957** document results
* Elsevier ScienceDirect: **3,955** results
* Scopus: coverages than specific publishers (such as IEEE Xplore and Springer Link)

### **Conferences**
* the International Conference on Model Transformation (ICMT) **27** Results
* International Conference on Graph Transformation (ICGT):**22** Results
* the European Conference on Modelling Foundations and Applications (ECMFA): **7** Results
* the International Conference on Model Driven Engineering Languages and Systems (MODELS) : **181** Results
* Modelsward: **32** Results
* the International Conference on Software Language Engineering (SLE) : **85** Results
* Software Technologies: Applications and Foundations (STAF): **14** Results
* International Conference on Theory and Practice of Model Transformations (ICMT) **27** Results

### **Journals**
* Transactions on Software Engineering (TSE): **197** Results
* Transactions on Software Engineering and Methodology (ToSEM): **26** Results
* the Journal on Software and Systems Modeling (SOSYM): **131** Results
### Snowballing process
* Related works in the bibliography of the selected papers: 27 papers (AO)
* Related works in the bibliography of the selected papers: 7 papers (MA)

## 3.2. Screening
### Support the reviewers in their screening task (Collaboration Tools): 
* To increase collaborative work between reviewers and  to work in a coordinated manner , we have used online collaboration/editing tools to automate the process of the review.
* The obtained results are shared via online collaboration/editing tools (e.g. github, Google sheet)
* Deleting the duplicates
* Showing the results of Relevant and Discarded Papers: 
* Preparing a matrix to summarize (**First Reading** (_Confidence Score_, _Relevance Score_, Reader), **Cross Reading** (_Reviewrs_, _Decision_, _Remarks_), **Information Paper** (_Authors_, _Title_, _Venue_, _Publication Years_, _Commented_, _what kind of intent is the animation used for_?, _Remarks_))
* Merging the results
### After reading:
* Paper was screened by two reviewers independently. 
* After reading (Confidence Score, Relevance Score)
### When all reviewers complete their screening:
* Cross-Reading, Decision
### In almost all cases of conflict:
* cases of conflict: ->  a physical discussion is required. 
* If the conflict is still unresolved ->??
* cases when: confusion between animation ? and visualization, animation is not well explained ? in the paper, MDE for animation ? 
### Results of screening: excluded: ?, included: ?, received conflicting ratings: ?
### For the included papers:
* Include relevent papers in their categories
* A special group of papers that propose MDE for animation
### For the excluded papers:
* No animation (xx%)
* Just visualization (xx%)
* Papers provide animation at the code level (xx%)

## 3.3 Eligibility
* After screening, the full text of the **xxx** papers, the in-depth examination showed
that:
* -> animation sometimes well explained in the scientific papers and sometimes drowned in the paper discussions.
* -> there are some overlaps between the concepts of visualization and animation in the context of model transformation (i.e. describe its structure).
* -> For instance, many researchers in the scientific papers use the concepts of animation that really means a visualization of model transformation. 
* -> Also, the animation concept is misused, several concepts and related notions that revolve around the notion of animation  (simulation, visualization, etc.).
* ->>> This step excluded **xxx** additional papers from the study
* ->>> The final number of papers considered for the study is **xxx**  papers.

* ->>>  Fig shows the workflow of papers search and selection
# 4. ANALYSIS: 
## 4.1 Evolution of animation Behavioral Semantic (Statistical Descriptive of the Results) (RQ1)
* ->> Categorises the relevant papers according to the publication type [_Total_, _Journals_, _Conferences and Workshop_] -> Graph
* ->> Distribution of works depending on publication type [Articles, Conference Paper, Book chapter ] -> Graph
* ->> Distribution of intent category [testing, debugging, monitoring, simulation, understanding, teaching.. ] -> Graph
* ->>
## 4.2 Animation Intent (RQ2)
### 4.2.1 Debugging-Based Animation 
### 4.2.2 Simulation-Based Animation 
### 4.2.3 Proof-based BToolkit animator 
### 4.2.4 Animation for learning and teaching purpose 
* *  -> _we can use a Mindmap_
## 4.3 Approachs of Animation Behavioral Semantic (RQ3)
### 4.3.1 GEMOC Methodology
* a trace model specifying an execution scenario
### 4.3.2 Animation-based Translation 
* BToolkit animator (ProB, BMotionWeb, PredicateB++)
* Visual Language  (e.g. Petri net)
### 4.3.3 Animation-based Graph Transformation 

# 5. THREATS TO VALIDITY
# 6. RELATED WORK
* MDE For animation
* Domain-specific visual languages like DIAGEN/DIAMETA, GenGED, AToM3/AToMPM, EMFText, MetaEdit+. 
# 7. Conclusion 