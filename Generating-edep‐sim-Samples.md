# Overview
## What Is `edep-sim`?
## Detector Simulation Flow

# Getting Started with `edep-sim`
A simple edep-sim call may look something like this:
`edep-sim -g [my_geometry.gdml] -e [number of events] -o [output_destination.root] [g4_configuration.yaml]
## Geometry
This file fully specifies the geometry in which simulation is done, including:
location of physical bodies
materials (by referencing material definitions internal to G4, e.g. liquid argon or steel
"sensitive" volumes within the geometry
## Configuration
This file specifies aspects of the modelling of the physical 
## MPV-MPR Generator
## Output Format
### How to Inspect `edep-sim` Output
show root TBroswer method
show python-style script for getting various simulation data
