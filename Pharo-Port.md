# About 

Main page for documentation about the Cormas Pharo port.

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
* Roassal2 will be used to draw figures 

## Already ported

The following expressions are available to test the ported UI code:

`CMSpecModelComments new openWithSpec.`
`CMSpecEntityAddInterface new openWithSpec.`

