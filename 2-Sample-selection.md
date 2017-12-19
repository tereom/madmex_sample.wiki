We selected a sample of size 15,000 and a sample of size 10,000. There are many steps in sample selection and the scripts used are described below:


### 2-seleccion_muestra/funciones_leer_shapes.R
Helper functions to read shapes, compute their area and return `data.frame`s with the information.

### 2-seleccion_muestra/1-crear_marco_muestral_slurm.R
Creates the sampling frame, consisting on a `data.frame` with the following variables: id, clase (madmex class), edo, 
area, area_cat (area categorized) and estrato.

To create the sampling frame we used *homogeneous* polygons, which are the output from madmex (post-processed to create polygons of at least 5000 m^2^), and divided so that each polygon belongs to only one State.

#### input 
/LUSTRE/MADMEX/tw/entrega2/Estado/tile - RapidEye tiles with classified polygons

#### output
datos_procesados/aaaa-mm-dd_pais_df.Rdata
datos_procesados/aaaa-mm-dd_marco_muestral.Rdata

### 2-seleccion_muestra/2-validar_marco_muestral.R
Compare the area of the polygons in each state with the area of the corresponding state.

#### input 
procesamiento/funciones_leer_shapes.R - helper functions to read shapes
datos_procesados/aaaa-mm-dd_pais_df.Rdata - sampling frame before tidying
datos_procesados/aaaa-mm-dd_marco_muestral.Rdata - sampling frame
/LUSTRE/MADMEX/eodata/footprints/shapes_estados_mexico_proyeccion_inegi_lcc - Mexico state shapes

#### output
NA

Given the problem of estimating the percentage of area correctly classified
defined before, these scripts contain the code for obtaining the optimal sample
allocation for each stratum (defined in the sampling frame).

The optimal sample allocation problem is defined as minimizing the mean square
error of the estimator, subject to the maximum affordable (in economic terms)
sample size.

### 2-seleccion_muestra/optimizacion_funciones_auxiliares.R: 
This script contains the functions used to define and solve the optimization problem.
These functions are:

1. filtra_marco_muestral(): given a data frame with a column specifying the
stratum of each observation, this function filters observations belonging to
strata with less or equal size than "n_max_censo".

2. simula_parametros_poblacionales_desconocidos(): given a polygon sampling frame
with a column specifying the area of each polygon, this function simulates various
population parameters by deciding with certain probability p, if each polygon is
correctly classified (or not). These unknown population parameters are needed for
defining the population parameters.

3. obtiene_constantes_funcion_objetivo(): given a polygon sampling frame with 
columns specifying the area and stratum of each polygon, this function creates a
table with the population parameters (both computed and simulated) per stratum.
These parameters are needed to define an optimization problem.

4. encuentra_asignacion_optima(): this function defines and solves the optimization
problem using the data frame returned by obtiene_constantes_funcion_objetivo(),
a maximum total sample size, and a minimum sample size per stratum.

### 2-seleccion_muestra/3-optimizacion_asignacion_muestras.R:
Use case of the functions above

### 2-seleccion_muestra/6-seleccionar_muestra.R
Select sample, the sample size within each strata is numerically optimized.

#### input 
datos_procesados/aaaa-mm-dd_marco_muestral.Rdata - sampling frame
datos_procesados/aaaa-mm-dd_pais_df.Rdata - sampling frame before tidying
datos_procesados/aaaa-mm-dd_asignacion_optima_p_0.5_n_size.RData - list with sample size per strata

#### output
datos_procesados/aaaa-mm-dd_muestra.Rdata - data.frame with selected polygons
datos_procesados/aaaa-mm-dd_muestra_datos.Rdata - data.frame with selected polygons and tile info.

### 2-seleccion_muestra/7-crear_shapes_muestra_rslurm.R
Creates shapefiles with the polygons selected in the sample. It creates one file per state-tile.

#### input 
/LUSTRE/MADMEX/tw/entrega2/Estado/tile - RapidEye tiles with classified polygons
datos_procesados/aaaa-mm-dd_muestra_datos.Rdata - data.frame with selected polygons and tile info.

#### output
/LUSTRE/sacmod/validacion_madmex/muestra_shp_slurm/Estado shapes by state-tile with selected polygons

### 8-unificar_shapes_muestra.R
Merges the shapefiles with the sample to create a  unique shapefile per state with the selected polygons.

#### input 
/LUSTRE/sacmod/validacion_madmex/muestra_shp_slurm/Estado shapes by state-tile with selected polygons

#### output
/LUSTRE/sacmod/validacion_madmex/muestra_shp_merged_chica/Estado

## Selection of sample
The scripts need to be run as follows

1. 1-crear_marco_muestral_slurm.R -> aaaa-mm-dd_marco_muestral.Rdata
2. 2-validar_marco_muestral.R 
3. 3-5-optimizacion_asignacion_muestras -> aaaa-mm-dd_asignacion_optima_p_0.5_n_size.RData  
4. 6-seleccionar_muestra.R -> aaaa-mm-dd_muestra_datos.Rdata 
5. 7-crear_shapes_muestra_slurm.R -> muestra_shp_slurm
6. unificar_shapes_muestra.R -> muestra_shp_merged_chica/Estado