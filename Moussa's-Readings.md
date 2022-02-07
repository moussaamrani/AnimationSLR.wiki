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






# Snowballing

1. Combemale, Benoir and Cregut, Xavier and Giacometti, Jean-Pierre and Michel, P. and Pantel, Marc. Introducing Simulation and Model Animation in The MDE Topcased toolkit. (ERTS 2008)

2. Mayerhofer, Tanya and Langer, Philip. Moliz: A Model Execution Framework for UML Models (MW 12)

3. Becker, Steffen and Koziolek, Heika and Reussner, Ralf. The Palladio Component Model For Model-Driven Performance Prediction (JSS 2009)

