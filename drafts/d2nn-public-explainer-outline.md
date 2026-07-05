# D2NN Public Explainer Outline

Status: planned public article  
Related repositories:

- [D2NN-ViT-KD-Ver11r-Reproducible](https://github.com/Cyh29hao/D2NN-ViT-KD-Ver11r-Reproducible)
- [D2NN-ViT-KD-final](https://github.com/Cyh29hao/D2NN-ViT-KD-final)

## Working Angle

D2NN is easier to understand if it is introduced as a question:

Can a neural network be implemented through optical diffraction, where trained layers modulate phase or amplitude and the forward pass happens through light propagation?

The article should not oversell the field. A good public explainer should separate:

- the physical idea: passive optical layers and diffraction;
- the computational model: complex-valued propagation, phase/amplitude modulation, detector regions;
- the machine-learning workflow: training in simulation, loss definition, gradient-based optimization;
- the engineering boundary: reproducibility, datasets, checkpoints, fabrication gap, and what a student practice notebook can or cannot prove.

## Draft Structure

1. Why D2NN is interesting: not "AI plus optics" as a slogan, but a different physical substrate for inference.
2. The core mechanism: input field, diffractive layers, propagation, detector readout.
3. How training works in simulation: parameters, loss, backpropagation, constraints.
4. What my Ver11r repository preserves: runnable notebook, smoke tests, version notes, asset preparation, and boundaries.
5. What I still need to learn: stronger optical modeling, physical fabrication constraints, and fair comparison with electronic baselines.

## Writing Rule

The article should be accessible, but not vague. Every simplified explanation should be tied back to a concrete part of the code or the reproducibility archive.

