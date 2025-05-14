# Getting started

## Required inputs and file formats


### Marker panel file with the following columns:  

#### 1. metal/fluorophore information [Column 1] 

#### 2. marker information [Column 2] 

#### 3. status to indicate if the marker is a phenotype, functional or reference marker [Column 3] 


Please ensure that the marker and metal/fluorophore names match ones present in the FCS files. CytoFlagR will not be able to detect them before transformation if they do not match. 



### FCS files information with the following columns:  

#### 1. FCS file names  

#### 2. control sample/biological sample information  

#### 3. batch information  

#### 4. sample ID (optional)  

#### 5. sample group (for example different stimulations or different type of control samples, optional) 

Please ensure that the column containing the file names is called ‘file’ 



### A folder/directory with all FCS files to be assessed using cytoFlagR.  
#### If you use `devtools::install_github()` to download cytoFlagR, all FCS files must be stored in the `data/` folder



## Example Usage

#### In this example, the CytoNorm dataset is used. This is a mass cytometry dataset. The number of batches used is 10 and the number of control samples: 4 (two unstimulated, two stimulated)

#### Load all required functions to use cytoFlagR. Make sure they are within your `cytoFlagR` folder.

```
source("cytoFlagR_R_functions.R")

source("auto_threshold_func.R")

source("auto_threshold_func_cytof.R")

source("editMarkerTable.R")

source("generate_marker_expression_densities.R")

source("selectMarkerList.R")

source("referenceMarkerSelection.R")
```


#### Select your data folder and read the fcs meta-data and marker information files

```
work.dir<-getwd() ### folder where cytoFlagR and related files are stored
data.dir<-rstudioapi::selectDirectory(caption = "Select FCS file folder", label = "Select", 
                                      path = getActiveProject()) ### folder where all FCS files, marker information file, and fcs meta-data file exist
### fcs information file
fcs.info<-data.frame(readr::read_delim(file.path(data.dir,"fcs_file_info.csv")))

### marker and fluorophore/metal tag information file
marker_tbl<-data.frame(readr::read_delim(file.path(data.dir,"panel_markers.tsv")))
```

#### Create an output folder to store cytoFlagR's outputs. Extract the list of markers and fluorophore/metal tags from your marker table.
```
output.dir<-file.path(paste0("output_",format(Sys.time(), "%Y.%m.%d_%H%M%S")))
dir.create(output.dir,recursive = TRUE, showWarnings = FALSE) ### this is the folder where your outputs

### store the tag and marker lists as well as their column names
tag_list<-marker_tbl[,"PnN"]
markers<-marker_tbl[,"PnS"]

tag_col<-names(marker_tbl)[1]
marker_col<-names(marker_tbl)[2]
```

#### Select an appropriate cofactor to transform your fcs files using `arcsinh` transformation. This changes with the dataset type.

#### cofactors commonly used in the field are -
#### 1. Mass Cytometry (CyTOF) datasets: 5 (some older publications also use 15)
#### 2. Conventional Flow Cytometry datasets: 150
#### 3. Spectral Flow Cytometry datasets: 6000

#### A transformed data frame with batch and control sample information is created
```
cf<-5 ### transformation cofactor
### create a transformed dataframe of all FCS files

ffdf<-create_transformed_dataframe(cf = cf, fcs_info = fcs.info, tag_list = tag_list, 
                                   marker_list = markers, marker_tbl = marker_tbl, 
                                   tag_colm = tag_col, marker_colm = marker_col, 
                                   output_dir = output.dir, file_dir = data.dir)
```


#### Preliminary visual inspection of data. The first output visualizations of cytoFlagR are a barplot for the number of cells per control sample, a Multi-Dimensional Scaling Plot, and a UMAP of cells in the control samples coloured by batch. 

```
batch_col<-"batch"
control_col<-"control"

controls<-as.character(unique(fcs.info$control)) ### you may input your own character list if you want the names to be ordered. For example: controls<-as.character("control_1","control_2","control_3")

batches<-as.character(unique(fcs.info$batch)) ### you may input your own character list if you want the names to be ordered. For example: batches<-as.character("batch_1","batch_2",...,"batch_10")

sample_ids<-as.character(unique(fcs.info$sample_id))

#### number of cells per sample ####
#### axis size, plot width, and plot height are customizable
generate_number_of_cells_plot(df = ffdf, batch_colm = batch_col, control_colm = control_col, 
                              batch_list = batches, control_list = controls, output_dir = output.dir, 
                              axis_size = 20, width = 22.5, height = 14.6)

#### MDS plot across samples #####
#### axis size, plot width, and plot height are customizable
generate_MDS_plot(df = ffdf, batch_colm = batch_col, control_colm = control_col, 
                  marker_list = markers,sample_colours = sample_colours, output_dir = output.dir, 
                  axis_size = 15, width = 6.2, height = 6)

#### UMAP of controls annotated by batch colours ####
#### axis size, plot width, and plot height are customizable
generate_UMAP(df = ffdf, batch_colm = batch_col, control_colm = control_col, 
              marker_list = markers, batch_list = batches, control_list = controls, 
              sample_ids = sample_ids, batch_colours = batchColours, output_dir = output.dir, 
              axis_size = 11, width = 5, height = 5)
```