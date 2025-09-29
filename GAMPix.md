This page discusses the GAMPix charge readout design.  It will also briefly discuss some similar charge readout designs deployed in other TPCs for additional context.

# GAMPix

**GAMPix** stands for **Grid-Activated Multi-scale Pixel Readout**.  It is a two-stage design which utilizes a coarse inductive charge readout plane in front of a dynamically-switched fine-grained pixel collection plane.  This design allows for low-noise measurement of total charge, and fine-grained imaging of spatial arrangement with power consumption that scales with the size of the signal, not the size of the detector.

## GammaTPC

GammaTPC is a design for a space-based LArTPC, aimed at measuring MeV-scale gamma rays, a regime which is currently not well served by existing telescopes.  Read more in [the paper](https://arxiv.org/abs/2502.14841).

## GAMPix for DUNE

Because of its low-power, scalable design, this concept is being investigated as a possible charge readout technology for DUNE phase II.

# Other Charge Readout Designs

## Wire TPC

The traditional design for a time projection chamber uses a set of wire planes, typically with a single collection plane and two induction planes.  Each of these planes is made up of parallel wires with a given pitch (typically around 5mm), and the planes themselves are rotated such that the wires are offset by $60^\circ$ from one plane to another.  This gives each plane a slightly different projection of the 3D arrangment of drifting charge, and by combining the three measurements, a 3D image can be recovered.

## LArPix

LArPix is a pixelated realization of the anode charge readout.  It was first implemented in the ArgonTube demonstrator at the University of Bern, and simplifies the wire plane design by using 2-dimensional segmentation of the anode in a single plane (i.e. pixelization).  The result is a simpler readout with less ambiguity in discerning the true 3D arrangement of charge in the TPC volume, since no tomographic reconstruction is required. 

## QPix