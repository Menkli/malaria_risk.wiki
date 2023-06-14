Wiki

In this Wiki, experiences and issues with the data access packages are collected. 

1. Experiences with conflict hotspots indicator
2. Experiences with malaria incidence change indicator  
3. Experiences with walking time to closest healthcare facility indicator
- For this indicator, popluation statistics are needed. A review of available statistics gave that Worldpop UN adjusted would be the most appropriate disaggregated population statistic. To access the Worldpop data, there are several options.
    1. [wpgpDownloadR](https://github.com/wpgp/wpgpDownloadR): I used this for quite some time. Now, I have problems downloading the DRC (COD) data, because the country is so big and respectively the file is big. Additionally, while it is possible to download the normal population statistics, the UN adjusted version is not available in this package. R package on Github has not been updated in 5 years.
    2. [wopr](https://github.com/wpgp/wopr): Is currently still in development. Seems to be a promisiong and conventient way to access the data, but right now there are only a few countries available. 
- Worldpop suggests [a range of R libraries](https://www.worldpop.org/sdi/plugins/) to access their data. I have not tested all of them yet.
4. Experiences with population served by the same healthcare facility indicator
5. Experiences with seasonal precipitation indicator
