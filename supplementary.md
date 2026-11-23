---
title: Supplementary Material
numbering:
  figure:
    enumerator: S%s
---

```{raw:typst}
#set heading(numbering: none)
#counter(figure.where(kind: "figure")).update(0)
#set figure(numbering: "S1")
```

# Supplementary Material

Content of this file:

- Section 0: The selection of the models
- Section 1: Composite Analysis of SST, Precipitation, Temperature, and Vegetation Responses to ENSO and IOD Phases
- Section 2: Statistical Analysis
- Section 3: Spatial climatic variables under different SSP scenarios
- Section 4: Rice yield projection

## Section 0: The selection of the models

The Global Climate Models can be ridded with modelling errors, metadata uncertainty and difficulty in climate prediction. Therefore, it is very important to select an appropriate model as the objective demands.

MIROC6 and NorESM-MM were the CMIP6 models utilised in the study. The decision was made by reviewing the previous literature such as stated by Lee and Wang 2014, Wang et al., 2014 and {cite:t}`sharmila2015` and a recent paper {cite:t}`patel2025` to name the few.

{cite:t}`sharmila2015` studied the interannual variation in Indian Summer Monsoon (ISM) under different CMIP models and found that MIROC5, MPI-ESM-LR, HadGEM2-ES, ACCESS1-0, NorESM1-M perform better than others. Out of 20 models evaluated only BNU-ESM, MPI-ESM-LR, MIROC5 and NorESM1-M were able to simulta the spatial pattern of the intraseasonal variance over ISM region thereby reproducing some of the salient features of the ISM. Lee and Wang 2014 and Wang et al., 2014 show that NorESM1-M and MIROC5 have a good score in simulating a mean state of global and Asian-Asutralian monsoon.

{cite:t}`patel2025` studied the performance of 22 GCMs of CMIP6 to conclude the ideal model for daily maximum temperature in East India. The models were evaluated against the data provided by Indian Meteorological Department (IMD) for the period 1951-2014 and concluded that MIROC-ES2L is the best performing model.

As verified by revious studies, MIROC has consistently been one of the best performing model for temperature and ISM accompanied by NorESM-MM.

## Section 1: Composite Analysis of SST, Precipitation, Temperature, and Vegetation Responses to ENSO and IOD Phases

:::{figure} figures/figure-s1.png
:label: fig-s1
:alt: Grid of maps of SST, precipitation, maximum temperature and NDVI anomalies for El Niño, La Niña, positive and negative IOD, and their combinations.

Composite analysis of sea SST, precipitation, maximum temperature, and Normalized Difference Vegetation Index (NDVI) for different phases of ENSO and IOD. The SST data is obtained from OISST, precipitation and temperature from IMD, and NDVI from GIMMS.
:::

The above composite maps use observational data of precipitation, maximum temperature, and NDVI during different phases of ENSO and IOD. These validate the the literature reviewed in the process of designing and developing the model. As observed, an increase in vegetation is observed La Nina and negative phase of Indian Ocean Dipole (IOD) which also corresponds to the spatial distribution of rainfall and temperature in those respective years. Contrary is observed during El Nino and positive phase of IOD.

## Section 2: Statistical Analysis

:::{figure} figures/figure-s2.png
:label: fig-s2
:alt: Matrix of Pearson correlations between anomalies of humidity, precipitation, temperature, soil moisture, rice yield, DMI and Niño 3.4.
:width: 60%

Pearson's correlations between anomalies of the variables from 1951 to 2011 (1901 - 1950 as reference period).
:::

:::{figure} figures/figure-s3.png
:label: fig-s3
:alt: Pair plots of the same variables with regression lines and histograms on the diagonal.
:width: 80%

Scattered pair plots with regression line between anomalies of the variables from 1951 to 2011 (1901 - 1950 as reference period).
:::

The correlation and regression analysis (see figures [S2](#fig-s2), [S3](#fig-s3)) indicate that rice yield is highly correlated with relative humidity, soil moisture, and Niño 3.4, yet surprisingly, it shows no significant correlation with precipitation and temperature. This suggests that while precipitation does not directly influence rice yield, its impact is mediated through soil moisture and humidity, which are strongly correlated with it. As expected, the precipitation pattern over India is influenced by ENSO and IOD, and a strong positive correlation is observed between the DMI and precipitation. However, the absence of a clear correlation between ENSO and precipitation is unexpected. These discrepancies may arise from model limitations, raising concerns about whether the chosen rice yield model and CMIP6 climate models sufficiently capture these complex relationships.

## Section 3: Spatial climatic variables under different SSP scenarios

::::{figure}
:label: fig-s4

```{image} figures/figure-s4-a-d.png
:alt: Time series of surface temperature (A), precipitation rate (B), relative humidity (C) and soil moisture (D), historical and under SSP 4.5 and SSP 8.5.
```

```{image} figures/figure-s4-e-f.png
:alt: Time series of the Niño 3.4 index (E) and the Dipole Mode Index (F), historical and under SSP 4.5 and SSP 8.5.
```

(A-D) represent the spatial climatic variables over the Indian subcontinent. Figures E and F represent the ocean input variables.
::::

[](#fig-s4) (A to F) showcases the change in the variables in terms of Shared Socioeconomic Pathways (SSP). Excluding Figure F, all others showcase an expected pattern as SSP 585 is a more extreme scenario regarding carbon emissions than SSP 245. Figure F shows that a surprisingly intense variation is DMI under the SSP 245 scenario than the SSP 585. Figure D highlights the absence of soil moisture data for the SSP 245 scenario.

## Section 4: Rice yield prediction

:::{figure} figures/figure-s5.png
:label: fig-s5
:alt: Three maps of India, predicted and observed rice yield over the test data and their percentage difference.

(a) Predicted rice crop yields using input variables from test data. (b) Observed rice crop yields over test data. (c) Percentage difference between predicted and observed values.
:::

:::{figure} figures/figure-s6.png
:label: fig-s6
:alt: Three maps of India, mean rice yield under SSP 245 for 2015 to 2100, historical mean for 1901 to 2011, and their difference.

(a) Mean of rice SSP 245 crop yield (2015 - 2100). (b) Mean of rice historical crop yield (1901 - 2011). (c) Differences between future projection and historical data.
:::

Figures [S5](#fig-s5) and [S6](#fig-s6) consist of results acquired from the model described in the main text. In [](#fig-s5), there is a noticeable overestimation in the central and Northeast regions of the subcontinent. [](#fig-s6) highlights the change according to the SSP 245 scenario and concludes a noticeable fall in rice yield in the subcontinent.
