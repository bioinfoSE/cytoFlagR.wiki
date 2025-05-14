## Getting started

### Required inputs and file formats


#### Marker panel file with the following columns:  

##### 1. metal/fluorophore information [Column 1] 

##### 2. marker information [Column 2] 

##### 3. status to indicate if the marker is a phenotype, functional or reference marker [Column 3] 


Please ensure that the marker and metal/fluorophore names match ones present in the FCS files. CytoFlagR will not be able to detect them before transformation if they do not match. 



#### FCS files information with the following columns:  

##### 1. FCS file names  

##### 2. control sample/biological sample information  

##### 3. batch information  

##### 4. sample ID (optional)  

##### 5. sample group (for example different stimulations or different type of control samples, optional) 

Please ensure that the column containing the file names is called ‘file’ 



#### A folder/directory with all FCS files to be assessed using cytoFlagR.  
##### If you use `devtools::install_github()` to download cytoFlagR, all FCS files must be stored in the `data/` folder