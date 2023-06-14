Certainly! Here's the formatted text using Markdown:

## Wiki

Welcome to the Wiki of this repository! Here, we collect experiences and issues related to the data access packages used in the project.

1. **Experiences with Conflict Hotspots Indicator**
   - ACLED access key must first be granted. But for this project, this was no problem. Only one email was necessary, describing that this project is conducted in the domain of humanitarian action. We did not need an updated key yet.

2. **Experiences with Malaria Incidence Change Indicator**
   - Plasmodium falciparum incidence data was available via download for the years 2000-2017. The years 2018 to 2020 are also available, but not via the malariaAtlas R package (had to be downloaded manually).

3. **Experiences with Walking Time to Closest Healthcare Facility Indicator**

# Case study data

## A global friction surface enumerating land-based travel speed for a nominal year 2015 and  
## A global map of travel time to cities to assess inequalities in accessibility in 2015    
 
The procedure for designing a global friction surface and gerating a dataset from it that describes travel time to cities is documented in [Weiss, D. J., et al. "A global map of travel time to cities to assess inequalities in accessibility in 2015." Nature 553.7688 (2018): 333-336.](https://www.nature.com/articles/nature25181?sf178829837=1)  

Made accessible by the Malaria Atlas Project: [Accessibility Project Page](https://malariaatlas.org/research-project/accessibility-to-cities/)  

### Data access  
R: [malariaAtlas](https://github.com/malaria-atlas-project/malariaAtlas)  
Download: [Interactive tool](https://malariaatlas.org/explorer/#/) or via country profiles    
API: [API Documentation](https://malariaatlas.org/api-docs/) 

Global friction surface enumerating land-based travel walking-only speed without access to motorized transport for a nominal year 2019  

## Walking-only travel time to healthcare map without access to motorized transport**  

Reference: [Weiss, D. J., et al. "Global maps of travel time to healthcare facilities." Nature Medicine 26.12 (2020): 1835-1838.](https://www.nature.com/articles/s41591-020-1059-1)  

The healthcare facilities dataset is documented in [Maina, Joseph, et al. "A spatial database of health facilities managed by the public health sector in sub Saharan Africa." Scientific data 6.1 (2019): 1-8.](https://www.nature.com/articles/s41597-019-0142-2)  

The accessbility was calculated based on the global friction surface referenced above.

 
   Regarding the walking time data:
   - A great modeled dataset is available that has global coverage and a resolution of 1km. It details for every location in the world the walking time to the closest healthcare facility. For the area that falls into the projects AOI, the information on the location of the healthcare facilities was the database assembles by Maina (2019). This database was curated with a lot of effort and the whole process is described in a high-ranking publication. It is the best available. However, it has not been updated since then, so it might be quite outdated. Furthermore, it was not locatable anymore via the links provided in the paper. Also, a Google search was not able to retrieve the original data. An updated version of the database is announced, though. The process of how the walking time was modeled is described in Weiss (2019). As covariates that determine the walking time, they used [...]. As limitations, they state that [...]. As strengths, they state that [...]. It is not possible to access the original model and redo the analysis with own healthcare facilities and covariates.

4. **Experiences with Population Served by the Same Healthcare Facility Indicator**

 - For this indicator, population statistics are needed. A review of available statistics gave that Worldpop UN adjusted would be the most appropriate disaggregated population statistic. To access the Worldpop data, there are several options:
     1. [wpgpDownloadR](https://github.com/wpgp/wpgpDownloadR): I used this for quite some time. Now, I have problems downloading the DRC (COD) data because the country is so big and the file size is large. Additionally, while it is possible to download the normal population statistics, the UN-adjusted version is not available in this package. The R package on GitHub has not been updated in 5 years.
     2. [wopr](https://github.com/wpgp/wopr): Is currently still in development. Seems to be a promising and convenient way to access the data, but right now there are only a few countries available.
   - Worldpop suggests [a range of R libraries](https://www.worldpop.org/sdi/plugins/) to access their data. I have not tested all of them yet.
   
- The allocated cost algorithm was at the core of this indicator. It is currently implemented in SAGA GIS. A SAGA GIS interface to R exists, but I was not yet successful in getting it to work.

5. **Experiences with Seasonal Precipitation Indicator**
   - Historical precipitation data and seasonal precipitation data for the AOI are available via the CHIRPS (historical) and Copernicus Climate Data Store (forecast). The download from the CHIRPS server worked very well via R. Copernicus Climate Store Data is
