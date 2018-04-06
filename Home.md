The objective is to assess the accuracy of the MAD-Mex 2015 RapidEye (1:20,000) map. There are several stages:

* Defining an assessment criteria: % units correctly classified or % area correctly classified, desired precision overall, desired precision per class or state,...

* Selecting a sampling design given the assessment criteria and computing the sample size required to attain the desired precision (acceptable standard errors). 

* Stablishing a protocol for reviewers.

* Selecting a sample.


## Notes on input Data

### Building a sampling frame

* Input data from MADMEX team (Thilo & Steffen): */LUSTRE/MADMEX/tw/combine* organized in folders, each folder corresponds to a RapidEye tile.

* Input data */LUSTRE/MADMEX/tw/combine* was processed by MADMEX team (Erick) to create new polygons so that each polygon belongs to only one state, this is, polygons that belonged to more than one State were divided. This step was needed so that we could define the strata using state. Output data */LUSTRE/MADMEX/tw/entrega*. The first set of files showed overlaps on polygons (*/LUSTRE/MADMEX/tw/entrega*), the issue was taken care of, we got new files (*/LUSTRE/MADMEX/tw/entrega2*).

* Data was not homogeneous, the data from different files had different fields, no unique identifier, need to use old + edo + tile, did not create identifier since it would be useless to merge with BITS data.

### BITS Data

* 2017/12/08 Data downloaded from FTP eoss origanized in folders according to state/tile. For some tiles the polygons did not match the polygons in the sampling frame.

* 2018/01/15 Data in *LUSTRE/mapa_referencia_2015/conjunto* one geodatabase (.gdb) per state, polygons appear to match with sampling frame. Attribute table includes: id, oid, predicted, cluster, predicted and interpreta, because it does not include the RE tile it is not possible to directly match information with sample. In addition data from different tiles exhibit different fields and different order of the fields in the attribute tables (for example one tile includes *predicted, area, oid, id, interpreta*, another tile includes *oid, id, cluster, predicted, interpreta*).

* 2018/01/17 Data in *LUSTRE/mapa_referencia_2015/final* data in folders numbered 01 through 32 (missing 04, 06, 07, 14, 16, 20, 23, 31) in addition we see folders named campeche, chiapas, colima, guerrero, jalisco, michoacan, oaxaca, quintanaroo and yucatan. Within folder we find files per tile thus we were now able to match the polygons with the polygons in the sample. Nonetheless we still see that the fields in the attribute tables differ from tile to tile.

