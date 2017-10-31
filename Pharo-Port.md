# About 

Main page for documentation about the Cormas Pharo port.

# Installation

To install the developement version in Pharo 6, please evaluate:

```smalltalk
Gofer new
   url: 'http://smalltalkhub.com/mc/SergeStinckwich/CORMAS/main';
   package: 'ConfigurationOfCormas';
   load.
(Smalltalk at: #ConfigurationOfCormas) loadDevelopment
```

# Logical Structure

The Cormas package in Pharo is currently being structured initially in the Metacello Configuration class (ConfigurationOfCormas). It will be updated to the newer Baseline "format" suitable for GitHub integration in the future.

Currently the Metacello groups are:

* Core: Basic classes (Connect, Entities, Communication)
* Models: Core + Models (Conway, ECEC, FireAutomata, etc.)
* Tests: Core + SUnit tests
* UI: Core + Spec UI code
* All: Everything

# UI

## Notes

* UI uses Spec and SpecUIAddOns widget libraries. Spec is currently loaded by default in most official Pharo images. 
* SpecUIAddOns ([http://www.smalltalkhub.com/#!/~hernan/SpecUIAddOns](http://www.smalltalkhub.com/#!/~hernan/SpecUIAddOns)) is a library on top of Spec, which contains helper classes and convenience methods.
* All UI classes based in Spec are prefixed with CMSpec. 
* Roassal2 will be used to draw figures.
* ProjectFramework ([http://www.smalltalkhub.com/#!/~hernan/ProjectFramework](http://www.smalltalkhub.com/#!/~hernan/ProjectFramework)) is used to generate project UI and support classes for project management.
* In CORMAS for Pharo, one should load .st (Smalltalk source) files instead of VisualWorks parcels (.pcl).

* The Cormas class which has too many responsabilities (377 instance methods, 301 class methods) has been splitted into several classes: 
  * CMProjectModel for specific model behavior 
  * CMProjectApplication for global Cormas application behavior.
  * CGStCormas for code generation
* All strings are accessed through a translator class (CMTranslator) to support multiple languages.
* EntityAdditionInterface (UI class) was splitted in 3 classes: 
  * CMSpecAgentAddInterface (for social entities), 
  * CMSpecEntityAddInterface (for spatial entities) and 
  * CMSpecPassiveAddInterface (for passive entities)

## Ported/Porting in progress

* Metacello (ConfigurationOf) preparation (Completed)
* NSI Installer Script (Completed)
* Project Model (Completed)
  * FSM (Completed)
    * Disable/Enabled menu entries (Completed with bugs)
    * Translation menu (ToDo)
* Translator Model (Completed)
* CORMAS Windows
  * Entity Addition
    * Social (Completed)
    * Spatial (Completed)
    * Passive (Completed)
  * Model Comments (Completed)
* Confirmation before launching (80%)
* Probes (ToDo)
  * Attributes (80%)	
  * Initial number of instances (ToDo)
  * PoV Setter (ToDo)
  * Picture Library (ToDo)
  * Image Editor (ToDo)
  * Figure Editor (ToDo)
  * Diagram Chooser (ToDo)
  * Visualization Charts (ToDo)
  * Visualization Space (ToDo)
  * Simulation Interface (ToDo)
  * Simulation Parameters (ToDo)
  * Simulation Information (ToDo)
  * Stochastic Analysis setter (ToDo)
  * OAT Analysis setter (ToDo)
  * Create instances
 * CodeGenerator
   * Templates (Working)
   * Integration (Completed)

The following expressions are available to test the ported UI code:

```Smalltalk
" Open main window "
CMSpecProjectWindow open.

" Open model comments UI "
CMSpecModelComments new openWithSpec.

" Open window to configure interface when adding spatial entity "
CMSpecEntityAddInterface new openWithSpec.

" Open window to configure settings before launchin simulation "
CMSpecConfirmBeforeLaunch new openWithSpec.
```

## UI Helpers for porting Spec code

### CodeGenerator

The CodeGenerator package ([http://www.smalltalkhub.com/#!/~hernan/CodeGenerator](http://www.smalltalkhub.com/#!/~hernan/CodeGenerator)) is available in Pharo and can help to perform automatic code generation which can help in the Cormas port to Pharo. 

To install the CodeGenerator, please evaluate the following code:

```Smalltalk
Gofer it
    smalltalkhubUser: 'hernan' project: 'CodeGenerator';
    configuration;
    loadDevelopment.
```

Once loaded, the following expression can be used to create a Spec UI template which later can be customized to add UI (composable) models, layout, events, etc.

```Smalltalk
CGStSpec new
	targetClassCategory: 'Cormas-UI';
	targetClassPrefix: 'CMSpec';	
	targetClass: 'EntityAddInterface';
	addInstanceVariablesWithAccessors: #('entityName' 'entityElementType' 'toolbar');	
	title: 'Create a kind of Entity';
	generateMethods;
	generateClassMethods.
```

## Screenshots

![](https://k61.kn3.net/A/C/6/A/6/1/7CD.png/6/1/7CD.png)

![](https://k61.kn3.net/B/2/1/C/7/E/EBF.png)
![](https://k60.kn3.net/4/5/9/1/D/C/0A6.png)
![](https://k61.kn3.net/F/A/2/9/F/E/8A4.png)
![](https://k60.kn3.net/5/D/D/B/C/B/FB0.png)
![](https://k60.kn3.net/9/B/5/1/5/1/BD1.png)
![](https://k60.kn3.net/8/2/F/6/A/A/B97.png)
![](https://k61.kn3.net/A/7/9/8/A/C/732.png)
![](https://k60.kn3.net/2/B/8/A/F/6/24E.png)
![](https://k60.kn3.net/4/8/5/E/2/C/40A.png)
![](https://k61.kn3.net/3/E/5/4/C/3/6BF.png)
![](https://k60.kn3.net/C/D/2/C/4/4/9FA.png)
![](https://k61.kn3.net/C/A/8/2/1/1/BFF.png)
