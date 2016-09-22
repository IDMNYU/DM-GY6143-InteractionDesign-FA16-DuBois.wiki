interaction: a cyclic process in which two actors alternately listen, think, and speak.

dancing with someone -> interaction

group dancing to music -> participation

dancing alone to music -> reaction

hci - human - computer interaction

design
* user-centered design: needs of the end user are given attention at each stage of the design process.
* visibility: users should be able to, at a glance, figure out what they can and cannot do with the interface
* accessibility: users need to be able to navigate quickly and easily through the interface
* legibility: everything should be easy to read
* language: language should be chosen based on the audience
* audience / purpose / context of the application
* heuristic evaluation: examine interface and judge its compliance with recognized principles of usability

jakob neilson:
* simple and natural design (minimalist)
* speak the user's language
* minimize user's memory load (recognition rather than recall)
* consistency
* feedback (system status visible)
* clearly marked exits (user control and freedom)
* shortcuts (flexibility and ease of use)
* good error messages
* prevent errors
* help and documentation

four stages of iterative design: design / test / analyze / repeat

usability
* ease of using a tool: elegance and clarity with the interaction.
    * learnability - how easy is it to figure out?
    * efficiency - once you figure it out, can you do things with it quickly?
    * memorability - once you leave it, can you come back and use it again without 'relearning'?
    * errors - if the user makes a mistake, are they screwed?
    * satisfaction - how pleasant is it to use?

affordances
* the quality of an object or environment that allows an individual to perform an action (james j. gibson)
    * perceived affordances: things that can be done that are practical or sensible
system image
* visible part of device (structure, documentation, etc.)
* designer only talks to the user through the system image; if it's not clear, the user will make a different model
mental models
* conceptual model of the way something works, often constructed from fragmentary evidence
* thermostat example: will a room heat or cool faster if the thermostat is turned all the way to the maximum setting?
    * people construct their own theories: timer (thermostat controls proportion of time), valve (thermostat controls how much heat)
    * both are wrong (thermostat is a switch... no hint given to actual model)

mapping
* relationship between controls and their effects
* take advantage of physical analogies and cultural standards to make the interface natural (http://www.baddesigns.com)

cognitive constraints:
* physical - legos: there's only one way to correctly assemble small lego units
* semantic - when assembling, we know to put the head on top, not the other way around
* cultural - red/white/blue lights go in the right order
* logical - the assembly implies an order

forcing function:
* interlocks - prevent accidental use of a device (force operations to happen in proper sequence)
* lockins - keep operation active preventing someone from stopping it (are you sure you want to quit?)
* lockouts - prevents an event from occurring

interface metaphors
* exploits knowledge that users have of other domains: desktop metaphor for computer

cognitive dimensions
* abstraction gradient 
    * what are the minimum and maximum levels of abstraction exposed by the notation? can details be encapsulated?
* closeness of mapping
    * how closely does the notation correspond to the problem world?
* consistency
    * after part of the notation has been learned, how much of the rest can be successfully guessed?
* diffuseness / terseness
    * how many symbols or how much space does the notation require to produce a certain result or express a meaning?
* error-proneness
    * does the notation induce mistakes in the user?
* hard mental operations
    * how much hard mental processing lies at the notational level, rather than at the semantic level? 
    * are there places where the user needs to resort to fingers or pencilled annotation to keep track of what’s happening?
* hidden dependencies
    * are dependencies between entities in the notation visible or hidden? 
    * is every dependency indicated in both directions? 
    * does a change in one area of the notation lead to unexpected side-effects?
* juxtaposability
    * can different parts of the notation be compared side-by-side at the same time?
* premature commitment
    * are there strong constraints on the order with which tasks must be accomplished? 
    * are there decisions that must be made before all the necessary information is available? 
    * can those decisions be reversed or corrected later?
* progressive evaluation
    * how easy is it to evaluate and obtain feedback on an incomplete solution?
* role-expressiveness
    * how obvious is the role of each component of the notation in the solution as a whole?
* secondary notation and escape from formalism
    * can the notation carry extra information by means not related to syntax, such as layout, colour, or other cues?
* viscosity
    * are there in the notation any inherent barriers to change? 
    * how much effort is required to make a change to a program expressed in the notation?
    * this dimension can be further classified into the following types [1]:
        * 'Knock-On viscosity': a change in the code violates internal constraints in the program, whose resolution may violate further internal constraints.
        * 'Repetition viscosity': a single action within the user’s conceptual model requires many, repetitive device actions.
        * 'Scope viscosity': a change in the size of the input data set requires changes to the program structure itself.
* visibility
    * how readily can required parts of the notation be identified, accessed and made visible?
* design manoeuvres
    * a design manoeuvre is a change in the notation design to alter its position within a particular dimension. this usually results in a trade-off between dimensions. increasing the usability of the notation in one dimension typically reduces its usability in another dimension. this reflects an assumption in the framework that there is no perfect interface and that trade-offs are a fundamental part of usability design.
    * an example of a design manoeuvre is reducing the viscosity of a notation by adding abstraction mechanisms. stylesheets are an example of a notation where this trade-off is made in web design.

cognitive walkthrough
* how easy is it for users to walk through the system and accomplish tasks?
* task analysis: how many steps to do something?

product development lifecycle:
* contextual inquiry: observe as early as possible how people use the interface.

seven stages of action:
* forming the goal
* forming the intention
* specifying the action
* executing the action
* perceiving the state of the world
* interpreting the state of the world
* evaluating the outcome

gulf of execution: gap between what you want and what you can obviously do.
* how well does the system allow someone to do their intended actions directly?
* do the affordances provided by the system match the actions intended by the person?
* bad if not clear what actions need to be done

gulf of evaluation: gap between the action made and telling whether it worked
* how well does the system provide a visible state that can be perceived that is interpretable?
* how much effort must the user exert to interpret the state of the system?

designing for error
* understand cause of error and design to minimize those causes
* make it possible to reverse actions, or make it hard to do what cannot be reversed
* make it easy to discover and correct errors
* think of a user as performing tasks by imperfect approximations.  think of errors as bad approximations.  user feedback is key.
