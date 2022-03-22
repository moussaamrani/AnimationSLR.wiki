# READINGS

## Elliott, Conal. An Embedded Modeling Language Approach to Interactive 3D and Multimedia Animation (TSE 1999)
### Interesting remarks
* **Motivation of the DSL approach**: The authors mentioned that graphics programmers have to spend much of their effort on programming of interactive 3D and multimedia animations
* The approach is based on a general notion of behaviors: The animation being viewed is an image-valued behavior  varying in time.
* The authors presents a DSL for modeled multimedia animation (3D, 2D, and sound).
* The proposed DSL captures the essence of an animation with transformation mechanisms specific to 3D geometry or 2D images (translation, scaling, rotation, and composition, and inversion);
* Paper published in  IEEE TRANSACTIONS ON SOFTWARE ENGINEERING

---------------------------------------------------------------------------------------------------------------------------------------------
## Dang, Duc-Hanh and Gogolla, Martin. An OCL-Based Framework for Model Transformations (VNU Journal of Science 2016)
###  The authors talk about the animation of Transformation: 
* Authors define RTL (Restricted Graph Transformation Language) language based on TGGs and OCL.
* The full OCL support ensures rules correctness  (_preconditions_ and _postconditions_ of operations, and properties of models are expressed in OCL)
* Mappings within the current rule application can be highlighted by OCL queries.
* This makes it easier for the modeler to check if the rule application is correct.

## King, Peter and Schmitz, Patrick and Thompson, Simon. Behavioral Reactivity And Real Time Programming in XML (DocEng 2004)
* The authors propose a SMIL 2.0 animation module provides a small DSL for describing the animation of
properties in XML document.
* The language contains certain primitive constructs (e.g. changing a property over time, moving an object) and provides a model for composing multiple animations 





---------------------------------------------------------------------------------------------------------------------------------------------

## France, Robert and Rumpe, Bernhard. Model-Driven Development of Complex Software. A Research Roadmap (ICSE, 2007)
### Interesting remarks
* This paper provides a research roadmap like "_Animation 4 model Testing_" for providing modelers with the ability to animate or execute the models they have created in order to explore the behavior they have modeled.
* Also aims to provide modelers with feedback durant model testing on the adequacy of their models. 
### Animation for Model testing
* The ability to animate models can help one better understand modeled behavior. 
* Novices and experienced developers will both benefit from the visualization of modeled behavior provided by model animators. 
* Model animation can give quick visual feedback to novice modelers and can thus help them identify improper use of modeling constructs. 
* Experienced modelers can use model animation to understand designs created by other developers better and faster.


---------------------------------------------------------------------------------------------------------------------------------------------

## Pleuss, Andreas and Hussmann, Heinrich. Model-driven development of interactive multimedia applications with MML ( Model-Driven Development of Advanced User Interfaces 2011)
### Interesting remarks
* The authors presente  Multimedia Modeling Language (MML), a modeling language for interactive multimedia applications, and an associated MDD approach.
* Authors mean by Animation "_any kind of change over the time, like changing its position on the screen or changing its shape_"
* Media Component which an be Audio, Video, 2D Animation2, 3D Animation, Graphics, Image, or Text.

## Van Rozen, Riemer. Languages of Games and Play. A Systematic Mapping Study (CSur 2020).
* As the title suggests, this paper is a long survey (number pages 102, ACM'21) that discusses the techniques and the approaches to automated Game Design (AGD).
## Snowballing
* RAIL Reactive AI Language (RAIL) is a metamodel-based DSL for modeling behaviors in adventure games
* S. Gaudl. "Building Robust Real-Time Game AI: Simplifying & Automating Integral Process Steps in Multi-Platform Design". PhD thesis. University of Bath, May 2016.
* Gamification Language  (GAML) ->: Increase the engagement and motivation of its users
* P. Herzig et al. “GaML: A Modeling Language for Gamifcation”. In: Proceedings of the IEEE/ACM 6th International Conference on
Utility and Cloud Computing, Dresden, Germany, December 9–12, 2013. IEEE, 2013, pp. 494–499. isbn: 978-0-7695-5152-4
* Model-driven architecture for designing and generating building blocks of serious games (An Xtext
grammar is available under the MIT license):
1. P. Herzig et al. “GaML: A Modeling Language for Gamifcation”. In: Proceedings of the IEEE/ACM 6th International Conference on Utility and Cloud Computing, Dresden, Germany, December 9–12, 2013. IEEE, 2013, pp. 494–499. isbn: 978-0-7695-5152-4.
2. A. Matallaoui et al. “Model-Driven Serious Game Development Integration of the Gamifcation Modeling Language GaML with
Unity”. In: Proceedings of the 48th Annual Hawaii International Conference on System Sciences, HICSSS 2015, Kauai, HI, USA, January
5–8, 2015. IEEE, 2015, pp. 643–651

---------------------------------------------------------------------------------------------------------------------------------------------

## Nyameino, Job N. and Rabbi, Fazle et al. A Model Driven Approach to the Development of Gamified Interactive Clinical Practice Guidelines (ENASE 2019)
* The authors present a model-driven approach to the design and development of a gamified system for e-learning. 

## Selway, Matt and Grossman, Georg and Stumptner, Markus et al. Integration of Visual Contracts and Model Transformation for Enhanced MDE Development (MODELS 2018).
### Interesting remarks
* Most model transformation tools, however, do not provide capabilities to verify model transformations
* The formal graphical nature of PaMaMo leads a to more concise and understandable representation of the preconditions, postconditions, and invariants than using only OCL
* To resolve this, the authors propose  the integration of **Visual Contracts** (Visual Contract notation, based on PaMaMo) with a graphical pattern and operator-based model transformation architecture to provide a complete solution to specifying bidirectional transformations and their requirements.
* Conferences MODELS ACM2018
* PaMaMo adapted from: Esther Guerra, Juan de Lara, Manuel Wimmer, Gerti Kappel, Angelika Kusel,
Werner Retschitzegger, Johannes Schönböck, and Wieland Schwinger. 201

---------------------------------------------------------------------------------------------------------------------------------------------


## Goldsby, H. and Cheng, B. and Konrad, S. and Kamdoum, S. A Visualization Framework For The Modeling And For Analysis of High Assurance Systems (MoDELS 2006)
### Interesting remarks
* _Theseus_ Visualization Framework: visually interpreting the error descriptions generated by model checkers to revise the original UML diagrams (e.g., state and sequence diagrams).
* ** **Step 1:**** Create a UML diagrams (e.g., state and sequence diagrams).
**Step 2** Maps a given UML model into a formal specification language for the targeted model checker (numerous semantic interpretations are possible for a given diagram). **Step 3** Dynamic behavior specified by the traces gathered during model checking analysis (XML representation for each of the four types of dynamic behavior.).
**Step 4**  Trace output files generated from each model checker.
**Step 5** From the trace files, Theseus extracts four types of dynamic behavior to animate: (1) A state is visited; (2) A transition is taken; (3) A message is sent; and (4) A message is received. 

* --->> The visualization engine has been implemented in the ArgoUML CASE tool as a plugin.
* --->> Theseus provides two animation options: _automatic playback_ (animates the complete violation trace) and _incremental playback_ (animates the animation trace in a stepwise fashion (single or multistep)). 
* _mechanisms for visualizing violation traces on the UML model:_ a state is visited (colored red when visited and turns yellow upon departure) and that a transition fires (in red). The generated sequence diagram is animated to depict that a message is sent (arrow in red) and received (arrow in blue). 

------
* The authors propose "**Theseus** prototype" that accepts as input a UML model and the trace file for a counterexample generated from a
model checker for an error detected in the UML model, and produces a state diagram animation and sequence diagram depicting the counterexample.
**Theseus** Visualization Framework Theseus extracts four types of dynamic behavior to animate: (1) A state
is visited; (2) A transition is taken; (3) A message is sent; and (4) A message is received.
* Locating the source of the error identified by the violation trace to revise the original UML diagrams.
* Diagram animations help a developer to better understand the cause for a property violation.
* The user has the option of either stepping (single or multi-step) through the animation or running through the complete counterexample, where color changes are used to depict state and transition traversals.
* ACM MoDELS'06

## Strobl, Torsten and Minas, Mark. Generating graph transformation rules from AMLGT state machine diagrams for building animated model editors (AGTIVE 2011).
### Interesting remarks
* Visual models in the area of domain-specific languages (DSLs) like GenGEd, AToM or DiaGen/DiaMeta use graphs for representing models internally, together with graph transformations (GTs) for changing them.
* Visual models are not restricted to static structure, also they can also contain execution semantics (e.g; Petri nets. support animated simulations).
* This paper presents an extension of Animation Modeling Language  called AML/GT for specification of dynamic behavior including animations.
* AML/GT models can be translated into graph transformation rules automatically and also provides some implementation details.
* The language extension AML/GT offers additional elements which are necessary to create specifications of dynamic systems in a
hypergraph-based environment automatically and using state machines diagrams for specify the behavior and the animations of individual
components (called media or visual components).
* For the description of graphical animations, AML supports special states called **animation states ** that contain so-called **animation instructions**. Each animation instruction computes the value of an attribute of the state machine’s media component while time passes by. E.g., animation instruction defines that the angle of a _Switch _lever changes from −30◦ to 30◦ within three seconds as soon as the _Switch_ enters state _LeftRight_

* The specification of event-based model changes through graph transformation rules, and they can be used for starting, stopping or modifying animations.
### Snowballing: GenGEd -> Represents les animations par des transformations de graphes
* Ermel, C.: Simulation and Animation of Visual Languages Based on Typed Algebraic Graph Transformation. Ph.D. thesis, Technical University Berlin (2006)



--------------------------------------------------------------------------------------------------------------------------
## Guin, Philip and Syriani, Eugene. Model-based Animation of Micro-Trafﬁc Simulation (TMS-DEVS 2013).
### Interesting remarks
* The authors propose a generic framework for graphically animating the visualization of DEVS simulations to enable testing of the simulation model at the domain specific level. 
* The _simulation animation_ framework relies on two technologies: AToMPM for graphical modeling and PythonDEVS for simulation.
* The transformation defines the correspondence between AToMPM objects and DEVS objects.
* **Animation Workflow:**
* After the simulation has terminated. In this step the trace log is filtered and transformed into an animation model. Animator takes as input an * * * animation DSM (a domain-specific model) and transforms it into a series of HTTP requests to the AToMPM server. AToMPM Server handles any request received to manipulate a model and propagates the change to the views of all registered clients.
* The paper reports initial work for animating micro-traffic simulation with this framework.

-------------------

## King, Peter and Schmitz, Patrick and Thompson, Simon. Behavioral Reactivity and Real Time Programming in XML: Functional Programming meets SMIL Animation. DocEng 2004
### Main Idea:
* The authors discuss how to extend the power of declarative modeling for the context of SMIL Animation, SVG, and XML-based languages which may dynamically react to continuously varying inputs, both in a
continuous way and by triggering discrete, user-defined, events.

-------------------

## Cregut, Xavier and Combemale, B. and Pantel, Marc and Faudoux, R. and Pavei, Jonatas. Generative Technologies for Model Animation in the TopCased Platform (ECMFA 2010).
### Main Ideas:
* The authors propose a Model animators in the TOPCASED project only allowed to change graphical properties (like color, font, etc.) of graphical elements (e.g;  animate UML state charts, current states were shown in red and fireable transition were displayed in green.
* Model animation allows to design interactively the behavioral verification scenario that fits the current state of the models.

-----------------
## Ergin, Huseyin and Syriani, Eugene and Gray, Jeff. Design Pattern Oriented Development of Model Transformations ( Computer Languages, Systems & Structures 2016)
DISCARDED: No animation in this paper


-------------------
Efroni, Sol and Harel, David and Cohen, Irun R. Reactive Animation: Realistic Modeling of Complex Dynamic Systems. journal= Computer,2005.
DISCARDED: No animation in this paper


-------------------
## Idir Ait-Sadoune and Yamine Ait-Ameur. Employ Event-B and Rodin for proving properties and animation of BPEL processes (SERA 2010)
DISCARDED: No animation in this paper



-------------------
## Ernst, Alexander M. and Lankes, Josef and Schweda, Christian M. et al. Using Model Transformation for Generating Visualizations from Repository Contents (CS 2006)
DISCARDED: No animation in this paper


---------------------------------------------------------------------------------------------------------------------------------------------
## Combemale, Benoit and Cregut, Xavier and Giacometti, Jean-Pierre and Michel, Pierre et al. Introducing Simulation and Model Animation in the MDE Topcased Toolkit (ERTS 2008)

* The Topcased toolkit aims at providing a framework integrating existing tools for easily defining new DSML  for
safety critical embedded systems. 

* The authors purpose, simulation and model animation allows the user to validate his requirements and the designer to verify that his model satisfies these requirements. It is therefore of uttermost importance to ease the integration of simulators and model animators in the toolkit "Topcased".

* For the validation and verification of the produced systems, the user must then be able to browse these traces in order to validate the dynamic behaviour and understand the property check failures using a model animator.

* Model animator Animating a model consists in interpreting each event to make the model evolve accordingly. The effect of one event on the model is defined in the execution engine that follows the semantics of the model.

* Simulation engine: The simulation engine is in charge of updating the dynamic properties of the animated model according to one event occurrence.

---------------------------------------------------------------------------------------------------------------------------------------------
## Lewis, Tracy and Rosson, Mary Beth and Carroll, John and Seals, Cheryl. A Community Learns Design Towards a Pattern Language for Novice Visual Programmers  (HCC 2002)

DISCARDED: ?? 


-------------------------------------
## Hennig, Stefan and Van den Bergh, Jan and Luyten, Kris and Braune, Annerose. User Driven Evolution of User Interface Models (HCI 2011).
### Interesting remarks
* Movisa’s metamodel for define UI components of interactive systems in industrial automation that require complex graphical representations (e.g. visualization of a plant process).
* An Animation category captures properties defining the dynamic behavior of UI components in order to reflect the current state of the process. Thus, properties of the Animation influence properties of the Representation during runtime such as Position, Size, or Border Color.


------------------------------------------------------------------------------------
## Trouilhet, S. and A., Jean-Paul and Bruel, J. and Koussaifi, M.. Model-Driven Engineering for End-Users in the Loop in Smart Ambient Systems (UCS 2021)
### Interesting remarks

------------------------------------------------------------------------------------
## Matlage, Kevin and Gill, Andy. Every Animation Should Have A Beginning, A Middle, and An End. A Case Study of Using a Functor-Based Animation Language (TFP 2010)
### Interesting remarks
* The authors introduce an animation DSL and show how it captures the concept animation of beginning, a Middle, and an End. 
* This DSL provide  primitives, and a helper combinators  for creating dynamic animation quickly.

------------------------------------------------------------------------------------
## Efroni, Sol and Harel, David and Cohen, Irun R. Reactive Animation Realistic Modeling of Complex Dynamic Systems. ( journal Computer 2005)
DISCARDED: ??

------------------------------------------------------------------------------------
## Kanyaru, J and Coles, M. and Jeary, S. and Phalp, K. Using visualisation to elicit domain information as part of the Model Driven Architecture approach (MDABIZ 2008)
## Snowballing
1. Letelier and Ramos, I. Validation of Conceptual Models by Animation in an Scenario-based Approach. in ACM Conference on ObjectOriented Programming, Systems, Languages, and Applications: Workshop on scenario-based round-trip engineering., 2000. Minneapolis, Minnesota, USA.
2. J. Magee, N. Pryce, D.Giannakopoulou and Kramer, J. Graphical Animation of Behavior Models. in Proceedings of the 22nd International Conference on
Software Engineering, 2000

------------------------------------------------------------------------------------
## Lenk, Matthias and Vitzthum, Arnd. Model-Driven Iterative Development of 3D Web Applications Using SSIML, X3D and JavaScript (Web3D 2012).
* MDD approache for 3D-development applications have been proposed for animation purposes (e.g. 3D scene to animate the robot). 


------------------------------------------------------------------------------------
## Mussbacher, G. and Amyot, D. and Breu, R. and Bruel, J. and Cheng, B. and al. The relevance of model-driven engineering thirty years from now (MODELS 2014)

## Snowballing
### Model understanding can be achieved through animation and visualization
1. Combemale, B., et al.: Introducing simulation and model animation in the mdetopcased
toolkit. In: 4th European Congress Embedded Real Time Software, ERTS (2008)
2. Goldsby, H.J., Cheng, B.H.C., Konrad, S., Kamdoum, S.: A visualization framework for
the modeling and formal analysis of high assurance systems. In: Wang, J., Whittle, J.,
Harel, D., Reggio, G. (eds.) MoDELS 2006. LNCS, vol. 4199, pp. 707–721. Springer,
Heidelberg (2006)
3.  Radfelder, O., Gogolla, M.: On better understanding UML diagrams through interactive
three-dimensional visualization and animation. In: AVI. ACM (2000)
4. Sol, E., Harel, D., Cohen, I.R.: Reactive animation: Realistic modeling of complex dynamic systems. Computer 38(1), 38–47 (2005)

------------------------------------------------------------------------------------
## Meszaros, Tamas and Feher, Peter and Lengyel, Laszlo. Visual Debugging Support for Graph Rewriting-Based Model Transformations (EuroCon 2013).
* The authors have introduced the visual traceability and the debugging of transformations (i.e. the runtime behavior) that support the continuous animation of the modifications performed on the models.
* The solution facilitates the step-by-step execution of model transformations, the visualization of the overall state of the transformation and also supports individual matches. 
* Furthermore, it provides the possibility to influence the behavior of the transformation at runtime.
* Case study from the MATLAB Simulink domain.

------------------------------------------------------------------------------------
## R. Vargas, Georgina Arellano, Hector D. Beltran, Leopoldo Zepeda-Sánchez, R. Quintero, L. Vega. MDA Game Design for Video Game Development by Genre:
* The authors present a metamodel to design and  generate a 2D game  that allows the specification for a high level abstraction independently of platform. MoDELS 2013.


------------------------------------------------------------------------------------
## David Harel and Shani Nitzan. Programming Animation Using Behavioral Programming. International Publishing Switzerland. 2015.

* The authors adapt behavioral programming to define discrete and continuous behavior, which are then run simultaneously, interacting with each other, and resulting in a smooth hybrid animation.
## Snowballing
1. Behavioral programming (BP) is a recently proposed scenario-based programming paradigm that centers on natural and incremental specification of behaviors: Harel, D., Marron, A., Weiss, G.: Behavioral programming. Commun. ACM 55(7), 90–100 (2012).
2. Yu, Q., Terzopoulos, D.: A decision network framework for the behavioral animation of virtual humans. In: Proceedings of the 2007 ACM SIGGRAPH/Eurographics Symposium on Computer Animation, pp. 119–128. Eurographics Association (2007).
3. Devillers, F., Donikian, S.: A scenario language to orchestrate virtual world evolution. In: SCA 2003: Proceedings of the 2003 ACM SIGGRAPH/Eurographics Symposium on Computer Animation, Aire-la-Ville, Switzerland, Switzerland, pp. 265–275. Eurographics Association (2003)

------------------------------------------------------------------------------------
## Ana Lavalle, Alejandro Maté, Juan Trujillo. Requirements-Driven Visualizations for Big Data Analytics: a Model-Driven approach. ER 2019.
DISCARDED: No animation in this paper



------------------------------------------------------------------------------------
## Thomas Reiter, Manuel Wimmer and al. Towards a runtime model based on colored Petri-nets for the execution of model transformations. Workshop on Models and Aspects, 2007.
* The authors have presented a M2M transformation’s execution state based on colored Petri-nets. 
* In addition, a TROPIC prototype (TRansformations on Petri-nets In Color) for debugging purposes and visualization of a transformation’s state.

------------------------------------------------------------------------------------
## Akram Idani1, Yves Ledru and al. Incremental Development of a Safety Critical System Combining formal Methods and DSMLs − Application to a Railway System. FMICS, 2019.
* The authors make DSL provable and also executable through the animation of their expected behaviour.
* Operational semantics of these models are described using high-level Petri-nets, especially coloured Petri-nets (CPnets).
* The framework is engineered using EMF and Sirius.
## Snowballing
* As perspective, author plan to integrate the animation of behavior in **AsmetaVis**, but we would like to make the process of
building animators as automatic as possible.
1. domain model animation: **Meeduse and ProB animator**:  Leuschel, M., Butler, M.: ProB: an automated analysis toolset for the B method.
STTT 10(2), 185–203 (2008). 
* ProB provides a visual representation of the model execution (or model animation) allows automatic animation of B models.
* **B-Motion Studio** allows to create visualizations for B/Event-B models and invoking the animator ProB: Leuschel, M., Bendisposto, J., Dobrikov, I., Krings, S., Plagge, D.: From Animation to Data Validation: The ProB Constraint Solver 10 Years On, pp. 427–446. Wiley, Hoboken (2014)
* **ViBBA** was a tool for building an animator for ASMs: Gargantini, A., Riccobene, E.: ViBBA: a toolbox for automatic model driven animation. In: Proceedings of SIMVIS 2005, pp. 101–114. SCS Publishing House
(2005)
* Ladenberger, L., Bendisposto, J., Leuschel, M.: Visualising Event-B models with B-Motion studio. In: Alpuente, M., Cook, B., Joubert, C. (eds.) FMICS 2009. LNCS, vol. 5825, pp. 202–204. Springer, Heidelberg (2009)
*  GROOVE as MetaCASE tool: An interpreting simulator is available which is visual, discrete, and hand-driven or automatic. The exploration of
the state space is animated by color changes. -  a simulator is visual, animated simulations is supported, the simulation discrete animated
results,  animate a model transformation with a visual form:  movements, color changes, size changes, change of visibilities???


------------------------------------------------------------------------------------
## Dorian Leroy, Erwan Bousse, Manuel Wimmer, et al. Behavioral interfaces for executable DSLs. SoSyM 2020.

------------------------------------------------------------------------------------
## Joao Saraiva. Design, Implementation and Animation of Spreadsheets in the Lrc System. Computer Science. 2004.

------------------------------------------------------------------------------------
## Fabien Coulon, Thomas Degueule, Tijs van der Storm, Benoit Combemale . Shape-Diverse DSLs: Languages without Borders (Vision Paper). ACM SIGPLAN. 2018
* This Vision Paper presents A Shape-Diverse FSM Language.
* The FSM interpreter written in Rascal update its own representation of an FSM model after each execution step and synchronize it with the representation of the same model in EMF for animation purposes.
*  Graphical animator for debugging Finite-State Machine (FSM) models.
------------------------------------------------------------------------------------
## Bassim CHABIBI, Adil ANWAR, Mahmoud NASSAR. Model Integration Approach from SysML to MATLAB/Simulink. JDIM. 2018.
------------------------------------------------------------------------------------
## Radfelder, Oliver and al. Visualization of Formal Specifications for Understanding and Debugging an Industrial DSL. AVI. 2000.
* There exist various approaches for visualizing a formal specification and its execution (animation).
*  In this work, the authors provide the domain-specific visualization of DSL formal specifications to support understanding and debugging of DSL programs via animation of their specifications.
* The visualization animates the DSL diagrams by projecting on them the high-level semantics concepts, such as a subsystem buffer and an execution
dependency of subsystem actions, in contrast with the low-level semantics concepts commonly used in debugging, such as call stack, variables, and line-by-line execution. 
*  In this work, the authors apply one of the Rodin tools to Event-B specifications of the DSL. Namely, we employ BMotion Studio for visualizing animation (i.e. execution of specifications) of various DSL programs. 

## Snowballing: Teaching purpose/Learning mode
Leuschel, M., Samia, M., Bendisposto, J.: Easy graphical animation and formula
visualisation for teaching B. In: The B Method: From Research to Teaching (2008)

------------------------------------------------------------------------------------
## Benoit Combemale, Olivier Barais, Cédric Brun and al. A Solution to the TTC’15 Model Execution Case Using the GEMOC Studio. Transformation Tool Contest. 2015.
* Sirius Animator is used to develop a graphical animator, the GEMOC execution engine is used to execute the conforming models according to the operational semantics (xDSMLs).
* A model animator parameterized by the graphical representation defined with Sirius Animator to animate executable models.
* withAnimationAndTrace: execution within the GEMOC modeling workbench, with support of the animation and of the trace management

------------------------------------------------------------------------------------
## Akram Idani, German Vega, Michael Leusche. Applying formal reasoning to model transformation: The Meeduse solution. TTC- 2019.
* Meeduse, combined with ProB, provides three strategies: random animation, interactive animation and model-checking.
* Animator: in Meeduse, animation of B specifications is done using the ProB tool.
* The component Animator asks ProB to animate B operations and gets the reached state by means of B variable valuations. Then, the Animator translates back these valuations to the initial EMF model resulting in automatic synchronization of the model.
* Apply the Meeduse’s Animator synchronization capabilities to produce the resulting EMF output model from a given input model.

------------------------------------------------------------------------------------
## van Amstel, Marcel and van den Brand, Mark and Serebrenik, Alexander. Traceability Visualization in Model Transformations with TraceVis. ICMT. 2012.
------------------------------------------------------------------------------------
## Joost van Pinxten and Twan Basten. Motrusca: interactive model transformation use case repository, YDS, 2014.
DISCARDED
* As the title suggests, this paper presents an interactive use case repository of model transformation languages and tools available
------------------------------------------------------------------------------------
## Meng Zhu, Alf Inge Wang. Model-Driven Game Development: A Literature Review. CSUR, 2019
DISCARDED
* A Literature Review of  languages are  intended for a game design specification.
------------------------------------------------------------------------------------
## Akram Idani. Formal model-driven executable DSLs : Application to Petri-nets. DETECT. 2020.
* Meeduse tool and showed how to bridge the gap between MDE and a proof-based formal approach. 
* Meeduse tool provides and interactive animation, which is useful for domain experts
* MeeNET a proved Petrinet designer and animator powered by Meeduse and built on top of PNML (Petri-Net Markup Language).
## Snowballing
**The Gemoc studio** was applied together with _the Kermeta language_ to define _the Petri-net DSL_ and debug its execution using an
animation technique. 
1. Deantoni J (2016) Modeling the behavioral semantics of heterogeneous languages and their coordination. In 2016 ArchitectureCentric Virtual Integration (ACVI), pages 12–18
2. Bousse E, Leroy D, Combemale B, Wimmer M, Baudry B (2018) Omniscient debugging for executable dsls. J Syst Softw 137:261–288

------------------------------------------------------------------------------------
## Gogolla Martin and Bohling  Jorn and Richters  Mark. Validating UML and OCL Models in USE by Automatic Snapshot Generation. Software and Systems Modeling. SoSyM, 2005.
* The authors propose an approach for animating and testing UML class diagrams in order detects errors in the early development stages of UML model development. 
* The authors define the notion of a snapshot for testing UML designs. A snapshot is an object diagram that represents system
states at any time with objects, attribute values and links. Snapshots can be declaratively defined using a language called ASSL.
* Other work propose an approach focuses on animation: I. Oliver and S. Kent. Validation of object-oriented models using animation.
In Proc. EuroMicro, Vol. 2, pages 2237–2243. IEEE, Los Alamitos, 1999.
* **Other References:**
1. C. Ermel. Simulation and Animation of Visual Languages based on Typed Algebraic Graph Transformation. PhD thesis, Technische Universität Berlin, Fak. IV, Books on Demand, Norderstedt, 2006.
2. Dinh-Trong, T.T., Ghosh, S., France, R.B., Hamilton, M., Wilkins, B.: UMLAnT: An eclipse plugin for animating and testing UML Designs. In: Storey, M.D., Burke, M.G., Cheng, L., van der Hoek, A. (eds.) ETX. pp. 120–124. ACM (2005)

# Bassim Chabibi, Mahmoud Nassar. SimulML A DSML for Simulating SysML Models, Journal of Computing Science and Engineering, 2019
THIS PAPER SHOULD BE DISCUSSED

# Duhil Christophe and Babau Jean-Philippe and Lepicier Eric and Voirin Jean-Luc and Navas Juan. Chaining Model Transformations for System Model Verification Application to Verify Capella Model with Simulink. MODELSWARD. 2020
Description of approach that analyze dataflow diagrams of a modeling tool "Capella" and transform its to a Simulink model. No animation at all.

# Dorian Leroy, Erwan Boussey, Manuel Wimmerz, Benoit Combemalex, Wieland Schwinger. Create and Play your Pac-Man Game with the GEMOC Studio. MODELS 2017.
* The authors present a demo paper by playing a Pac-Man game in the language workbench of the GEMOC Studio.
* User Interface developed on JavaFX for the Pac-Man DSL to receive stimuli sent to models.

# Colin Atkinson, Ralph Gerbig, Noah Metzger. On the Execution of Deep Models. MODELS 2015
### Interesting Remarks
* This work _Deep modeling environment Melanee_ for model execution and simulation
* Deep Model representing the executed game (left-hand side) and the Game Engine executing the deep model (right-hand side). 
* The model is implemented in the deep modeling environment Melanee and the game engine is implemented in Java.
* Both parts communicate via sockets
* The model can then be updated by importing the simulation/execution trace back into the modeling tool.
# El Arbi Aboussoror, Ileana Ober, Iulian Ober. Seeing Errors Model Driven Simulation. MODELS 2012
* I can't download this paper.
# Claudia Ermel, Simulation and Animation of Visual Languages based on Typed Algebraic Graph Transformation. Thesis for: PhD. 2006.
* This thesis is to improve the validation process for visual behavioral models by providing a formal framework and tool support for simulation and animation based on graph transformation.
* A simulation specification is mapped to an animation by so-called simulation-to-animation model-and-rule transformation (S2A transformation).
* S2A mapping is specified formally.
* S2A requires semantical correctness and completeness of the resulting model in the animation view.
* Design and implementation of a prototypical tool by The extensions of GENGED. 

# Erwan Bousse, Tanja Mayerhofer, Benoit Combemale and al. Advanced and efficient execution trace management for executable domain-specific modeling languages. SoS'19
## Interesting remarks
* The authors propose a MM of model executions traces required by dynamic V&V. 
* The author have mentioned that observing the in-place modifications of a model can be acheived by graphical animation.
# Frédéric Devillers1 and Stéphane Donikian. A Scenario Language to orchestrate Virtual World Evolution. ACM SIGGRAPH. 2003.
DISCARDED

# Heinrich C. Mayr, Sudha Ram, Wolfgang Reisig, and Markus Stumptner. Next Generation Domain Specific Conceptual Modeling Principles and Methods. Dagstuhl Reports. 2019
## Using High-level Petri Nets in Domain Specific Language Design/ Integrated Simulation of Domain-Specific Modeling Languages with Petri Net-Based Transformational Semantics
### GENERAL REMARKS (I read only the abstract, i cannot download the paper!!) 
* Gap: The problem with transformational approaches is that the inspection of the system during execution is not possible in the original representation. 
* This contribution focuses on the provision of simulation and animation feedback for models.
* The RMT proposed approach (Renew Meta-Modeling and Transformation) applies transformational semantics using Petri net formalisms as target languages in order to produce quick results for the development of modeling techniques.
* States, state changes / transitions, events, processes and related terms (firing, activation, conflict resolution, synchronization etc.) can be covered with RMT in the development of DSLs..

# Hung Tran Van, Axel van Lamsweerde, Philippe Massonet, Christophe Ponsard. Goal-Oriented Requirements Animation. RE’04
* The paper present an how to animate a goal-oriented requirements models (i.e. checking software specifications). 
* The authors call _simulation the execution of a model_ and _animation the visualization of a simulation_ in some graphical form. 
* During animation of a requirements model, the user can use _the Animation Watchdog_ to monitor/debug incorrect goal.
* The tool: **(1)** automatically GSMs (generates parallel state machines) from goal operationalizations, **(2)** instantiates those machines to specific instances created by users at animation time, **(3)** executes them from concurrent events input by multiple users, **(3)** monitors property violations at animation time, and **(4)** visualizes concurrent simulations in terms of animated scenes.
## Istvan Rath, David Vago, Daniel Varro. Design-time Simulation of Domain-Specific Models by Incremental Pattern Matching. VLHCC 2008
DISCARDED: No animation in this paper
# Jean-Marie Gauthier, Fabrice Bouquet, Ahmed Hammad, and Fabien Peureux. A SysML Formal Framework to Combine Discrete and Continuous Simulation for Testing. ICFEM 2015
## Interesting remarks
* This paper introduces a formal SysML-based framework to combine both discrete and continuous simulation to validate physical systems at the early stage of development.
* The paper combines the discrete behaviours (i.e. animation) of SysML models with the continuous aspects (i.e. simulation) described by Modelica formula.
* The animation in this paper  is defined as a discrete evaluation of the model.
* Simulation in this paper means real-time simulation of the model in a continuous-time process.
* The authors describe the test engine that enables to animate SysML models and apply Model-Based Testing (MBT)  strategies to provide early validation of functional and non-functional properties.
* For animation purpose, state machines are defined. 

# Jeff Magee, Nat Pryce, Dimitra Giannakopoulou and Jeff Kramer. Graphical Animation of Behavior Models
* **I think that animation is deﬁned at the code level** ? (Technically, Animations are described by an XML document that is used to generate a set of JavaBeans)
* The  motivation of this work is  to explore the value of graphic animation in validating behavioral models against requirements and in communicating the results of model analysis. 
* The paper presents the firm semantic foundation on which animations are constructed (i.e. compositional
animation development)
* An animation is broken down into a set of activities. 
* Each animation activity corresponds to a single clock variable in the timed automata model
* Each animation activity consists of a _command_ to start the activity and one or more _conditions_ that it signals as the animation progresses. 
* Animation activities are associated with model action labels using two relations:  **Actions** and **Controls**. 
* _The Actions relation_ maps _model action_ labels to _animation commands_.
* _The Controls relation_ maps _action labels_ to _animation conditions_.

# Julien Deantoni, Modeling the Behavioral Semantics of Heterogeneous Languages and their Coordination. ACVI 2016
* Use the GEMOC studio (Sirius animator).
* This paper show how to support the concurrent and coordinated execution between heterogeneous behavioral models.
* To see a marked graph model under simulation, authors augmented the language definition with a graphical syntax defined in Sirius and a graphical animation defined with the Sirius animator.
* The designer still has access to the animation and debugging possibilities for all the models. 
# Leuschel, Michael and Bendisposto, Jens and Dobrikov, and al. From Animation to Data Validation The ProB Constraint Solver 10 Years On. Formal Methods Applied to Complex System2014
## Interesting remarks
* The animation PROB and model checking capabilities have helped many users understand and debug B specifications (e.g. no deadlock can appear) .
# Michael Leuschel, Michael Butler. ProB an automated analysis toolset for the B method. STTT. 2008.
## Interesting remarks
* ProB’s animation facilities allow users to gain confidence in their specifications. 
* The first graphical user interface of the ProB animator was developed using the Tcl/Tk library of SICStus Prolog.
# Sema Çam, Orcun Dayibas Orcun, Dayibas Bilge, Kaan GörürBilge and al. Supporting-simulation-experiments-with-megamodeling. 2018
DISCARDED
# SIMON VAN MIERLO, HANS VANGHELUWE. Extending Explicitly Modelled Simulation Debugging Environments with Dynamic Structure. TOMACS 2020
DISCARDED
# Tim Miller, Paul Strooper. Model-Based Specification Animation Using Testgraphs. TECHNICAL REPORT. 2002
## Interesting remarks
* This paper presents a framework for systematically animating specification actions using test graphs  to chek properties and the behaviour of specification.
* Test graphs is a  directed graphs that partially model the specification being animated (i.e. the possible states and transitions of a specification).
* Sequenes for the animation are derived by traversing the testgraph.
* A tool support is presented to help users construct  testgraphs and automate their traversal.
# Yentl Van Tendeloo, Hans Vangheluwe. THE MODELVERSE A TOOL FOR MULTI-PARADIGM MODELLING AND SIMULATION, winter simulation conference 2017
DISCARDED

# Benoit Combemale, C´edric Brun, Jo¨el Champeau, Xavier Cr´egut, Julien. A Tool-Supported Approach for Concurrent Execution. ERTS 2016
* The authors use the GEMOC methodology and studio to define the behavioral semantics and coordination of mode automata and data flow.
* TA prototype named xCapella, an extension of Capella that supports the execution and animation of behavioral models based on Sirius Animator framework.

# Torsten Strobl1 and Mark Minas. Specifying and Generating Editing Environments for Interactive Animated Visual Models. EASST. 2010.
* This paper describes another approach in which graphs represent the currently changing model and GTs are used to start, stop and modify animations.
* Graph Transformation (GT) (i.e. model behavior)  used to represents  interactive animated visual models If the system behavior includes
multiple, independent animations in different parts of the model at the same time.
* The behavior is described as a discrete event system with specified events for interactive and animated visual languages.
* The visual representation of a model is determined by the current state of the state-transition-system and the current time.
* The static structure of a visual model by typed attributed graphs and, state transitions correspond to graph
modifications (GTs specify these modifications). The different edge types representing a state.
* To select appropriate GTs, scheduling internal events must be calculated.
* A partial morphism must have been determined when the event has been "scheduled" after the last graph modification.)
* The left-hand side of the GT rule specifying the effect of the event.
* The specification of an internal event type consists **of a graph transformation rule**
**with application conditions** and a related **time calculation rule. **. The static position (x,y), the position for each animation is calculated using the time difference and a linear (or accelerated) movement.
* An external event type can be specified with a rule only.
# Leuschel, Michael and Bendisposto, Jens and Dobrikov, Ivo and Krings, Sebastian and Plagge, Daniel. From animation to data validation the ProB constraint solver 10 years on. Wiley .2014
# Ermel, Claudia and Ehrig, Hartmut. Behavior-preserving simulation-to-animation model and rule transformations. Electronic Notes in Theoretical Computer Science. 2008
* The authors used a model transformation to define the mapping from simulation steps to animation steps of radio clock









 









 




 












