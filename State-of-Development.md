Integrated Features:

- Lens+Source plane modeling using any number of galaxies, with any number of mass, light and light+mass profiles.

- Adaptive analysis features using hyper-galaxies composed of analysis light profiles.

Short term (October 2018):

- The following phase-types are not yet supported; lens w/ light profile + source w/ pixelization, multi-plane.

- Pixelizations - The Rectangular pixelization is integrated. The Adaptive pixelization is fully unit-tested and awaiting integration.

- Visualization - we currently do not visualize pixelized source reconstructions

- Numerical integration is slow, because when scipy.quad is numba-fied it can only be called in a for loop. The large number of function calls leads to significant slow don. **Solution:** Need to come up with a new approach to numerical integration.

- Prior over-rides in the model_mapper change the ordering of parameters, which change the ordering of MultiNest output. This is fine, but information / visualization output labels are reordered in a different way, meaning that output is hard to follow / use. **Solution:** Build the prior id mappings into model_mapper.

- Parameter labels are drawn from the 'subscript' property in each class. This does not account for prior over-rides above and causes the code to crash as it infers there are too many parameters. **Solution:** Link the model-mapper to classes via a parameter-label config file, so that model mapper can account for this.


Mid-term (Late 2018 - Early 2019)

- Strongly lensed quasar modeling.

- Multiple pixelization fitting of source's (e.g. double Einstein rings).