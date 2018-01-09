### 4-calculo_error/1-crear_tablas_bits.R
Reads the shapefiles from BITS and creates a data.frame with columns 

#### input: 
*/LUSTRE/sacmod/validacion_madmex/datos/chiapas* - shapefiles BITS

#### output:
*datos_procesados/aaaa-mm-dd_lista_bits_chiapas.RData* - list each entry corresponds to a RE tile, it is useful to keep this list to investigate differences among BITS polygons and the sampling frame.  
*datos_procesados/aaaa-mm-dd_bits_chiapas_df.RData* - data.frame that gathers the information across all tiles.

### 4-calculo_error/2-calcular_estimaciones.R
Computes estimates for the proportion of polygons correctly classified, and for the percentage of area correctly classified.

#### input:
*datos_entrega/aaaa-mm-dd_chiapas/* - shapefiles with sampled polygons classified by experts.  
*datos_procesados/2017-08-18_marco_muestral.Rdata*  
*datos_procesados/2017-08-18_pais_df.Rdata*  
