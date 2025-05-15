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



# Example Usage

#### In this example, the CytoNorm dataset is used. This is a mass cytometry dataset. The number of batches used is 10 and the number of control samples: 4 (two unstimulated, two stimulated). Download the FCS files from FlowRepository [FR-FCM-Z247](http://flowrepository.org/id/FR-FCM-Z247)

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


## Step 1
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


#### Preliminary visual inspection of data. The first output visualizations of cytoFlagR are:
 
#####   i. a barplot for the number of cells per control sample to check for variations in cell number, 
#####  ii. a Multi-Dimensional Scaling Plot to check for batches that are separated, and 
##### iii. a UMAP of cells in the control samples coloured by batch to check for uneven batch mixing

##### NOTE: you are allowed to set your own axis label size as well as plot width and height for all the plots cytoFlagR generates

```
batch_col<-"batch"
control_col<-"control"

controls<-as.character(unique(fcs.info$control)) ### you may input your own character list if you want the names to be ordered. For example: controls<-as.character("control_1","control_2","control_3")

batches<-as.character(unique(fcs.info$batch)) ### you may input your own character list if you want the names to be ordered. For example: batches<-as.character("batch_1","batch_2",...,"batch_10")

sample_ids<-as.character(unique(fcs.info$sample_id))

###~ number of cells per sample ~###
### axis size, plot width, and plot height are customizable
generate_number_of_cells_plot(df = ffdf, batch_colm = batch_col, control_colm = control_col, 
                              batch_list = batches, control_list = controls, output_dir = output.dir, 
                              axis_size = 20, width = 22.5, height = 14.6)

###~ MDS plot across samples ~###
### axis size, plot width, and plot height are customizable
generate_MDS_plot(df = ffdf, batch_colm = batch_col, control_colm = control_col, 
                  marker_list = markers,sample_colours = sample_colours, output_dir = output.dir, 
                  axis_size = 15, width = 6.2, height = 6)

###~ UMAP of controls annotated with batch colours ~###
### axis size, plot width, and plot height are customizable
generate_UMAP(df = ffdf, batch_colm = batch_col, control_colm = control_col, 
              marker_list = markers, batch_list = batches, control_list = controls, 
              sample_ids = sample_ids, batch_colours = batchColours, output_dir = output.dir, 
              axis_size = 11, width = 5, height = 5)
```

#### For the IQR-based assessments, marker expression distributions across batches for every control are divided into negative and positive populations using a cutoff value. This is generated automatically by cytoFlagR. 
Marker expression density plots are generated for each marker with automated cutoff values. However, you, as a user can change these cutoffs for every marker to one that you deem more appropriate or read a file with your own cutoffs if you wish.

```
### remove reference marker
markers_1<-as.character(marker_tbl[which(marker_tbl$status!="reference"),"PnS"])
### or use this to deselect reference marker and save the rest to calculate marker cutoffs:
markers_1<-selectMarkerList(marker_tbl, column_name = marker_col)

#### dataset type: change to "flow" if using spectral or conventional flow data
auto_cutoffs<-data.frame(automated_threshold_DF(df = ffdf, markers = markers_1, 
                                                control_list = controls, batch_list = batches, 
                                                batch_colm = batch_col, subsample = "no", 
                                                dataset_type = "mass",output_dir = output.dir))

### plot and save marker expression densities to pdf
write_density_plot_per_marker(marker_list = markers_1, df = ffdf, batch_list = batches, 
                              control_list = controls, auto_cutoffs = auto_cutoffs, 
                              batch_colm = batch_col, control_colm = control_col, 
                              output_dir = output.dir, wd = 12, ht = 11, axis_size = 14,
                                        file_name = "panel_marker_expression_densities")
```

#### updated and save the updated marker cutoff values

```
### launch interface to update your marker thresholds
### Change automated marker cutoff values, close the app after downloading file

editMarkerTable(auto_cutoffs)
```

#### Generate biaxial dotplots of marker densities against a reference marker with automated cutoff values

```
### launch the interface to choose a reference marker
ref_marker<-referenceMarkerSelection(marker_tbl, column_name = marker_col)

### plot and save the dot plots as pdf
draw_biaxial_dotplots(df = ffdf, ref_marker = ref_marker, marker_list = markers_1, 
                      control_list = controls, batch_list = batches, 
                      samps = sample_ids, auto_cutoffs = updated_auto_cutoffs, 
                      wd = 15, ht = 20, axis_size = 25, output_dir = output.dir)
```


## Step 2
#### These automated marker thresholds are used to get the negative populations, positive populations, and percent positive cells of all markers and all controls. The MFI values for negative and positive populations are calculated and the final median marker expressions are used by cytoFlagR.

```
### MFIs of negative population
nMFIdf<-data.frame(neg_mfi_df_all(df = ffdf, markers = markers_1, cutf = updated_auto_cutoffs, 
                                  sample_col_name = control_col, batch_col_name = batch_col, 
                                  min_cells = TRUE))
### MFIs of positive population
pMFIdf<-data.frame(pos_mfi_df_all(df = ffdf, markers = markers_1, cutf = updated_auto_cutoffs, 
                                  sample_col_name = control_col, batch_col_name = batch_col, 
                                  min_cells = TRUE))
### percent of positive cells
posdf<-data.frame(percent_pos_df_all(df = ffdf, markers = markers_1, cutf = updated_auto_cutoffs, 
                                     ctrls = controls, sample_col_name = control_col, 
                                     batch_col_name = batch_col))
```

#### Problematic batches present within each control sample for every marker are flagged for each of the three IQR based metrics (-MFI, +MFI, and %pos)

```
iqrdf<-iqr_dataframe(neg_df = nMFIdf,pos_df = pMFIdf, percent_pos_df = posdf, 
                       markers = markers_1, sample_col_name = control_col, 
                     batch_col_name = batch_col, output_dir = output.dir)
```
#### Batches flagged in the -MFI, +MFI, and %pos metric are visualized for every marker across all control samples

```
### optional: you can change the names of controls to 1, 2, 3, 4, etc.
control_labels<-as.character(seq(1,length(controls)))
names(control_labels)<-controls ### assign control sample name to labels
### if using different labels for controls, use ctrl_labs = control_labels, else use ctrl_labs = controls

###~~ Generate boxplot of flagged batches for each marker (variable axes) ~~###

###~ boxplots with flags for -MFI metric ~###
generate_IQR_metric_boxplots(iqr.plt = iqrdf, type = "-MFI", markers = markers_1, 
                             ctrl_labs = control_labels, colours = batchColours, 
                             batch_list = batches, control_list = controls, output_dir = output.dir, 
                             width = 11, height = 10)

###~ boxplots with flags for +MFI metric ~###
generate_IQR_metric_boxplots(iqr.plt = iqrdf, type = "+MFI", markers = markers_1, 
                             ctrl_labs = control_labels, colours = batchColours, 
                             batch_list = batches, control_list = controls, output_dir = output.dir, 
                             width = 11, height = 10)

###~ boxplots with flags for %pos metric ~###
generate_IQR_metric_boxplots(iqr.plt = iqrdf, type = "%pos", markers = markers_1, 
                             ctrl_labs = control_labels, colours = batchColours, 
                             batch_list = batches, control_list = controls, output_dir = output.dir, 
                             width = 11, height = 10)


###~~ Generate boxplot of flagged batches for each marker (fixed axes) ~~###

###~ boxplots with flags for -MFI metric ~###
generate_fixed_IQR_metric_boxplots(iqr.plt = iqrdf, type = "-MFI", markers = markers_1, 
                                   ctrl_labs = control_labels,colours = batchColours, 
                                   batch_list = batches, control_list = controls, 
                                   output_dir = output.dir, width = 11, height = 10)

###~ boxplots with flags for +MFI metric ~###
generate_fixed_IQR_metric_boxplots(iqr.plt = iqrdf, type = "+MFI", markers = markers_1, 
                                   ctrl_labs = control_labels,colours = batchColours, 
                                   batch_list = batches, control_list = controls, 
                                   output_dir = output.dir, width = 11, height = 10)

###~ boxplots with flags for %pos metric ~###
generate_fixed_IQR_metric_boxplots(iqr.plt = iqrdf, type = "%pos", markers = markers_1, 
                                   ctrl_labs = control_labels,colours = batchColours, 
                                   batch_list = batches, control_list = controls, 
                                   output_dir = output.dir, width = 11, height = 10)

```


## Step 3
#### EMD-based assessments use complete marker distributions across batches and controls. For every marker in every control sample, pairwise EMD of pairs of batches are calculated and stored as a list of lists of EMD matrices. A pair of batches with a greater EMD measure means they are more dissimilar to each other and a lower EMD measure indicates similarity between the distributions.

```
### prepare data for EMD calculations, reshape the data to long form
cdf<-data.frame(reshape_df(df = ffdf, sample_col_name = control_col, 
                           batch_col_name = batch_col, markers = markers_1))

### pairwise EMD per marker for each control sample across batches
pairwise_EMDs_per_marker<-EMD_list(df = cdf, samps = sample_ids, markers = markers_1, 
                                   batch_list = batches, control_list = controls, num = 20000)
```

#### A heat map of EMDs of all batch pairs for every marker and control sample are visualized as a heat map along with the median EMD value for every batch. These median EMDs are ordered and a batch with median EMD > 5 is considered as problematic and therefore, flagged. This threshold is set at 3 for mass cytometry datasets. 

```
### pairwise EMD heatmaps
generate_EMD_heatmaps(emds_list = pairwise_EMDs_per_marker, batch_list = batches, 
                      markers = markers_1, controls = controls, threshold = 3, 
                      output_dir = output.dir, axis_size = 18, width = 13, height = 12)

### boxplots of pairwise EMDs ordered by median EMD values
generate_EMD_boxplots(distdf = pairwise_EMDs_per_marker, batch_list = batches, 
                      markers = markers_1, control_list = controls, batch_colours = batchColours, 
                      threshold = 3, output_dir = output.dir, axis_size = 18, 
                      width = 11.5, height = 10.5)

### table of EMD metric flags
emdf<-data.frame(emd_med_vals(df = cdf, markers = markers_1, samps = sample_ids, 
                              control_list = controls, batch_list = batches, threshold = 3, 
                              output_dir = output.dir, num = 20000))

### remove re-shaped dataframe after EMD assessment is complete
rm(cdf)
```


## Step 4
#### Next, cytoFlagR generates a summarized heat map of flags across all four assessment metrics (-MFI, +MFI, %pos, and EMD) for every marker, batch, and control sample ranked from most to least flagged batch and marker. This provides users with a comprehensive summary of potential batch effects that exist on a global scale in their data.

```
### ranked, summarized heatmap of all assessment metrics
generate_ranked_flagged_hmap(emd_df = emdf, iqr_df = iqrdf, batch_list = batches, 
                             controls = controls, markers = markers_1, 
                             batch_cols = batchColours, output_dir = output.dir)
```


## Step 5
#### Clustering-based assessment of dataset. cytoFlagR evaluates cell populations determined by unsupervised clustering of control samples across all batches and selected markers to check for technical variations that can potentially impact these clusters.

```
### generate unique clusters using FlowSOM

### get the phenotype/lineage markers used for clustering. Launch the app, select markers for clustering, save and close the app
pheno_markers<-selectMarkerList(marker_tbl, column_name = marker_col)

### OR use this if your marker table specifies phenotypic markers
pheno_markers<-marker_tbl[(marker_tbl$status=="phenotype"),"PnS"]

### subsampled dataframe used to determine unique clusters of controls
filter_df<-getFlowSOM_clusters(data_f = ffdf, markers = pheno_markers, seed = 250, 
                               meta_cluster_num = 15, samps = sample_ids, num = 20000, 
                               output_dir = output.dir)
### reset to your current working directory to ensure plots are saved in your output folder
setwd(work.dir)

### get the list of clusters determined
cell_cluster_vector<-filter_df[,"cluster"]
```

##### Generate barplot of cluster sizes and a heatmap of scaled median marker expressions across clusters
```
### generate cluster sizes plot
clusterSizes_plot(cluster_df = filter_df, seed = 250, meta_cluster_num = 15, 
                  output_dir = output.dir, width = 5, height = 4)
### generate marker expression cluster heatmap
clustering_heatmap(cluster_df = filter_df, markers = pheno_markers, cluster_colrs = clustColors, 
                   cell_cluster_vector = cell_cluster_vector, seed = 250, meta_cluster_num = 15, 
                   axis_size = 15, num_size = 8.4, output_dir = output.dir,width = 11.5, height = 8)
```

#### Next, cytoFlagR checks if any of the batches have an impact on the cell clusters by calculating the proportion of cells from these batches in each cluster as well as if these problematic batches exist in all or only one control sample.

```
### barplots of batch proportions per cluster; list of batches > 2x expected proportion saved
colr_batch<-batchColours[1:length(batches)]
proportion_of_batches_per_cluster(cluster_df = filter_df, cell_cluster_vector = cell_cluster_vector, 
                                  batch_list = batches, batch_colours = batchColours, 
                                  meta_cluster_num = 15, seed = 250,output_dir = output.dir, 
                                  width = 2000, height = 1900, axis_size = 12)

### batches that impact clustering
batch_props<-proportion_of_batches_per_cluster_table(cluster_df = filter_df, 
                                                     cell_cluster_vector = cell_cluster_vector, 
                                                     batch_list = batches, meta_cluster_num = 15, 
                                                     seed = 250, output_dir = output.dir)

### boxplots of proportion of batches in each cluster across all control samples
proportion_of_batches_across_control_samples(cluster_df = filter_df, 
                                             cell_cluster_vector = cell_cluster_vector, 
                                             batch_props_df = batch_props, batch_list = batches, 
                                             control_list = controls, batch_colours = batchColours, 
                                             output_dir = output.dir, meta_cluster_num = 15, seed = 250,
                                             axis_size = 12, width = 3800, height = 5800)

### A UMAP of clusters coloured by batch colours is generated as an additional visualization to check if certain batches drive certain clusters
generate_cluster_UMAP(df = filter_df, marker_list = pheno_markers, batch_list = batches, 
                      batch_colours = batchColours, seed = 250, meta_cluster_num = 15, 
                      output_dir = output.dir, axis_size = 15, width = 5, height = 5)
```

### With this comprehensive assessment of your dataset using cytoFlagR, you are now able to determine the right solution to correct for these potential batch effects by exclusion of potentially problematic batches or markers from your downstream analysis or applying a suitable batch normalization tool on your data.