- Date : April 5-6, 2018
- Place: La Rochelle, France (UMR LIENSs, 2 rue Olympe de Gouges, 17000 La Rochelle)
- Local organizers: TBC
- Online meeting on Pharo Discord channel #cormas - Discord invitation here: http://discord.gg/Sj2rhxn
# Attendees 
- Nicolas Becu
- Nick Papoulias
- Christophe Le Page by Discord confcall (see above) from Brasilia (-5 hours from Paris time)
- Pierre Bommel
- Hernán Morales Durand by Discord confcall (see above) from  Buenos Aires (-4 hours from Paris time)
- Etienne Delay
- Bruno Bonté
# Prepare your Pharo image before attending

Load the last CORMAS dev version in a Pharo 6.1 image : 

```Smalltalk
Metacello new
  smalltalkhubUser: 'SergeStinckwich' project: 'CORMAS';
  configuration: 'Cormas';
  version: #development;
  load: 'All'.
```

# Topics (TBC)
- ongoing and future developments to be schedule for cormas dev on Pharo
    - UI development
    - features for interactive modeling and simulation
- ongoing research on Cormas development for Participatory modelling (miscellaneous ongoing dev projects to enhance Cormas kit for Participatory modelling)
     - current devs by Pierre on Cormas (Cormas VW or Cormas pharo)
     - current devs by Nico on Cormas (Cormas VW)
     - ..others
- Training: Pharo for modelers (session covering Pharo usage, libraries and material related to ABMs)
- Discussion around code and model versioning and repositories
- Reflexion on interactive modeling and simulation within Participatory modeling
- a tutorial “Cormas-pharo for dummies”
     - how to install
     - how to test and run and current cormas version
     - how to use github to get info on
         - what are the ongoing developments
         - what is everyone doing at present
     - how to use github to contribute,
         - inform others on what we are working on
         - post new code development

# Program (TBC)
- April 5th Morning
     - Introduction (1 hour)
     - open slot (1 hour)
     - Installing Pharo
     - HCI Conceptualization & Languages for ABMs (1 hour of presentation and discussion) - by Nick and Nico
- April 5th Afternoon
     - Training: Pharo for modelers (training session covering Pharo usage, libraries and material related to ABMs) -- by Nick (1 hour session)
     - Porting current VW UI (Packages and current status -- Hernán -- Connection with OpenPonk)
     - General Strategy for Pharo port (versioning and responsibilities).
- April 6th Morning
     - ongoing research on Cormas development (optional ++ habitus / distribution)
          - Graphical editor of simple user interface - Cormas VW (Nico)
          - enhancing the Visualization-Probes menu - Cormas VW (Nico)
- April 6th Afternoon
     - Training: Pharo for modelers (training session covering Pharo usage, libraries and material related to ABMs) -- by Nick (1 hour session)
     - Pick/Show a "large" VW Model that can be used for Testing (+R-Bridge, Sensitivity Analysis)
     - open slot (1 hour)

## NOTE for Linux ##
Some issues known with Linux 64 bis. So users need to install some [stuff before](https://pharo.org/gnu-linux-installation) using cormas !

        sudo dpkg --add-architecture i386 
        sudo apt-get update 
        sudo apt-get install libx11-6:i386 
        sudo apt-get install libgl1-mesa-glx:i386 
        sudo apt-get install libfontconfig1:i386 
        sudo apt-get install libssl1.0.0:i386
        sudo apt-get install libcairo2:i386

once is done you can run pharo 64 AND/OR 32 

### Installation frome scrach 
We can run a image with pharo `./pharo ~/files/mybestCormas.image`



# Workshop outputs

We aggree on serevarl development directions on which we can work
Development Directions for Cormas-Pharo 
v. 2018-04-06 : 
Attendees: Nico, Bruno, Nick, Pierre, Etienne, Hernan, Serge

1. (Nick, Hernan, Nico) Meeting with Hernan at the end of the April in order to integrate the Spec development with the simulation visualisation done by Jigyasa: https://github.com/jigyasa-grover/CORMAS-Pharo 
2. Bruno will provide the package to pilot Cormas from R in order to do simulations plans + an example  model + documentation
3. Pierre will provide documentation about the sensitivity analysis module which is already in CormasVW and which is also in the Pharo port
4. Nick+Nico: integration of GIS (Geranium project -- Pharo functionality ++  Continuous or Large-Grid Space) in Cormas core

    4.1 Does that need ESRI support?? http://smalltalkhub.com/#!/~hernan/Shapes
    4.2  Etienne, Nico and who ever wants, want to work on a study case for GIS integration in the cormas core, which would be a fire diffusion model on top of a vectorial representation of a territory that can be downloaded from openStreetMap
5. Serge: Move from SergeStinckwich to Cormas to gemstone repository: http://ss3.gemstone.com/  -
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
7. Nick+Serge+Alex Bergel (eventually EVERYONE): Develop a Roassal-Cormas package.
8. Having more ToyModels to test the port to Pharo
    8.1  (Nico) Cormas Distribution example on VW version --> NewDistrict model. 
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
