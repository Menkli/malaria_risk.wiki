## Data used
[Weiss et al. (2019): Mapping the global prevalence, incidence, and mortality of Plasmodium falciparum, 2000–17: a spatial and temporal modelling study](http://dx.doi.org/10.1016/S0140-6736(19)31097-9)  
- Publication in The Lancet (impact factor: 202 in 2021)
- Citations (as of 15.06.23): 326 (Google Scholar)  

**Summary:**

The publication focuses on the following aspects:

- Global maps of P. falciparum all-age incidence at a 5x5 km spatial resolution.
- First high-spatial-resolution assessment of P. falciparum malaria at the global scale since 2010.
- First-time modeling of pixel-level metrics through time.
- Spatiotemporal results supported by P. falciparum parasite rate household survey points in Africa.
- Cartographic approach mapping incidence in 36 high-burden countries in sub-Saharan Africa.
- Utilization of household surveys, national surveys, and systematic literature reviews for data collection.
- Dataset comprised of 43,187 P. falciparum parasite rate points collected from 2000 to 2017.
- Predictor data included environmental and socioeconomic factors (e.g., accessibility to cities, nighttime lights, landcover types) and control interventions (e.g., insecticide-treated bednets, indoor residual spraying, effective treatment with an antimalarial drug).
- Utilization of Bayesian space-time geostatistical model to predict parasite rate.
- Stochastic realizations generated to reflect uncertainty.
- Data and tools available from the Malaria Atlas Project.

**Results:**

The publication reveals that global P. falciparum incidence and mortality peaked between 2002 and 2005 and have since declined across all age groups and regions.

**Strengths:**
- Enables fine-grained evaluations of the relationships between interventions and burden.
- Increases the number of observations from 106 endemic countries to 1.6 million pixels, covering a wide range of settings.
- Contributes directly to global malaria burden estimates and forms the basis of official UN numbers used by agencies and ministries of health.

**Limitations/Future research:**
- Incorporating surveillance data in sub-Saharan African countries where the cartographic method was applied.
- Surveillance data lacks potential biases within the P. falciparum dataset, including clustering of points in high-burden areas from literature.
- Issues related to the timing of PR survey collection relative to seasonally variable malaria transmission.
- Challenge of distinguishing true cases of clinical malaria from asymptomatic infections in reported cases.
- Disparities between causal and non-causal infections in defining incidence, potentially leading to large discrepancies with active case detection data.
- Ideal situation would involve hybridizing cartographic and surveillance methods, but it requires high-quality data and rare confluence of data types.
- Exploring hybrid approaches and methods for quantifying factors leading to disparities between competing methods in future maps.
 
## Experiences with accessing the data  
Reference: [malariaAtlas: an R interface to global malariometric data hosted by the Malaria Atlas Project](https://doi.org/10.1186/s12936-018-2500-5)  

"The Malaria Atlas Project (MAP) has worked to assemble and maintain a global open-access database of spatial malarimetric data for over a decade. THe R package malariaAtlas provides a direct interface to MAP's rountiely-updated malariometric databases and research outputs."

We retrieved the following dataset from the above described database using `malariaAtlas` to model our indicator:
*[Number of newly diagnosed Plasmodium falciparum cases per 1,000 population, on a given year](https://data.malariaatlas.org/maps?layers=Malaria:202206_Global_Pf_Incidence_Rate)* for the years 2000-2017.

In addition, we downloaded *Number of newly diagnosed Plasmodium falciparum cases per 1,000 population* for the years 2018, 2019 and 2020 manually from the Malaria Atlas Project website, as this data was not retrievable via `malariaAtlas` at the time of conducting the case study.

## Overall satisfaction with indicator for its intended use in the case study  