# Overview

## What Is `edep-sim`?
[edep-sim](https://github.com/ClarkMcGrew/edep-sim) is a wrapper for [Geant4](https://geant4.web.cern.ch/), a popular toolkit for simulating the passage of energetic particles through materials.  It is a standard implementation of input and output tools, as well as a main program within the G4 framework which reduces the need to re-write similar tools for each G4 application.

## Detector Simulation Flow
In a typical workflow, the modeling of a neutrino detector system is divided into distinct parts:
1. **Simulation of interaction physics**, especially for neutrino interactions with large nuclei, for which existing models are not well-trusted.  This step includes the neutrino-nucleus interaction modelling, as well as any final-state interactions (FSI) which occur as the products traverse the nuclear medium.  Examples of this step are implemented by [Genie](http://www.genie-mc.org/), [NuWro](https://nuwro.github.io/user-guide/).  When sources other than neutrinos are considered, this step may be replaced by e.g. models of atmospheric muon flux (see [Corsika](https://www.iap.kit.edu/corsika/)).
2. **Simulation of the propagation of daughter particles produced by this initial interaction vertex:**  Here, well-known physics models are used to simulate energy deposition by ionization, scintillation, and other interaction processes between energetic particles and a library of materials.  These materials are arranged in space according to a generic geometry descriptor markup language ([GDML](https://indico.cern.ch/event/408139/contributions/979922/attachments/815913/1118019/GDML_CHEP06.pdf)), where sensitive volumes are also described.  The result is a description of the deposited energy (and the processes by which that energy is exchanged) across the sensitive volumes of the detector.
3. **Simulation of the detector mechanisms:**  Complex detector systems may require a more nuanced treatment than a linear response to energy deposited within a region.  For a liquid argon time projection chamber (LArTPC), the processes of recombination, diffusion, and electrostatic/electronic responses must be simulated in detail.  In parallel, light detection systems will measure energy deposited in the form of direct scintillation, as well as secondary light produced during recombination, after they propagate and scatter within the LAr volume.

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
Multi-Particle Vertex (MPV) and Multi-Particle Rain (MPR) are two custom generators implemented by the DeepLearn Physics Collaboration to facilitate training of machine learning models for LArTPC reconstruction independent of specific neutrino interaction models.
## Output Format
### How to Inspect `edep-sim` Output
show root TBroswer method
show python-style script for getting various simulation data
