# GENERAL REMARKS

1. Many contributions provide animation at the **code level**: these should be excluded by an _**exclusion criterium**_!

2. An interesting RQ is _identifying which animation are captured by frameworks/tools_.

3. Identifying **clusters of work** (e.g. GeMoC) may be interesting to classify all related contributions into a single category/tool/approach.

# READINGS

## Acretoaie, Vlad and Storrle, Harald and Struber, Daniel. VMTL. A Language For End-User Model Transformation (SoSyM 2016)

**DISCARDED:** Description of VMTL syntax and (partial) semantics, with end-user evaluation. No animation at all


## Al-Mamun, Md Abdullah and Berger, Christian and Hansson, Jorgen. MDE-Based Sensor Management and Verification For A Self-Driving Miniature Vehicle (DSM 2013)

**DISCARDED:** No animation in this paper

## Asensio, J.A. and Criado, J. and Padilla, N. and Iribarne, L. Emulating Home Automation Installations Through Component-based Web Technology (FGCS 2017)

Not clear what is actually animated: from what I understand, the "emulation" part simply shows **possible evolutions of the MM**. Therefore, this is strictly **NOT ANIMATION**.



## Avazpour, Iman and Grundy, John  and Grunske, Lars. Specifying Model Transformations By Direct Manipulation Using Concrete Visual Notations And  Interactive Recommendations (JVLC 2015)

**DISCARDED:** No animation in this paper, although visualisation is present


## Beziers la Fosse, Thibault and Tisi, Massimo et al. Towards Platform-Specific Energy Estimation xDSML (2019)

**DISCARDED:* IRRELEVANT
The paper contributes a DSL for Energy estimation, on top of GeMoC.






## Bottoni, Paolo and Koch, Manuel and Parisi-Presicce, F. and Taentzer, G. Consistency Checking And Visualisation of OCL Constraints (UML 2000)

**DISCARDED**

Visualisation of OCL expressions

## Bousse, Erwan and Mayerhofer, Tanja and Wimmer, Manuel. Domain-Level Debugging for Compiled DSLs with the GEMOC Studio (MDEbug 2017)

RELEVANT, but need to check the associated litterature!

## Bull, R. Ian and Jean-Marie Favre, Jean-Marie. Visualization in the Context of Model Driven Engineering (MDDAUI 2005)

**THIS PAPER SHOULD BE DISCARDED**

The paper pinpoints weaknesses in existing visualisation tools, and proposes to build new ones using MDE techniques.

Weaknesses:
1. A viz tool should be able to use different sources of info (source code, config management data, documentation, user reqs) ;
2. It should provide various representations (tables, trees, graphs, etc);
3. It should adapt to the audience (devs, testers, managers, business architects, etc.)
4. It should preferably not be standalone monolithic applications, but rather integrate the development environement

The main intent of the viz is **comprehension**.

As Favre's usual and provocative statements, there is a sentence that is really wrong:

> When building visualization tools, the “visualization metamodel” should also be explicitly defined. If tool is formally defined, then software visualization simply becomes a matter of describing the transformation from one model to another.

The Viz MM should at least
- be connected to the DSL being animated;
- provide "core" (aka. simple, or native) components (which the paper does, actually);
- provide the semantics of these components (i.e., if the Viz MM is considered as a DSL, its **semantics**, through _model transformation_).

The paper does three things:

1. It builds metamodel(s) for common visual components (namely, Tree and GRaph Views);
2. It builds a "linker" between the DSL to be animated, here a fragment of Java, and the visual components;
3. It provides visualisation capabilities by relying on a (Java-based) Vis Toolkit.

The approach is illustrated on a Java model for which two viz are given: a tree-based viz to show the class hierarchy; and a graph-based to show method invocations. The viz Toolkit is interactive (clicking transports to the definition).

_**Note:**_ This is **not animation**, but **visualisation**!


## Combemale, Benoit and Cregut, Xavier and Giacometti, Jean-Pierre and Michel, Pierre et al. Introducing Simulation and Model Animation in the MDE Topcased Toolkit (ERTS 2008)

General animation from a three-part DSL definition:
- the MM, based on UML and/or EMF, extended with so-called "dynamic" parts (e.g. current state in FSM);
- Transformations implementing the DSL's semantics (not clear which MT language, probably Kermeta), capturing both DTSS (not demonstrated) and DEVS (demonstrated with UML SM);
- An event model specifying DEVS internal and external events;
- A trace model specifying an execution scenario.

All these elements have been since largely extended in GeMoC with better tech, better formal framework, and extended to clock-based semantics.

The TopCased project does not exist anymore, so it is difficult to assess its capability for animation.

## Das, Nondini and Ganesan, Suchita and Jweda, Leo and Bagherzadeh, Mojtaba and Hili, Nicolas and Dingel, Juergen. Supporting The MDD of Real-Time Embedded Systems With Run-Time Monitoring and Animation via Highly Customizable Code Generation (

### Interesting remarks

The authors distinguish two complementary levels where animation may bring advantages:

- _At development time_, debugging and simulation, where animation provides "_relevant_", and possibly "_aggregated_" information from the execution;

- _After development time, for communication purposes_, several intents are given: (i) _educate_ students for understanding fundamental aspects of a given formalism; (ii) _train_ users and maintainers of the system; (iii) _convince_ external authorities or clients.

They also indicate that different levels of precision for animation may interest different audiences and 
purposes:
- _Model-level animation_, for technical audience wanting to understand inner working of the execution;
- _system's behaviour_ with complex operating conditions, needing data aggregation and visual display;
- _appeal / "wow"_, with 3D capabilities.

### Paper Analysis

The paper proposes to lift up execution steps by using monitoring at the code level, and animating the modelled state machine when states are traversed, using a bi-directional socket communication in Eclipse. The animation is also performed on a web-based animation tool showing the same information.

This paper has a follow-up on a MoDELS Conference paper ([SimGen](https://github.com/moussaamrani/AnimationSLR/wiki/Moussa's-Readings#pasternak-michal-and-kahani-nafiseh-and-bagherzadeh-mojtaba-and-dingel-juergen-and-cordy-james-r-simgen-a-tool-for-generating-simulations-and-visualizations-of-embedded-systems-on-the-unity-game-engine-models-2018))

## Deantoni, Julien. Modeling The Behavioral Semantics of Heterogeneous Languages and Their Coordination (ACVI 2016)

**RELEVANT**

The paper does not focus directly on the animation engine's details, but rather on the coordination and how it is performed technically. Since it relies on GeMoC, it is still relevant because the underlying simulation engine shows on the corrdination is **graphically** performed.



## Deniz, Ozan and Adak, Mehmet and Oguztuzun, Halit. Animation of Behavioral Specifications through Code Generation for a Payment System (BCI 2009)

**DISCARDED**

## De Troyer, Olga and Paret, Elien. Challenges in Designing Domain-Specific Modeling Language for Educational Games ()

**DISCARDED:** OFF TOPIC


## Dietrich, H. and Breuker, D. and al. Developing Graphical Model Editors For Metamodelling Tools. Requirements, Conceptualisation and Implementation (EMISAJ 2013)

**DISCARDED**

Interesting paper discussing how to design a _graphical_, _distributed_ MDE editor: it specifies some common-knowledge requirements, then defines meta-/metamodels for each modelling layer, and provides examples of implementation, with a discussion on the features identified as requirements.




## Dutle, Aaron M. and Munoz, Cesar A.  et al. Software Validation Via Model Animation (TAP 2015)

**DISCARDED**

The term animation is actually Testing: a formal model M is compared to its implementation MI, on inputs/outputs that are automatically generated, and up to a tolerance. In other words, M(i) = MI(i) + \epsilon, where \epsilon represents the acceptable tolerance.

An extension of the PVS Theorem Prover, called PVSio-Web, provides HCI/GUI for simulating PVS models, just like ANSYS Scade, MathLab SimuLink or 20Sim. It is however debatable whether it should be integrated, as it is _simulation of continuous models_, not _discrete ones_.


## Ehrig, Karsten and Ermel, Claudia and Hänsgen, Stefan and Taentzer, Gabriele. Generation of Visual Editors as Eclipse Plug-Ins (ASE 2005)

**DISCARDED**

How to generate a visual _editor_ for graph grammars.


## Ehrig, Karsten and Winkelmann, Jessica. Model Transformation From VisualOCL to OCL Using Graph Transformation (ENTCS 2006)

**THIS PAPER IS DISCARDED**

This paper describes a transformation from VisualOCL, a DSVL for the OMG OCL constraint language, into the "regular" OCL in its classical, textual form. The visual aspect is limited to _representing_ OCL sentences visually: no animation at all.

## Ermel, Claudia and Ehrig, Hartmut. Behavior-Preserving Simulation-to-Animation Model and Rule Transformations (GT-VC 2007)

### Interesting typography/definition:

- Animation View: scenarios _visualisations_ close to the application domain (in constrast to the abstract, graph-based model);

- Animation: visualisation of animation steps in the animation view

- Simulation (rules, in this context): changes of the underlying abstract graph model. Simulation is _extended_ to a domain-specific view called _animation view_.

Simulation-to-Animation (S2A, [Ermel, Hölscher, Kuske, Ziemann. Animated Simulation of Integrated UML Behavioral Models based on Graph Transformation, VL/HCC’05]) transformations are defined with:

- a set of (graph) transformation rules (S2A rules);
- another formal construction, allowing to apply S2A rules to simulation rules, in order to obtain animation rules.


S2A transformations need to preserve the model's behaviour in the animation view: it ensures _backward traceability_: properties inferred at the view level may be traced back to the original (abstract, graph-based) model. This requires two elements:

- semantic correctness of the S2A transformation;
- semantic correctness of an existing _A2S transformation_

**Important note:** There is a **bijection* between A2S steps and S2A steps: one sim step produces one anim step (from the S2A); and one anim step relates to one sim step (in the A2S).

General Graphical Editor (GenGEd)[http://tfs.cs.tu-berlin.de/genged] (not maintained anymore, related to Ermel's Ph.D.) includes an animation editor to define animations visually.

The approach relies on three principles:

1. A Visual Model is defined in an algebraic Graph Transformation System (with DPO), where the alphabet consists of visual elements. The behaviour is defined with GTS _simulation rules_. 

2. The S2A transformation is manually specified in two parts: (i) a mapping from model elements of the Visual Model; and a (set of) transformation rule to translate the simulation rules.

3. The paper contributes two elements: (i) a proof that the S2A transformation is behaviour-preserving; and (ii) the automatic generation of a A2S transformation that is behaviour-preserving.

## Gargantini, Angelo and Riccobene, Elvinia. ViBBA. A Toolbox for Automatic Model Driven Animation (SimVis 2005)

Interesting, although very "old school" :-)

MM+Trafo written in ASMs (Abstract State Machines), which are analysed to automatically extract execution scenarios (through counterexemaple analysis in SPIN) that are then "replayed" in ViBBA, an animator. 

The animator is more close to fully-fledged continuous "simulators" (like the ones in ANSYS Explorer / Designer), although radically simpler (based on Java Beans, with coordination scheme based on a Java Event Handler). 

Since there is no connection between the MM/Trafo specification (in ASM) and the user-defined animator, the links have to be explicitly given by indicating what (which variable, events, etc.) makes an animation component react. 

This is borderline to what our SLR attempts to capture!



## Guana, Victor and Gaboriau, Kelsey and Stroulia, Eleni. ChainTracker Towards a Comprehensive Tool for Building Code-Generation Environments (ICSME 2014)

**DISCARDED:** Tool Chain Design Viz
Similar to [TraceViz](https://github.com/moussaamrani/AnimationSLR/wiki/Moussa's-Readings#van-amstel-mf-and-serebrenik-a-and-van-den-brand-mg-j-visualizing-traceability-in-model-transformation-compositions-2011) 

## Guerra, E. and De Lara, Juan and Wimmer, Manuel et al. Automated Verification of Model Transformations Based on Visual Contracts (ASE 2013)

**DISCARDED:** Irrelevant
The paper presents PaMoMo, a tool for specifying contracts over transformations, and its associated contract checker PaCo.
No animation in this contribution.



## Guin, Philip and Syriani, Eugene. Model-based Animation of Micro-Trafﬁc Simulation (TMS-DEVS 2013)

**THIS PAPER SHOULD BE DISCUSSED**

This paper presents an _animation renderer_ for DEVS models, where the rendering is operated by AToMPM's graphical layer.

Typically, a DSML is executed from start to end using a DEVS engine that logs each relevant transition. The log entries are then parsed and processed by AToMPM's animator engine to recreate the animation corresponding to the DEVS execution.

## Herzig, Philipp and Jugel, Kay and Momm, Christof and Ameling, Michael and Schill, Alexander. GaML. A Modeling Language For Gamification (UCC 2013)

**DISCARDED:** The authors define a DSL for gamification. Although the DSL's domain may be amenable to animation very naturally, the only thing described in the paper is the DSL's _textual_ syntax and an example (aka. a conforming model). No animation in sight!




## Levendovszky, Tihamer and Meszaros, Tamas. Tooling the Dynamic Behavior Models of Graphical DSLs (HCII 2009)

Interesting paper, although all the details regarding the animation are hidden.

## Idani, Akram and Ledru Yves et al. Incremental Development of a Safety Critical System Combining formal Methods and DSMLs (FMICS  2019)
## Idani, Ikram. Meeduse: A Tool to Build and Run Proved DSLs (iFM 2020)

MM: EMF
TRAFO: Event-B, with an overlay of Coloured PN (translated into B)
V-MM is not properly explained; the trafo is animated through Pro-B, a B animator.

Interesting [video](http://vasco.imag.fr/tools/meeduse/#videos) showcasing Meeduse.

**CHECK RELATED PUBLICATIONS**


## Leroy, Dorian and Bousse, Erwan and Megna, Anael and Combemale, Benoit and Wimmer, Manuel. Trace Comprehension Operators for Executable DSLs (ECMFA 2018)

**DISCARDED:** No Animation _per se_
The paper defines operators on traces for understanding the execution of an xDSL. However, since it happens in GeMoC, it benefits from the animation facilities.

## Leroy, Dorian and Bousse, Erwan and Wimmer, Manuel and Mayerhofer, Tanja and Combemale, Benoit and Schwinger, Wieland. Behavioral Interfaces for Executable DSLs (SoSyM 2020)

Technical paper specifying how defining an interface of events, in an event-based OS for an xDSML, can improve the user interactions required during execution. The approach is implemented in GeMoC




## Meszaros, Tamas and Feher, Peter and Lengyel, Laszlo. Visual Debugging Support for Graph Rewriting-Based Model Transformations (EuroCon 2013)

MM: VMTS (Visual Modelling And Transformation Systems)
TR: VMTS
TASK: Debugging 

The tool allows several types of interactions during the execution:
1. Stepwise execution, just as normal debugging;
2. Visualising matches
3. Modifying the host model
4. Modifying the transformation

## Meszaros, Tamas and Levendovszky, Tihamer and Mezei, Gergely. Code Generation with the Model Transformation of Visual Behavior Models (MPM2009)

Interesting quote for defininf **animation**:

> By animation, we mean both the visualization of automated model manipulation and the manipulation of the presentation without modifying the underlying model itself.

The paper presents VAF (VMTS Animation Framework), where animations are specified using a state machine that reacts to various types of events, and triggers actions that implement the animation visual aspects.





## Morgan, Rebecca and Grossmann, Georg and Schrefl, Michael and Stumptner, Markus and Payne, Timothy. VizDSL: A Visual DSL for Interactive Information Visualization (CAiSE 2018)

**DISCARDED**

As the title suggests, this paper explores _visualisation_ for interactive systems: it solely focuses on data representation.




## Pasternak, Michal and Kahani, Nafiseh and Bagherzadeh, Mojtaba and Dingel, Juergen and Cordy, James R. Simgen. A Tool For Generating Simulations And Visualizations of Embedded Systems On The Unity Game Engine (MoDELS-C 2018)

SimGen metarepresents Unity so-called "prefabs" into an external DSL available to the animation designer, captured as _MetaObject_ s, then provides a set of _Action_s that define the behaviour, allowing to send and receive data from the simulator. 

The DSL is interesting on itw own, as it relies on principles similar to AniGraphL. However, everything is hidden behind the curtain and heavily rely on Unity capabilities.

## Pieters, Ruben P. and Schrijvers, Tom. PaSe. An Extensible and Inspectable DSL for Micro-Animations (STFP 2020)

**TO BE DISCUSSED**
I would **discard** the paper, because although the authors define a DSL for capturing the animation design, it is not applied to a transformation, but rather at the application level (menus, canvas, etc.) which are by far not metamodelled, but programmed (in Haskell).

However, for our work on AniGraphL, the contribution is interesting:
1. The animation DSL they propose has interesting properties: it is **compositional**, **extensible**, **inspectable**. These properties should be compared to our own approach;
2. It links our work on _animation of MDE transformations_ to the world of _animation of apps/programming languages_, with a starting point for RW.



## Pietriga, Emmanuel and Vion-Dury, Jean-Yves and Quint, Vincent. VXT: A Visual Approach to XML Transformations (DocEng 2001)

MM: XSLT
TRAFO: Circus, a XSLT dedicated language for transformations that includes composition and filtering.


## Rohrer, Matthew W. Seeing Is Believing: The Importance of Visualisation in Manufacturing Simulation (WinterSim 2000)

No animation of a particular system _per se_, but an interesting discussion of the _intents_ of animation in the context of manufacturing. 


## Selway, Matt and Grossman, Georg and Stumptner, Markus and Owen, Kerryn R. and Dexter, Richard M. Integration of Visual Contracts and Model Transformation for Enhanced MDE Development (MoDELS 2018)

**DISCARDED:** OFF TOPIC
Visualisation of Model TRansformation **contracts**


## Shen, L. and Chen, X. and Liu, R. and Wang, H. and Ji, G. DSL Techniques For Visual Computing. A Comprehensive Survey (ACME 2021)

**DISCARDED**

As the title suggests, this paper explores _visualisation_ in different types of DSLs.

## Trouilhet, S. et al. Model-Driven Engineering for End-Users in the Loop in SmartAmbient Systems (JUCS 2021)

**DISCARDED:** NO ANIMATION AT ALL


## Troya, Javier and Rivera, Jose E. and Vallecillo, Antonio. Simulating Domain Specific Visual Models by Observation (SCS 2010)

**THIS PAPER SHOULD BE DISCARDED**

This paper talks about DS**V**M: the **visual** representation of model transformations (in this case, MT expressed in graph-based trafo languages): 
1. A graph-based transformation is written visually: the LHS, RHS and NAC are expressed using a _visualisation mapping_ from the MM classes to visual components, with basic rendering of class' attributes.
2. an execution engine computes a transformation from a model M, producing model M', then the visualisation mapping provides a visual model. 

## Yohannis, Alfa and Rodriguez, Horacio Hoyos and Polack, Fiona and Kolovos, Dimitris. Towards Visualising Change-based Models (MoDELS-C 2019)

The tool is designed to visualise the _changes_ operated on a model (typically, during edition/construction of a model, as the many steps that end up into a full, functional model). As such, the tool has some limitations:
- The _animation_ associated to the tool is designed to replay the evolution/changes steps: creating an element of a certain type, linking elements through a reference, etc.;
- Currently, the tool operates only on one particular DSL, namely BPMN.



## van Amstel, M.F. and Serebrenik, A. and van den Brand, M.G. J. Visualizing Traceability in Model Transformation Compositions (2011)
## van Amstel, M.F. and Serebrenik, A. and van den Brand, M.G. J. Traceability Visualisation in Model Transformation with TraceVis (ICMT 2012)

**Those papers represent the same contributions, the second is an extended, conference version of the first, workshop/report paper.**

**DISCARDED**

As the title suggests, TraceVis allows to **visualise** how model elements involved in a _chain_ of model transformations are related to each others, providing a transformation trace for relevant model elements.



## Vazquez-Ingelmo, A. and Garcia-Penalvo, F.J. and Theron, R. and Conde, M.A. Representing Data Goals and Tasks Through Meta-Modeling to Tailor Information Dashboards (AS 2020)

**DISCARDED:** Visualisation of dashboards for education


## Wimmer, Manuel and Kusel, Angelika and Linz, Jku. Right or Wrong? Verification of Model Transformations using Colored Petri Nets (DSM’09)

Interesting: TROPIC is a tool that uses Colored PN as MT language, benefiting directly from its visual syntax and natural representation for simulation and debugging. Not clear if debugging is actually implemented in the tool










# Snowballing

1. Combemale, Benoir and Cregut, Xavier and Giacometti, Jean-Pierre and Michel, P. and Pantel, Marc. Introducing Simulation and Model Animation in The MDE Topcased toolkit. (ERTS 2008)

2. Mayerhofer, Tanya and Langer, Philip. Moliz: A Model Execution Framework for UML Models (MW 12)

3. Becker, Steffen and Koziolek, Heika and Reussner, Ralf. The Palladio Component Model For Model-Driven Performance Prediction (JSS 2009)

4.  Ermel, C., K. Hölscher, S. Kuske and P. Ziemann, Animated Simulation of Integrated UML Behavioral
Models based on Graph Transformation (VL/HCC 2005)

5. Craighead, J. and Murphy, R. and Burke, J. and Goldiez, B. 5. [A Survey of Commercial and Open Source Unmanned Vehicle Simulators](https://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.89.1143&rep=rep1&type=pdf) (ICRA 2007)

6. T. Mészáros, G. Mezei, H. Charaf. Engineering the Dynamic Behavior of Metamodeled Languages. Simulation, Special Issue on Multi-Paradigm Modeling, 2009

7.  J. Magee, N. Pryce, D. Giannakopoulou, and J. Kramer. Graphical animation of behavior models [[Link]](https://www.researchgate.net/publication/3864358_Graphical_animation_of_behavior_models)