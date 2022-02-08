# GENERAL REMARKS

1. Many contributions provide animation at the **code level**: these should be excluded by an _**exclusion criterium**_!

# READINGS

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


## Pasternak, Michal and Kahani, Nafiseh and Bagherzadeh, Mojtaba and Dingel, Juergen and Cordy, James R. Simgen. A Tool For Generating Simulations And Visualizations of Embedded Systems On The Unity Game Engine (MoDELS 2018)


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


## Troya, Javier and Rivera, Jose E. and Vallecillo, Antonio. Simulating Domain Specific Visual Models by Observation (SCS 2010)

**THIS PAPER SHOULD BE DISCARDED**

This paper talks about DS**V**M: the **visual** representation of model transformations (in this case, MT expressed in graph-based trafo languages): 
1. A graph-based transformation is written visually: the LHS, RHS and NAC are expressed using a _visualisation mapping_ from the MM classes to visual components, with basic rendering of class' attributes.
2. an execution engine computes a transformation from a model M, producing model M', then the visualisation mapping provides a visual model. 



# Snowballing

1. Combemale, Benoir and Cregut, Xavier and Giacometti, Jean-Pierre and Michel, P. and Pantel, Marc. Introducing Simulation and Model Animation in The MDE Topcased toolkit. (ERTS 2008)

2. Mayerhofer, Tanya and Langer, Philip. Moliz: A Model Execution Framework for UML Models (MW 12)

3. Becker, Steffen and Koziolek, Heika and Reussner, Ralf. The Palladio Component Model For Model-Driven Performance Prediction (JSS 2009)

4. Al-Mamun, Md Abdullah and Berger, Christian and Hansson, Jorgen. MDE-Based Sensor Management and Verification For A Self-Driving Miniature Vehicle (DSM 2013)
3D environments are useful to visualise sensor layout on self-driving vehicles.

Craighead, J. and Murphy, R. and Burke, J. and Goldiez, B. 5. [A Survey of Commercial and Open Source Unmanned Vehicle Simulators](https://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.89.1143&rep=rep1&type=pdf) (ICRA 2007)
