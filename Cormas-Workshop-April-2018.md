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
