
****Protocol for integrating local height measurements into AGB estimates – following meeting on 14th April 2016****
Martin Sullivan

1)	Calibrating H:D allometry for a given plot 

We included in the H:D analysis tree heights measured by clinometer, laser and directly measured. Height records estimated by eye were removed from the analysis dataset. Heights from monocots, families Arecaceae, Strelitziaceae, Poaceae, Cyatheaceae, were also removed.  Additionally records had to satisfy following criteria: 
•	Diameter >= 90mm.
•	 Height <= 90 m.
•	Alive status (Flag 1 from the RAINFOR field codes) not b (broken), c (leaning) or d (fallen). Trees with Flag 1 codes of j (burnt) or k (snapped < 1.3 m) also do not contribute to H:D allometries as burnt subplots should be excluded from analyses, while trees that have snapped below 1.3 m have diameters of 0 mm so are excluded by the earlier diameter filter. 
•	Good diameter measurement (i.e. D0 = D1 at the census where the height measurement took place).
•	At least 20 height measurements at the specified level (plot, cluster etc).
•	Height measured using directly, using a clinometer or using a laser. Where both clinometers and lasers had been used to measure tree heights in a plot, we used the census/ censuses with laser measurements. 

We modelled plot-level height-diameter relationships using the following approaches:
•	Weibull model (following Feldpausch et al. 2012).
•	Basal-area weighted Weibull model – this gives more emphasis to large trees during model parameterisation.
•	Log-log model – this fits a power law relationship between tree diameter and tree height.
Models were parameterised using all height measurements in a plot (pooled across censuses, except where clinometer measurements where removed in favour of laser measurements), and used D9 diameter measurements. Weibull models were fitted using the nlme R package (Pinheiro et al 2015), while log-log linear models were fitted using the stats R package. We used each model to predict the height of each tree with a measured height, and then estimated the AGB of these trees using both the predicted height and the observed height. We used the difference between the sum of the AGB using predicted heights of all trees with height measurements in a plot and the sum of the AGB using observed heights of all trees with height measurements in a plot as a measure of model performance, and selected the model which minimised the difference between predicted and observed AGB. When Weibull models did not converge, we used the log-log model. Note: Using AGB rather than height to assess model performance accounts for the greater contribution of large trees (and thus greater consequence of errors in height estimates) to plot-level AGB.   


2)	Applying H: D allometries when lacking a plot-level height dataset 

Where < 20 height measurements where available, models were fitted at cluster by forest type, biogeographical region by forest type and continent by forest type, selecting the most local level for which 20 height measurements were available. We used the same protocol to select the best model at these levels as we did at plot level. Each plot was assigned a forest type coding using the information on forest moisture type, forest elevation type and forest edaphic type. Forest moisture type classifications were wet, moist and dry. Forest elevation types were lowland and montane. Forest Edaphic types were sand soils, swamp and forest. 

The models generated were used to estimate tree height when this was not measured. The best plot level model, if available, was applied. If a plot level model was not available, then next level model was applied. Heights were estimated using D9.


3)	Offset procedures when height data is available for a subset of tree_censuses

We recommend using plot-level estimates of height in analyses looking at change over time. However, the following methods to incorporate actual height measurements can be used in subsidiary analyses. For trees with height records we applied different offset procedures. For trees with multiple height and diameters recorded, the last height record with laser, clinometer or directly measured was used to estimate an offset to correct the height estimates in other censuses.

These offset measures were:

•	Tree level allometry – Solves the a parameter of the Weibull height-diameter equation using measured height and plot-level estimates of b and c for each tree with height measurements, aind = Hobs / (1-e-bD^c). This is then substituted in the plot-level Weibull equation to estimate height as H = aind(1-exp(-bDC)).
•	Offset 1: H = Hp + Off, where Hp is the estimated height from the plot level allometry and Off is the difference between the first measured height and the estimated height.
•	Offset 2: H = Hp t-1 + (Off × Hp / Hp t-1), where Hp t-1 is the estimated height from the plot level allometry in the previous census.
Of these offsets, Offset 2 appears to perform best at estimating AGB in later censuses, so is recommended.

4)	Monocots

For monocots we did not include height in the biomass estimates. We used the family level biomass equation described by Goodman et al 2014.

5)	Steps needed to implement protocol
This protocol will be implemented in the BiomasaFP R package (Lopez-Gonzalez et al. 2015), with functions to automatically fit and select height-diameter models. The following changes, to be made by Martin Sullivan, need to be made to the R package to implement this protocol:
•	Change fit.weib function to update tree selection filters, and add rule to only fit models if ≥ 20 height measurements.
•	Change fit.weib function to also fit basal-area Weibull models and log-log models.
•	Change fit.weib function to return model performance statistics as well as parameters.
•	Change param.merge function to use model performance statistics to select best model at each level.
•	Add new function to implement offset methods.



