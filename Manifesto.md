# THIS TITLE refers to itself, ie. yourself - Development Directions for Cormas-Pharo 
v. 2018-04-06 : 

**Attendees**: Nico, Bruno, Nick, Pierre, Etienne, Hernan, Serge

(**Nick, Hernan, Nico**) Meeting with Hernan at the end of the April in order to integrate the Spec development with the simulation visualisation done by Jigyasa: https://github.com/jigyasa-grover/CORMAS-Pharo 

**Bruno** will provide the package to pilot Cormas from R in order to do simulations plans + an example  model + documentation

**Pierre** will provide documentation about the sensitivity analysis module which is already in CormasVW and which is also in the Pharo port

**Nick+Nico**: integration of GIS (Geranium project -- Pharo functionality ++  Continuous or Large-Grid Space) in Cormas core

    4.1 Does that need ESRI support?? http://smalltalkhub.com/#!/~hernan/Shapes
    4.2  **Etienne**, Nico and who ever wants, want to work on a study case for GIS integration in the cormas core, which would be a fire diffusion model on top of a vectorial representation of a territory that can be downloaded from openStreetMap
 5. **Serge**: Move from SergeStinckwich to Cormas to gemstone repository: http://ss3.gemstone.com/  -
    5.1 organize and have a policy about how to contribute to the common repository (with courtesy)
before the move to github later.
6. EVERYONE: Build a common Model where everyone can contribute (maybe Cholera epidemic propagation):
    * With water
    * network
    * epidemic
    * in south!
Something with 2 layers (water table and spatial landscape), where humain agents are situated in the spacial landscape (coordinates). There is a cholera involved in society. 
With several point of views: pov on the landscape + pov on the aquifer.
The human agents (grouped in family networks) use water through well that pump water from the aquifer, but contaminate underground water.
There is a underground water mouvements (simple cellular automata) + superficial water mouvements by river network.
Cholerate diffuses through direct contact between people but also through water contamination.
7. **Nick+Serge+Alex Bergel** (eventually EVERYONE): Develop a Roassal-Cormas package.
8. Having more ToyModels to test the port to Pharo
    8.1  (**Nico**) Cormas Distribution example on VW version --> NewDistrict model. 
    8.2 Aggregates => TSE
    8.3 Networks => ??
    8.4 
9. Be able to use CORMAS headless  (continuous discussion, related also to DSLs)   --> Comment: points 7 and 9 might be developped simultaneously

    Be able to launch, stop, ... a simulation

    Example script:

      ECEC initialize.

      ECEC new initSimulation.

    ...

10. Serge: Organize CORMAS models in a github repository (Cormas-Models group in git + Project per Repo=Repo-Url as Project Identifier) 
 
We should have a Cormas-Model-Validator package? Quality validation, consistency validation 
Lint rules for CORMAS
.env 