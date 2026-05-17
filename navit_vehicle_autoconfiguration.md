# Autoconfiguration of vehicle plugins 
## Current state
Currently all vehicle plugins need to be configured by the user to get navit working

## The goal
We should work on allowing Autoconfiguration as part of the default navit configuration to enhance the user experience.

## How to acive this
To be able to allow Autoconfiguration we need to do two things:
- Get the core to support Autoconfiguration
- Add the Autoconfiguration feature to each possible plugin

# The Proposal
## Core
When loading each plugin we check if in addition to a plugin_init function also a plugin_autoconfiguration exists

## plugin 
When a plugin has the ability to do auto configuration it can implement the function plugin_autoconfiguration which performs checks to identify if it can activate itself or if it is unable to do so. If the checks are successful it will configure itself and add its configuration to the config via a provided interface. This interface will be compatible with the attrs but different from the main xmlconfig