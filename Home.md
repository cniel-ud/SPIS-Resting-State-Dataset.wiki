This repo contains the processed dataset of [SPIS-Resting-State-Dataset](https://github.com/mastaneht/SPIS-Resting-State-Dataset). Each `EEG` file contains processed raw data for each subject. The data was processed by:
1. Removing non-EEG channels.
2. Applying Common Average Reference filter.
3. Applying High Pass filter with 1 Hz as a cutoff frequency. 
`EEG` structure also contains the calculated Independent Components (IC) and its related information such as mixing matrix. It also contains the label of each IC. Labeling was performed using [ICLabel](https://github.com/sccn/ICLabel) 

Channels Locations file was also added. It shows estimate locations for each electrode based on their label. 

