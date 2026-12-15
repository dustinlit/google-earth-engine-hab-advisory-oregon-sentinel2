# Distinguishing Harmful Algal Bloom Advisory Conditions in Oregon Waterbodies Using Sentinel-2 Imagery

![Status: Completed](https://img.shields.io/badge/Status-Completed-success)
[![View Report](https://img.shields.io/badge/View-Full%20Report-blue?style=for-the-badge&logo=github)](https://dustinlit.github.io/google-earth-engine-hab-advisory-oregon-sentinel2/)
[![Repository](https://img.shields.io/badge/GitHub-Repo-black?style=for-the-badge&logo=github)](https://github.com/dustinlit/google-earth-engine-hab-advisory-oregon-sentinel2)
[![Main Portfolio](https://img.shields.io/badge/Main-Portfolio-orange?style=for-the-badge&logo=github)](https://github.com/dustinlit)

**Author:** Dustin Littlefield  
**Portfolio:** https://github.com/dustinlit  
**Project Type:** `Remote Sensing` `Water Quality` `Harmful Algal Blooms` `Machine Learning`  
**Technologies:** `Google Earth Engine` `Python` `Sentinel-2` `Random Forest` `2BDA` `Scikit-learn`  
**Last Updated:** December 2026

# Introduction and Background

## Harmful Algal Blooms (HAB)

Under favorable environmental conditions, naturally occurring algae or cyanobacteria can grow rapidly in a body of water, potentially causing harmful algal blooms (HAB). In inland freshwater bodies, the most common cause of HABs is Cyanobacteria. Cyanobacteria blooms can produce toxins that can have adverse health effects for humans, pets, and wildlife. Additionally, these blooms impede recreation and negatively affect water quality by causing unpleasant odors and contributing to oxygen depletion.  (U.S. Environmental Protection Agency, 2026). 

## Environmental Factors Influencing HAB Development

Cyanotoxin production is influenced by environmental conditions that promote the proliferation of toxin-producing strains. Eutrophication, caused by runoff from agriculture, industrial, and urban uses, introduces excessive nitrogen and/or phosphorus into a water body and may promote cyanobacteria overgrowth. (U.S. Environmental Protection Agency, 2015) Environmental conditions like sunlight availability and water temperature also influence the spread. *Microcystis*, a toxin-producing Cyanobacteria, have been shown to benefit disproportionately in warm waters due to their optimal growth in warmer temperatures (U.S. Environmental Protection Agency, 2015).

## Health, Ecological, and Economic Impacts
Humans are often exposed to cyanotoxins through summer recreation activities in freshwater lakes. Potential health effects in humans include gastrointestinal illness, skin irritation, respiratory problems, and liver or neurological damage. (U.S. Environmental Protection Agency, 2015). Domestic dogs and wildlife are also at increased risk. Potential health impacts include liver damage, neurological impairment, and mortality in wildlife (U.S. Environmental Protection Agency, 2015). The ecological impacts of HABs include excessive oxygen depletion and ecosystem disruptions, potentially causing harm to aquatic wildlife (U.S. Environmental Protection Agency, 2015).


Economic costs of HABs can arise from water treatment, medical treatment, surveillance and monitoring, and disruptions to the fisheries and tourism industries (Coffer et al., 2021). Jin et al. (2024) tracked three decades of HABs in Washington and Oregon and estimated that blooms potentially lead to losses of millions of dollars annually. 

## HAB Monitoring Through Remote Sensing

Regular monitoring for HAB events is essential to minimize these negative impacts. The water quality monitoring gold standard is sample collection and lab analysis. Although highly accurate, these methods tend to be labor and cost intensive. This limits the resources for widespread spatial and temporal coverage (Johansen et al., 2024). Additionally, there may be a significant delay between sampling results and the issuance of an advisory.  While sampling can provide point-based measurements of water quality at specific locations, remote sensing can provide comprehensive observations of entire water bodies and can be a low cost and scalable complement to traditional field sampling (Johansen et al., 2024). 

# Project Question and Objectives

## Research Question

The primary research question guiding this project is:

*Can Sentinel-2 imagery and the Two-Band Difference Algorithm (2BDA) be used to classify HAB advisory conditions?*

## Objectives

1. Evaluate Sentinel-2 imagery for identifying HAB-associated spectral characteristics.
2. Extract 2BDA-derived features from selected Oregon waterbodies.
3. Develop a Random Forest classification model to identify HAB advisory conditions.
4. Evaluate classification performance against historical HAB advisory records.
5. Examine spatial and temporal patterns in 2BDA-derived spectral responses and predicted HAB advisory conditions.

## Scope and Limitations

HAB advisories are issued when toxins are confirmed to be of sufficient concentration to pose health risks during swimming and boating activities (Oregon Health Authority, n.d.). HAB advisory status was chosen as the target classification because these periods represent a documented adverse event linking cyanobacteria blooms and protecting public health. Ultimately, this study is intended as a screening tool, where a predicted positive leads to further investigation of a waterbody rather than confirming a HAB.

Several limitations should be considered when interpreting results:

1. Detection of an HAB advisory condition does not confirm the presence of cyanobacteria or other toxin producing organisms.
2. The study is limited to five select waterbodies in Oregon and may not be representative of conditions at other waterbodies.
3. Image quality varies among locations, resulting in an uneven number of available samples among the study waterbodies.
4. The number of observations and metrics available were limited by Google Earth Engine (GEE) compute credits.

# Literature Review

## Satellite-Based Cyanobacteria Detection 
It has been demonstrated that satellite-based remote sensing platforms can detect spectral characteristics associated with elevated cyanobacteria events. Mishra et al. (2019) evaluated multiple approaches for the detection of cyanobacteria and field-measured Microcystin concentrations using the Medium Resolution Imaging Spectrometer (MERIS) and the Sentinel-3 OLCI, reporting an overall 84 percent accuracy. Similarly, Whitman et al. (2022) examined satellite-derived cyanobacteria detections against reported bloom events and recreation advisories. Finally, Coffer et al. (2021) validated the monitoring of blooms with satellite imagery on regional and national scales.

## Chlorophyll A detection
Chlorophyll-a is a photosynthetic pigment present in algae and cyanobacteria. Algorithms that optically estimate chlorophyll-a concentration have effectively been verified as algal growth proxies. Its concentration increases in proportion to bloom development, making it a good indicator of biomass. At high concentrations, chlorophyll-a displays a distinct reflectance peak in the red edge spectral range near 700 nm, the height of which is proportional to the concentration of chlorophyll-a (Gitelson, 1992). Although chlorophyll-a is not specific to cyanobacteria and does not directly correlate with HAB advisory status, elevated concentrations can be associated with increased algal and cyanobacteria biomass.

## Sentinel-2 Multispectral Instrument 
The European Space Agency's (ESA) Multispectral Instrument (MSI) sensors aboard the Sentinel-2 constellation of satellites include multiple red-edge bands that effectively capture chlorophyll-a spectral characteristics and supports the estimation of algal biomass in lakes (Salls et al., 2024). Also, due to its moderately high spatial resolution of the red edge band at 20m and its frequent 5-day revisit schedule, the Sentinel-2 constellation makes an ideal candidate for monitoring inland waterbodies. 

## Two-Band Difference Algorithm (2BDA)
For this study, the Two-Band Difference Algorithm (2BDA) was selected because of its compatibility with Sentinel-2 imagery and its proven capability to estimate chlorophyll-a concentrations. However, the presence of sediment, dissolved organic matter, and surface scum may influence water reflectance, potentially affecting the spectral characteristics used to calculate the 2BDA algorithm. Johansen et al. (2024) demonstrated that most empirically based remote sensing algorithms fell into only a few general algorithm formulas, including the following: Normalized Difference Chlorophyll Index (NDCI), Two-Band Difference Algorithm (2BDA), Three-Band Difference Algorithm (3BDA), and the Chlorophyll Index/Maximum Chlorophyll Index (CI/MCI). They further found that the ratio version of the 2BDA (Equation 1) was consistently among the top performers in chlorophyll-a estimation. More recently, in a review of 122 studies, Goodrich et al. (2026) identified algorithms successfully using the red-edge-to-red band ratio to evaluate Sentinel-2 imagery for chlorophyll-a monitoring in 39 studies, demonstrating the established use of this ratio for satellite-based water quality monitoring. 

<p align="center">
  <img src="Images/equation1.jpg" alt="Equation 1" width="733">
</p>

# Methodology

## Study Area
Five waterbodies distributed throughout the state of Oregon were selected for analysis based on their historical advisory status (Figure 1). Each waterbody has a history of at least three years of HAB advisories present and together they represent a range of Oregon climates and waterbody sizes. USGS 3D Hydrography Program (3DHP) shapefiles for each waterbody were obtained from the Oregon Open Data Portal (Oregon Open Data Portal, n.d.). Surface areas varied among the chosen sites, with Upper Klamath Lake being the largest at 251.29 square kilometers and Willow Creek Reservoir the smallest at 0.62 square kilometers. (Table 1). 

**Figure 1.** *Map of five Oregon waterbodies selected for study*

<p align="center">
  <img src="Images/image1.jpg" alt="Image 1" width="733">
</p>

**Table 1.** *Summary of characteristics of selected Oregon waterbodies*

<p align="center">
  <img src="Images/table1.jpg" alt="Table 1" width="633">
</p>

## Historical HAB Advisory Reference Data
The Oregon Health Authority (OHA) tracks the current and historical HAB advisory status of water bodies in the state of Oregon (Figure 2). These records have been continuously recorded from 2007 up to the current year. Observations include the affected waterbody, species responsible for advisory (if found), and start and end advisory dates. These records were used to establish classification labels for the model and identify study waterbodies.

**Figure 2.** *HAB advisory periods for selected waterbodies.* Source: Oregon Health Authority (OHA), *Recreational CyanoHAB Advisory Archive.*

<p align="center">
  <img src="Images/image2.png" alt="Image 2" width="824">
</p>

## Observation Period
Since the Sentinel-2 satellite was launched in 2015, to manage project complexity and image consistency, analysis was limited from 2017 to 2025, ensuring a consistent sensor type, the MSI from the Sentinel 2 constellation. HABs tend to occur in warmer water temperatures, so each year's analysis date range was constrained to the beginning of June through to the November 1st. This aligns with dates present in the Oregon HAB advisory archive and has the added benefit of minimizing atmospheric interference from cloud cover due to the drier summer climate in Oregon, although increased cloud cover is expected in June and October. 

## Satellite Imagery Acquisition
The Oregon HAB records were used to construct a binary classification dataset. Each row contained a selected waterbody and year. The June–November observation period was divided into date ranges and correlated with an advisory status. Date ranges with active advisory periods were assigned a positive classification (1), while periods without an advisory were assigned a negative classification (0). This dataset was used to obtain all Sentinel-2 images that fall within a date range.


Satellite imagery was obtained through Google Earth Engine (GEE) using the Sentinel-2 Level-2A Harmonized Surface Reflectance (COPERNICUS/S2_SR_HARMONIZED) collection (Google, n.d.). Spectral bands selected for analysis include red edge (705 nm) and red (665 nm), used to calculate the 2BDA index (Table 2), and the Scene Classification (SCL) layer, used for masking of clouds, shadows, and other unsuitable pixels. Satellite image acquisitions were grouped into collections according to HAB advisory status and year for each waterbody.

**Table 2.** *Sentinel 2 bands used in the analysis*

<p align="center">
  <img src="Images/table2.jpg" alt="Table 2" width="600">
</p>

## Image Preprocessing
Image collections were clipped to their respective waterbody shape. Pixels were masked using the Scene Classification (SCL) band to identify unsuitable classes (Table 3). Since heavily masked images may provide an inaccurate picture of the overall state of a waterbody, images masked more than 50 percent were excluded from the study. 

**Table 3.** *Sentinel 2 Scene Classification (SCL) layers used for atmospheric and shadow masking*

<p align="center">
  <img src="Images/table3.jpg" alt="Table 3" width="600">
</p>

## 2BDA Index Calculation
Before calculation of the 2BDA index, the red band was resampled from 10m to 20m spatial resolution to align with the red edge band, using bilinear resampling. A reflectance threshold was applied to red channel values below 100. Sentinel-2 values are scaled by a factor of 10,000, so this represents values below 0.01. This threshold was applied to avoid extreme 2BDA values resulting from having very low red reflectance values in the denominator. The 2BDA ratio cancels out the scaling factor, so rescaling was not performed.

## Feature Extraction
Each image collection is processed in GEE and key features were extracted from the 2BDA index. These features include the mean, standard deviation, 95th percentile, and percent pixel bloom coverage. The mean 2BDA of all pixels in an image was calculated to represent the average spectral response across the extent of the waterbody. The 2BDA standard deviation was included to capture the spatial variability across the waterbody.  The 95th percentile represents the upper range of bloom-related spectral responses within a waterbody and highlights areas of elevated algal concentration, where higher values may be an indicator of concentrated hot spots associated with HAB-advisory like conditions. 


Percentage pixel bloom coverage is the percent of pixels identified as having an elevated 2BDA value based on a threshold of the mean 2BDA + 2 standard deviations. This experimental feature is intended to capture the spatial extent of elevated 2BDA values present in a waterbody. Finally, the month corresponding with each image’s capture date is retained to serve as a proxy for seasonal conditions and temporal patterns.

## Modeling
Once features were gathered and labelled, the resulting dataset was split into training and test sets. A waterbody-specific 70-30 temporal split was used to prevent temporal data leakage (Table 4). Older observation years were used for training, while newer years were reserved for testing.

**Table 4.** *Distribution of training and test samples by waterbody*

<p align="center">
  <img src="Images/table4.jpg" alt="Table 4" width="600">
</p>

A Random Forest classifier from the Scikit-learn library was implemented in a python Jupyter notebook environment (Table 5). Spectral and temporal derived metrics from each observation was used to classify observations into one of two classes; HAB advisory present or advisory absent.  

**Table 5.** *Parameters for random forest model used in analysis*

<p align="center">
  <img src="Images/table5.jpg" alt="Table 5" width="600">
</p>

## Model Evaluation
Model performance was evaluated on the test set. Metrics analyzed include precision, accuracy, recall, F1, and a confusion matrix. Feature importance metrics were also examined to assess the contributions of individual features to classification performance.

# Results

## Image Acquisition
A total of 1441 observations were analyzed. The five sites showed a large variation in recorded observations (Table 6). The largest number of observations was Upper Klamath Lake with 804 observations followed by 336 observations at Willow Creek Reservoir. The remaining waterbodies varied considerably in available observations, reflecting differences in available imagery and atmospheric conditions.

**Table 6.** *Distribution of training and test samples by waterbody, including positive advisory dates and total sample counts.*

<p align="center">
  <img src="Images/table6.jpg" alt="Table 6" width="733">
</p>

## Random Forest Model Evaluation
The Random Forest model achieved an overall accuracy of 81.71% (Table 7). The model performed better at identifying non-advisory conditions, with a precision of 87% for the non-advisory class. However, the advisory-present class achieved a recall of 88%, indicating that the model correctly identified most observations associated with actual advisory conditions while producing relatively few false negatives. The confusion matrix (Figure 3) shows the distribution of correct and incorrect classifications across the two classes.

**Table 7.** *Evaluation metrics for random forest performance*

<p align="center">
  <img src="Images/table7.jpg" alt="Table 7" width="533">
</p>

**Figure 3.** *Confusion matrix showing Random Forest classification performance for identifying HAB advisory conditions in Oregon waterbodies.*

<p align="center">
  <img src="Images/image3.png" alt="Image 3" width="333">
</p>

## Feature Importance
Looking at feature importance, the mean 2BDA was the feature with the strongest predictive power (Figure 4). This suggests that the overall condition of the waterbody, possibly from a cyanobacteria bloom, was the leading factor in distinguishing advisory conditions. Percent pixel bloom coverage shows the least importance, possibly indicating that the threshold to determine a positive pixel may need to be tuned.

**Figure 4.** *Random Forest feature importance scores for spectral, temporal, and pixel-based predictors used in HAB advisory classification.*

<p align="center">
  <img src="Images/image4.png" alt="Image 4" width="533">
</p>

## Model Classification Results
The model performed moderately well when predicting advisory conditions for Upper Klamath Lake and Willow Creek Reservoir (Figure 5). Both waterbodies had a relatively large number of observations and experienced recurring, extended bloom events late in the season. In both cases, the predicted advisory precedes the actual advisory by two weeks.  Upper Klamath exhibited better performance overall consistently matching the advisory period. Willow Creek Reservoir missed four predicted observations during the advisory period. Differences in model performance may be related to the number of observations, bloom intensity or spatial patterns, or differences in surface area.

**Figure 5.** *Comparison of actual v. predicted HAB advisory periods for Upper Klamath Lake and Willow Creek Reservoir*

<p align="center">
  <img src="Images/image5.jpg" alt="Image 5" width="824">
</p>

While the model performed relatively well at Upper Klamath Lake and Willow Creek Reservoir, its predictions were less consistent at the other three waterbodies, where advisory conditions were less readily distinguished by the model (Figure 6). Each presented different challenges. At Cullaby Lake, cloud cover contamination may have limited the number of usable observations late in the season, resulting in very few positive advisory events.  Odell Lake experienced a short advisory period of about two weeks, providing a short window to capture bloom activities. Lake Billy Chinook had a reasonable number of observations, but the advisory occurred early in the season, a different pattern from the other waterbodies.

**Figure 6.** *Additional comparisons of actual v. predicted HAB advisory periods*

<p align="center">
  <img src="Images/image6.jpg" alt="Image 6" width="824">
</p>

## 2BDA Feature Analysis
Temporal patterns in the 2BDA statistics varied between waterbodies (Figure 7). At Upper Klamath Lake, the mean, SD, and 95th percentile show an increase from July to August, consistent with developing bloom conditions.  At Willow Creek Reservoir, the metrics remained steadily low through June and July. In early August, there is an extreme peak in the standard deviation. This requires closer investigation to determine if this was from a legitimate reading or cloud contamination. From August to November, the mean and 95th percentile are elevated while the standard deviation remains flat, consistent with conditions during an extended advisory period.

**Figure 7.** *Biweekly mean, SD, and 95th percentile 2BDA index trends for Upper Klamath Lake (06/02/2025 – 11/01/2025) and Willow Creek Reservoir (06/02/2024 – 11/01/2024)*

<p align="center">
  <img src="Images/image7.jpg" alt="Image 7" width="824">
</p>

Percent pixel bloom coverage exhibits less consistent temporal patterns (Figure 8). Although Upper Klamath Lake shows a steady increase consistent with bloom development and spread, Willow Creek Reservoir fails to show a meaningful pattern. This suggests that this feature may not translate well between waterbodies and has limited predictive potential.

**Figure 8.** *Biweekly pixel bloom coverage percent trends for Upper Klamath Lake (06/02/2025 – 11/01/2025) and Willow Creek Reservoir (06/02/2024 – 11/01/2024)*

<p align="center">
  <img src="Images/image8.jpg" alt="Image 8" width="824">
</p>

## Spatial and Temporal Patterns

### Willow Creek Reservoir
Due to the size difference between Upper Klamath Lake and Willow Creek Reservoir, the spatial and temporal patterns differ. After eliminating the potentially anomalous peak at Willow Creek Reservoir, the remaining highest mean 2BDA peaks at 1.723. This is a month after the official HAB advisory and six weeks following the first predicted advisory. The highest 2BDA values concentrate around the eastern and southern shores, while levels around the dam to the northwest remain relatively low throughout the period (Figure 9).

**Figure 9.** *(a) 2022 National Agriculture Imagery Program (NAIP) imagery showing the study area and waterbody boundary. Comparison of (b) minimum and (c) maximum retained mean 2BDA index values at Willow Creek Reservoir (June 2, 2024, and September 15, 2024, respectively).*

<p align="center">
  <img src="Images/image9.jpg" alt="Image 9" width="824">
</p>

### Upper Klamath Lake
Upper Klamath Lake reaches its peak mean 2BDA at 2.974 on August 25, 2025, roughly six weeks after the HAB advisory was issued and two months after the first predicted advisory. At peak, 2BDA values are scattered throughout the lake, but the highest values concentrate around the various bays and in the northern portion of the lake (Figure 10). 

**Figure 10.** *(a) 2022 National Agriculture Imagery Program (NAIP) imagery showing the study area and waterbody boundary. Comparison of (b) minimum and (c) maximum retained mean 2BDA index values at Upper Klamath Lake (June 2, 2025, and August 25, 2025, respectively).*

<p align="center">
  <img src="Images/image10.jpg" alt="Image 10" width="824">
</p>

### Temporal and Spatial Patterns of 2BDA Responses at Upper Klamath Lake
Figure 11 displays the biweekly progression of the 2BDA index at Upper Klamath Lake from June to to the beginning of November. Early to mid-June (a-b) shows lower values overall spread throughout the lake with slight elevations on the western shore. As bloom conditions develop in July (c-e), elevated 2BDA values begin to concentrate near Howard Bay, located in the southwestern portion of the lake, while the northern portion values remain relatively lower. As the advisory continues into August (f-h), values around Howard Bay remain elevated and become more apparent in Ball Bay and Shoalwater Bay along the western shore of the lake's northern half. In late September and October (i-k), the elevated values in Howard Bay begin to spatially fragment, while the northern bays continue to show consistent mean 2BDA elevations until the end of October. 

**Figure 11.** *Biweekly Spatial Distribution of the Two-Band Difference Algorithm (2BDA) Index and HAB Advisory Predictions for Upper Klamath Lake, Oregon, June–October 2025.*

<p align="center">
  <img src="Images/image11.jpg" alt="Image 11" width="824">
</p>

<p align="center">
  <img src="Images/image12.jpg" alt="Image 12" width="824">
</p>

# Discussion and Conclusions

## Model Discussion
The model in this study predicts conditions present during a HAB advisory. However, it is not verified against actual toxin measurements and cannot identify the species responsible for the overgrowth. Therefore, this model is intended as a tool for screening waterbodies for potential bloom conditions only.  In this context, false negatives are particularly concerning given the potential to overlook dangerous bloom conditions. False positives are generally more acceptable, simply requiring additional investigation to verify. Overall, the model demonstrates potential as a screening tool for identifying HAB advisory conditions. It predicted advisories with a recall of 88 percent, correctly identifying most of the advisory events in the study. However, with a precision of 77 percent, it predicts more false positives.

## Spectral Features
The mean 2BDA is the most important predictor of advisory conditions, suggesting that the overall waterbody spectral characteristics, potentially a measure of the degree of algal biomass distributed throughout the lake, are useful for distinguishing advisory conditions. The standard deviation was less effective at identifying adverse conditions. The 95th percentile was more effective than the standard deviation, although its temporal patterns generally followed the mean, suggesting that this feature may be capturing similar characteristics as the mean. 


Percent pixel bloom coverage correlated well in one case, the Upper Klamath Lake, but performed poorly in others. This inconsistency suggests that the general threshold approach of mean + 2SD may not translate well between waterbodies. Without refinement, this feature has limited predictive potential.

## Spatial and Temporal Patterns
In the two examined cases, the mean 2BDA increased at the beginning of an advisory period and remained elevated through the entire period. Since both analyzed advisory periods ended after the captured date range, it is unclear whether the algorithm is effective at detecting the cessation of advisory conditions. In both cases, the predicted advisory occurred two weeks before the actual advisory, suggesting that it may be detecting the rise in worsening water conditions as they develop. At Upper Klamath Lake, it successfully predicted advisory conditions in every observation that was positive, potentially due to the stable and relatively high 2BDA values. Willow Creek Reservoir had a substantially lower mean 2BDA peak, potentially contributing to the misclassification of several observations.

## Limitations and Sources of Uncertainty

### Chlorophyll-a Detection
Chlorophyll-a detection with the Sentinel-2 MSI brings some important limitations. First, since the 2BDA calculation uses red and red-edge reflectance, errors in either band may influence the resulting ratio. Extremely low red reflectance values can cause artificially high 2BDA index values, potentially leading to a misclassification of advisory conditions. Although low red reflectance values were excluded in this study to reduce extreme ratios, residual effects may still contribute to anomalous observations. Additionally, atmospheric contamination may have influenced some of the extreme 2BDA values observed in this study. Warren et al. (2019) demonstrated that Sentinel-2 imagery can retain substantial uncertainties in the red and near-infrared spectral regions, even after atmospheric correction. 

### Spatial and Temporal Coverage
Sentinel-2 observations are constrained by the 5-day revisit period and limited by the presence of cloud cover. Specifically, in Oregon, the cloudier fall and early spring months make early blooms more difficult to detect with remote sensing and limits the effectiveness of tracking the end of advisory periods. Additionally, this study area was limited to five select waterbodies that experienced repeated years with HAB advisories. Its effectiveness with other waterbodies would need to be evaluated. 

### Reference Data Limitations
The presence of an HAB advisory is not equivalent to a direct measurement of bloom or toxin concentration. Additionally, non-advisory observations do not mean the waterbody was free from a cyanobacteria bloom.

# Suggestions for Future Research

## Improving Model Performance
A logical next step would be to examine model performance with additional data and metrics. As water runoff and atmospheric conditions can affect bloom development, environmental data concerning precipitation trends and water surface temperatures may help clarify temporal changes and improve model performance. Advanced atmospheric masking techniques could further reduce interference from cloud contamination, making more observations available for analysis. Experimentation with additional indices and metrics may provide more information about water quality and bloom conditions, potentially improving performance.   

## Potential Applications
Potential applications for this method include use as a routine screening process that can identify waterbodies in need of additional investigation or prioritize locations to target for chemical testing. The results may also provide supplementary research and background information to support existing HAB monitoring programs.  

## Future Research
Future research should extend the study to additional waterbodies, specifically including bodies that are not included in training data.  Developing models to analyze waterbodies in different climatic regions may also help define whether regional differences influence the model’s performance. Finally, comparing spectrally derived observations directly with measured chlorophyll-a and cyanotoxin concentrations may provide a more direct relationship between the model and actual bloom conditions. 

# Conclusion
This study demonstrated the potential of modeling HAB advisory conditions using Sentinel-2 imagery and the 2BDA index. The model achieved an overall classification accuracy of 81.71%, and with a recall of 88%, it demonstrated good performance at identifying existing advisory conditions. The importance of the mean 2BDA suggests that straightforward metrics can provide useful information when distinguishing advisory conditions. Although the model does not directly predict toxin concentrations or algal biomass, this study demonstrates the potential of satellite-based remote sensing to identify HAB-associated conditions across large spatial areas, providing an additional source of information to strengthen existing monitoring efforts and inform future research.

---

# References

Coffer, M. M., Schaeffer, B. A., Salls, W. B., Urquhart, E., Loftin, K. A., Stumpf, R. P., Werdell, P. J., & Darling, J. A. (2021). Satellite remote sensing to assess cyanobacterial bloom frequency across the United States at multiple spatial scales. *Ecological Indicators, 128*, Article 107822. https://doi.org/10.1016/j.ecolind.2021.107822

Gitelson, A. A. (1992). The peak near 700 nm on radiance spectra of algae and water: Relationships of its magnitude and position with chlorophyll concentration. *International Journal of Remote Sensing, 13*(17), 3367–3373. https://doi.org/10.1080/01431169208904125

Goodrich, S., Schaeffer, B., Meyers, K., Salls, W., King, T., Seegers, B., Cronin-Golomb, O., Demaree, D., & Reif, M. (2026). Sentinel-2 for chlorophyll-a water quality monitoring: A review of validation evidence and application potential. *International Journal of Remote Sensing, 47*(9), 3820–3845. https://doi.org/10.1080/01431161.2026.2637851

Google. (n.d.). *Harmonized Sentinel-2 MSI: MultiSpectral Instrument, Level-2A (SR).* Google Earth Engine Data Catalog. https://developers.google.com/earth-engine/datasets/catalog/COPERNICUS_S2_SR_HARMONIZED

Jin, D., Kourantidou, M., Weir, M. J., & Horstmann, I. (2024). Assessing the value of harmful algal bloom forecasts in the Pacific Northwest. *ICES Journal of Marine Science, 81*(9), 1796–1816. https://doi.org/10.1093/icesjms/fsae126

Johansen, R. A., Reif, M. K., Saltus, C. L., & Pokrzywinski, K. L. (2024). A broadscale assessment of Sentinel-2 imagery and the Google Earth Engine for the nationwide mapping of chlorophyll a. *Sustainability, 16*(5), Article 2090. https://doi.org/10.3390/su16052090

Mishra, S., Stumpf, R. P., Schaeffer, B. A., Werdell, P. J., Loftin, K. A., & Meredith, A. (2019). Measurement of cyanobacterial bloom magnitude using satellite remote sensing. *Scientific Reports, 9*, Article 18310. https://doi.org/10.1038/s41598-019-54453-y

Oregon Health Authority. (2026). *OHA HAB historical advisory map* [Interactive map]. ArcGIS Experience Builder. https://experience.arcgis.com/experience/01f798892ecb48d8ac99ef9b4ebe37c8/page/Homepage

Oregon Health Authority. (n.d.). *Current cyanobacteria advisories*. State of Oregon. https://www.oregon.gov/oha/ph/healthyenvironments/recreation/harmfulalgaeblooms/pages/blue-greenalgaeadvisories.aspx

Oregon Open Data Portal. (n.d.). *Waterbody* [Data set]. https://data.oregon.gov/dataset/Waterbody/5h96-dcs9/about_data

Salls, W. B., Schaeffer, B. A., Pahlevan, N., Coffer, M. M., Seegers, B. N., Werdell, P. J., Ferriby, H., Stumpf, R. P., Binding, C. E., & Keith, D. J. (2024). Expanding the application of Sentinel-2 chlorophyll monitoring across United States lakes. *Remote Sensing, 16*(11), Article 1977. https://doi.org/10.3390/rs16111977

U.S. Environmental Protection Agency. (2015, June 15). *Health effects support document for the cyanobacterial toxin microcystins* (EPA-820-R-15-102). https://www.epa.gov/sites/default/files/2017-06/documents/microcystins-support-report-2015.pdf

U.S. Environmental Protection Agency. (2026, June 23). *Learn about harmful algae, cyanobacteria and cyanotoxins*. https://www.epa.gov/habs/learn-about-harmful-algae-cyanobacteria-and-cyanotoxins

Warren, M. A., Simis, S. G. H., Martinez-Vicente, V., Poser, K., Bresciani, M., Alikas, K., Spyrakos, E., Giardino, C., & Ansper, A. (2019). Assessment of atmospheric correction algorithms for the Sentinel-2A MultiSpectral Imager over coastal and inland waters. *Remote Sensing of Environment, 225*, 267–289. https://doi.org/10.1016/j.rse.2019.03.018

Whitman, P., Schaeffer, B., Salls, W., Coffer, M., Mishra, S., Seegers, B., Loftin, K. A., Stumpf, R., & Werdell, P. J. (2022). A validation of satellite derived cyanobacteria detections with state reported events and recreation advisories across U.S. lakes. *Harmful Algae, 115*, Article 102191. https://doi.org/10.1016/j.hal.2022.102191

# Appendix A - Code

**GEE Image Acquisition and Processing Code:** https://code.earthengine.google.com/71ef54a086029ace1831fee53831566a?accept_repo=users%2Fdustinlit%2FTerm_Project


**Python Jupyter Notebook Code for Modeling and Visualization:** [https://github.com/dustinlit/google-earth-engine-hab-advisory-oregon-sentinel2](https://github.com/dustinlit/google-earth-engine-hab-advisory-oregon-sentinel2)