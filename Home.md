# Full Methods 

Hourly meteorological data were acquired for the period Oct 2000-Sep 2013 from the Weather Research and Forecasting (WRF) model run at a 4-km horizontal resolution across North America using ERA-Interim as initial and boundary forcing conditions (Liu et al., 2017). Hourly mean wind speed, specific humidity, air temperature, precipitation, and downward shortwave radiation flux at the surface were used to further calculate relative humidity (RH), and a suite of daily fire danger indices from the National Fire Danger Rating System (Cohen and Deeming, 1985). For the latter, we calculated 10-hr, 100-hr, and 1000-hr dead fuel moistures (DFM) that approximate fuel dryness for varied diameter vegetation. We used two metrics as proxies for live fuel moisture (LFM): Energy Release Component (ERC) from NFDRS (using a single fuel model ubiquitously used in the western US, dense conifer), and soil moisture in the top 1-m. We derived normalized soil moisture using the local daily minimum and maximum value for the entire time series such that a value of 0 was the historical minimum and 1 was the historical maximum (Jolly et al., 2015). While most efforts to monitor LFM are in-situ or guided by remote sensing, proxies like soil moisture are being increasingly considered and ERC is commonly used output from NFDRS that is broadly used in fire potential monitoring that entrains modeled LFM and DFM. 

Public-facing criteria as of December 2019 for PSPS by PG&E include forecasted fire weather conditions (wind speeds > 25mph and RH<20%) and dry fuels. Other factors such as issuances of Red Flag Warnings by the National Weather Service are also considered. In contrast to stated thresholds for wind speed and relative humidity, the criteria for dry fuels are ambiguous. We developed empirical criteria by pairing observed powerline-caused fires with coincident fuel moisture metrics. A total of 770 wildfires on PG&E lands were officially classified as powerline ignitions between Oct 2000-Sep 2013 (Short et al., 2011; CalFire, 2020). We note this likely represents only a fraction of powerline caused fires, as fires currently under litigation are often listed with no official known cause. Distributions of daily DFM, LFM, daily minimum RH and daily maximum wind speed on dates of fire discovery were evaluated. The largest 2% of powerline-caused fires by burned area (>100 ha) occurred under distinctly drier DFM and LFM than all fires with approximately 80% of large fires coincident with dry DFM, defined as FM10<5%, FM100<8%, and FM1000<10%, and dry LFM, defined as ERC>65 and normalized soil moisture <0.4 (Supplemental Figure 1). These thresholds provide a quantitative basis for dry DFM and LFM and are in general agreement with previous studies and operational fire management. 

We defined PSPS conditions at the native resolution of WRF output on the basis of coincident hourly RH<20% and wind speed > 10 m/s as well as dry LFM and DFM using the aforementioned criteria. A slightly reduced criteria for wind speed was used given the negative biases WRF output has shown in regions of complex terrain (e.g., Jiménez et al., 2012) and the operational nature of such forecasts that may include models of varied horizontal resolution (that may resolve slightly stronger wind speeds) and forecast error (that may forecast winds stronger than observed). 

An operational example of these criteria was developed using hourly wind speeds and RH from HRRR analyses during 0Z-23Z 27-28 Oct 2019 with DFM and LFM metrics from gridMET (Abatzoglou, 2013). Normalized soil moisture was not available and omitted for this case. This was an exceptionally widespread wind event with over 37,000 km2 of PG&E lands experiencing PSPS criteria per objective criteria at some period during this event (Fig. 1a). 

We additionally mask out pixels with more than 75% “unburnable” land covers defined as agriculture, barren, or urban from MODIS as well as lands that average < 300mm of precipitation per year that support lower levels of biomass. Whereas fires in these semi-arid lands do occur, they represent approximately 30% of powerline fires on PG&E lands during 2000-2013.

We complement our analysis using a dry fall vegetation experiment which fixes 100hr and 1000hr DFM and LFM throughout October and November to their average values from the last 10-days of September. For reference, recent autumns such as in 2017-2019 showed persistence of depleted fuel moistures well into October and November. Other variables including wind speed, relative humidity, and 10hr DFM are left unchanged. This experiment effectively provides a measure of the potential added de-energization incurred during autumns where remaining dry fuels have historically enabled many large wind-driven wildfires in California.  

Finally, we use PG&E PSPS zones to map potential de-energization days on the basis of at least one hour of conditions meeting criteria were met. Given the propensity of transmission lines across PSPS zones we performed two calculations, one using all grid cells within each PSPS zone excluding those in National Forests which includes widespread lower-voltage transmission lines (D-lines), and the other limited to pixels containing T-1 transmission lines. Gridded 1-km population estimates for the year 2020 (15) were used to approximate the number of person-days directly affected by de-energization. This was accomplished by tabulating the number of residents within each PSPS polygon and assuming that de-energization occurs for the entire day meeting criteria and remains for the subsequent day given stated delays in restoring power by PG&E. We acknowledge the length of de-energizations is likely to vary substantially from event to event based on the magnitude of fire weather conditions and resultant impacts to infrastructure.


***

## References

Abatzoglou JT (2013) Development of gridded surface meteorological data for ecological applications and modelling. Int J Climatol 33(1):121–131.

CalFire (2020) Available at: http://www.fire.ca.gov/.

Center for International Earth Science Information Network - CIESIN - Columbia University. 2018. Gridded Population of the World, Version 4 (GPWv4): Population Density. Revision 11. Palisades, NY: NASA Socioeconomic Data and Applications Center (SEDAC). https://doi.org/10.7927/H49C6VHW. Accessed 10 February 2020

Cohen, J. D., Deeming, J. E. (1985), The national fire-danger rating system: basic equations, Rep. Gen. Tech. Rep. PSW-82, 16 pp, USFS, Pacific Southwest Forest and Range Experiment Station, Berkeley, CA. https://www.fs.fed.us/psw/publications/documents/psw_gtr082/psw_gtr082.pdf.

Jiménez PA, Dudhia J (2012) Improving the representation of resolved and unresolved topographic effects on surface wind in the WRF model. J Appl Meteorol Climatol 51(2):300–316.

Jolly W, et al. (2015) Climate-induced variations in global wildfire danger from 1979 to 2013. Nat Commun 6:7537.

Liu C, et al. (2017) Continental-scale convection-permitting modeling of the current and future climate of North America. Clim Dyn 49(1–2):71–95.

Short K (2014) A spatial database of wildfires in the United States, 1992-2011. Earth Syst Sci Data 6:1–27.


***


![](https://github.com/ClimatologyLab/PSPS/blob/master/wx_threshold_pge.png)
**Figure S1**: Distribution of (left) minimum hourly relative humidity corresponding to locations and days with (blue) all observed powerline caused fires during Sep 2000-Oct 2013 on PG&E lands and (red) the largest 2% of fires that exceeded 100ha. (right) Same but showing the maximum hourly wind speed.

![](https://github.com/ClimatologyLab/PSPS/blob/master/moisture_threshold_pge.png)
**Figure S2**: Distribution of (from left to right) 10hr dead fuel moisture, 100hr dead fuel moisture, 1000hr dead fuel moisture, normalized soil moisture, and Energy Release Component corresponding to locations and days with (blue) all observed powerline caused fires during Sep 2000-Oct 2013 on PG&E lands and (red) the largest 2% of fires that exceeded 100ha. 

![](https://github.com/ClimatologyLab/PSPS/blob/master/FigS3.png)
**Figure S3**: Ignition location of powerline caused fires on PG&E lands during 2000-2013 for all fires (black dots) and fires > 100ha (red dots).