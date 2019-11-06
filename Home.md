# Macrophage Analysis Wiki

This is a short overview on the scripts an analysis provided in this repository. The analysis tools are written in Python 3.6, the following python modules need to be installed:
* numpy 
* seaborn
* matplotlib
* pandas as pd
* scipy
* skimage

## Usage

![workflow diagram](https://github.com/wgiese/MacrophageAnalysis/blob/master/workflow.svg)

The workflow is shown in the diagram above. As input the following files need to be provided

### Metafile

| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |

### Series of vessel images

### X-Y positions of macrophages

### Parameter file

The parameter file has the following content
```
{
    "data_directory": "/directory/to/your/data/",

    "meta_data_file_1" : "meta_file_1",

    "subfolder_vessel_images_1" : "subfolder_1",

    "channels_dataset_1" : ["channel_name_1"],

    "meta_data_file_2" : "meta_file_1",

    "subfolder_vessel_images_2" : "subfolder_2",

    "channels_dataset_2"  : ["channel_name_1","channel_name_2"]
}
```

Here you can adjust folder names and channel names etc.





## Features

The following features can be calculated
1. nearest distance of macrophages to the vessels
2. nearest distance of macrophages to thick vessels (here thick is defined by a threshold on the vessel area)
3. nearest distance of macrophages to thin vessels (here thin is defined by a threshold on the vessel area)
4. normalized distance of macrophages to the vessels (here the distances are normalized to the distances that would stem from a completely random distribution)
5. occupancy of vessels
6. n-nearest neighbour ditances among macrophages

### Acknowledgements

![leducq _logo](https://fondationleducq.org/wp-content/uploads/2014/04/leducq-logo2.png)
