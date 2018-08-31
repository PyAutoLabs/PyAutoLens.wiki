The following two terms are used to describe the state of a feature / functionality:

- Implemented: the feature is supported in the source-code and its functionality is fully united tested. However, it does not currently work in the pipeline interface.
- Integrated: The feature works in the pipeline interface and has been fully integration-tested.

**Integrated Features:**

- Lens+Source plane modeling using galaxies composed of (multiple) light, mass and light+mass profiles.
- Lens+Source plane modeling using any number of galaxies.
- This Lens+Source plane modeling also supports adaptive Bayesian noise-scaling features to prevent over-fitting high S/N regions of an image

**Short term (October 2018):**

- Pixelizations: The rectangular and adaptive pixelizations are fully implemented, but neither are integrated. 
- Multi-plane modeling: The multi-plane ray-tracer is fully implemented, but not yet integrated.
- Automatic prior linking: Use the total luminosity / Einstein mass of galaxys to automatically set up its priors for a subsequent phase, even if the lens model changes.

**Mid-term (Late 2018 - Early 2019)**

- Strongly lensed quasar modeling. Requires implementation, but fits into the design of the _galaxy_prior_ / _ray_tracing_ modules.
- Multiple pixelization fitting of source's (e.g. double Einstein rings). Requires implementation, but also fits into the design of the _fitting_ module.


**Known bugs / issues:**

- Numerical integration is slow, because when scipy.quad is numba-fied it can only be called in a for loop. The large number of function calls leads to significant slow don. **Solution:** Need to come up with a new approach to numerical integration.

- Prior over-rides in the model_mapper change the ordering of parameters, which change the ordering of MultiNest output. This is fine, but information / visualization output labels are reordered in a different way, meaning that output is hard to follow / use. **Solution:** Build the prior id mappings into model_mapper.

- Parameter labels are drawn from the 'subscript' property in each class. This does not account for prior over-rides above and causes the code to crash as it infers there are too many parameters. **Solution:** Link the model-mapper to classes via a parameter-label config file, so that model mapper can account for this.