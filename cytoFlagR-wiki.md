## This tool consists of five main steps

#### 1. Pre-processing and transformation of FCS files of control samples containing live, pre-gated single cells and preliminary visual inspection of data 
#### 2. An Inter Quartile Range (IQR) based assessment to check for batch effects for each marker in each control sample provided for the negative and positive populations as well as the percent of positive cells. 
#### 3. An Earth Mover’s Distance based assessment to identify batch issues within every marker and control sample 
#### 4. A comprehensive summary of the assessment metrics described indicating potentially problematic batches and markers present in the data 
#### 5. Inspecting control samples using an unsupervised clustering-based assessment to highlight batch issues present within the unique cell populations of the data 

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