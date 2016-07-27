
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
Models were parameterised using all height measurements in a plot (pooled across censuses, except where clinometer measurements where removed in favour of laser measurements), and used D9 diameter measurements. Weibull models were fitted using the nlme R package (Pinheiro et al 2015), while log-log linear models were fitted using the stats R package. We used each model to predict the height of each tree with a measured height, and then estimated the AGB of these trees using both the predicted height and the observed height. We used the difference between the sum of the AGB using predicted heights of all trees with height measurements in a plot and the sum of the AGB using observed heights of 



![](http://www.forestplots.net/Themes/Default/images/forest-plots-net-logo.png)