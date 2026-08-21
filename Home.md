Welcome to the Altimetry Water Level Data Management Tool (AltimetryWaterLevelDMT) wiki!

In this wiki the handling of this tool is explained through guides.

**:pushpin: Explanation of text colors**

**Want to work with different basin?**  Change inputs where $\color{#00AB39}{\text{the text is green colored}}$ and follow the subsequent steps in the guides.

**Want to download recent data from dataprocessing center websites?** Find $\color{#F28100}{\text{the orange colored texts}}$ and follow the subsequent steps in the guides. 


# How to create an account on dataprocessing center websites to access satellite data

Downloading CLMS, Dahiti and Hydroweb data requires an account.

## CLMS

1. Go to [dataspace.copernicus.eu](https://dataspace.copernicus.eu/)
2. Click on _Your profile_. Register and follow the instructions of the website or login if you already
have an user.
<img width="463" height="141" alt="CLMS_guide_1" src="https://github.com/user-attachments/assets/d4b7cfdc-8e43-4b08-8dca-f639b5c08718" />

3. Copy your username and password and insert in an empty excel file. Username should be in
field A1 and password in field A2. Save the excel file as CSV. Store the CSV in the folder
_Files2Download_CLMS_Data_ is stored. The name of the CSV file should be _CLMS_credentials_Name.csv_.
Insert your name instead of _Name_.
4. Copy the name of the CSV file and insert in python code [as shown in the guide for using python scripts](#how-to-use-python-scripts-for-downloading-the-newest-satellite-data-from-the-dataprocessing-center-websites).

## Dahiti

1. Go to [registration page](https://dahiti.dgfi.tum.de/en/register/) and create an account.
2. Sign in. If login is failed write an email to <christian.schwatke@tum.de>. Or try request a new
password [here](https://dahiti.dgfi.tum.de/en/password/).
3. Click _My Profile_ and scroll down where API-Key appears.
<img width="156" height="141" alt="Dahiti_guide1" src="https://github.com/user-attachments/assets/70c50ea4-71ef-495e-b99a-c06c78d3ded1" />

4. Click _Request/Renew API-Key_. Copy the API-Key and insert in python code [as shown in the guide for using python scripts](#how-to-use-python-scripts-for-downloading-the-newest-satellite-data-from-the-dataprocessing-center-websites).

## Hydroweb

1. Go to [Hydroweb website](https://hydroweb.next.theia-land.fr/authentication/login?callbackURL=%2F) and create an account.
2. Sign in.
3. Click on 
<img width="143" height="49" alt="image" src="https://github.com/user-attachments/assets/7a8f39e6-6484-4fb1-9a4a-fa752a02571b" />

4. Click on _My Account_.
5. Create and copy the API-Key and insert in python code [as shown in the guide for using python scripts](#how-to-use-python-scripts-for-downloading-the-newest-satellite-data-from-the-dataprocessing-center-websites).

# How to use python scripts for downloading the newest satellite data from the dataprocessing center websites 

## CLMS

1. Go to folder _Files2Download_CLMS_Data_. Make sure the CSV file _CLMS_credentials_Name.csv_ is in this folder.
2. Open python script _Download_CLMS_data.py_ and insert the name of the CSV file _CLMS_credentials_Name.csv_ on line 30. Change line 33 if needed - see comment on line 33.
3. Before the python script can download data for a specific basin, there are some extra steps to make. Go to [River Water Level 2002-present (vector), global, Near Real Time – version 2](https://land.copernicus.eu/en/products/water-bodies/water-level-rivers-near-real-time-v2.0#download).
4. Click this _CSV resource_ and download the CSV file. Store the CSV file in folder
_Files2Download_CLMS_Data_. This CSV file contains all CLMS stations in the world. $\color{#F28100}{\text{(Download this CSV file again when the newest data is needed and follow the next steps.)}}$
<img width="693" height="349" alt="CLMS_guide_2" src="https://github.com/user-attachments/assets/3f274290-63da-47b6-b8c1-e2b868a4ccd0" />

5. Open _CLMS_CSV2MatFile.m_. Make sure the CSV filename is correctly written on line 9. Run
Matlab script to convert CSV to a Matlab file called _CLMS_CSV2MAT.mat_
6. Open _CLMS_Extract_Stations_from CSV.m_.
$\color{#00AB39}{\text{If working on other basin, then change the name of the basin on line 14.}}$
7. Run Matlab script. It will take some time. The output file is a CSV file called
_CLMS_Basinname_Station_Information.csv_ (_Basinname_ indicates the desired basin) and contains only
the CLMS stations inside the desired basin. Make sure the CSV file is in folder
_Files2Download_CLMS_Data_.
8. Go back to the python script _Download_CLMS_data.py_.
9. Insert the name of the CSV file (_CLMS_Basinname_Station_Information.csv_) on line 42.
10. Open Spyder or other program and run the python script. Ignore the error _Status code_: 422, which
appears because the first row in the CSV file contains the title for each columns.
11. A new folder, called _downloads_ appears in the folder, which contains the downloaded files. Rename
the folder to _Raw_CLMS_basinname_. Give the name of the downloaded basin instead of _basinname_.
12. In folder _Files2Download_CLMS_Data_ find the Matlab file _Unique_CLMS_data.m_. Open it and
change the name of folder on line 6. Run the script. The output is a Matlab file called _Selected_CLMS_Stations.mat_


## Dahiti

> :warning: The download of data is limited to 250 stations for every 24 hours.

1. Open python script _Download_Dahiti_data.py_
2. Insert API key on line 35.
3. $\color{#00AB39}{\text{If working on other basin, change the area of interest by giving max and min of latitude and longitude on line 65-68.}}$
4. On line 91 `for target in targets[:250]:` the first 250 Dahiti stations will be downloaded.
5. Open Spyder or other program and run the python script. When the python script has ran, it will display the total number of Dahiti stations found within the chosen basin. For example: Dataset(s) found: 567
$\color{#F28100}{\text{(When the data of basin needs to be updated, run the python script again and follow the next steps.)}}$
6. The Dahiti data appears in the computer’s _Downloads_ folder. Create a folder named _Dahiti_basinname_,
where _basinname_ indicates the name of the downloaded basin. Move the Dahiti data from _Downloads_
folder to _Dahiti_basinname_ folder. Move the _Dahiti_basinname_ folder into the main folder. 
7. To download the next batch of stations, modify the index range on line 91 in script _Download_Dahiti_data.py_ `for target in targets[:250]:` to `for target in targets[250:500]:`. Continue increasing the range in increments of 250, for example: [500:750], [750:1000]. Repeat the download with modified index range for every 24 hours until all stations have been downloaded. 

## Hydroweb

1. Open python script _Download_Hydroweb_data.py_
2. Insert API key on line 42.
3. Add the area of interest by giving the max and min of latitude and longitude inside _bbox_ on line 51. The order of giving the coordinates is shown on line 47. $\color{#00AB39}{\text{ If working on other basin, change the area of interest.}}$
4. On line 51 make sure the identifier is _HYDROWEB_RIVERS_OPE_. 
Each data product available on [Hydroweb website](https://hydroweb.next.theia-land.fr/) has a unique identifier listed under _Details_. To download a different data product, replace the identifier.
5. Open Spyder or other program and run the python script.
$\color{#F28100}{\text{(When the data of basin needs to be updated, run the python script again and follow the next steps.)}}$
6. A new folder named _my_hydroweb_data_(given date).zip_ appears. Change the name of the folder to
_Hydroweb_basinname_, where _basinname_ indicates the name of the downloaded basin.

# How to download other datasets from websites

> :warning: The scripts were created using MATLAB version R2024b. Using an older version may result in errors.

## GWM lakes

1. Go to [website for gwm lake](https://earth.gsfc.nasa.gov/gwm/lake/Index).
2. Click on _Download all the 10-day Resolution Products_.
<img width="409" height="437" alt="image" src="https://github.com/user-attachments/assets/73d34dc9-ac0c-4c8e-ad35-6ea7731fb75d" />

3. After the download rename the folder to _gwm_lake_10day_ and move it to the main folder.
4. Open the Matlab script _Extract_GWM_lake_data.m_ and run.
5. The output is a Matlab file called _GWM_Lake_Data_basinname.mat_, where _basinname_ indicates the name of the chosen basin. This Matlab file will be used in the Matlab script _Analysis_ProcessingCentres_Data.m_.


## HydroLAKES

1. Go to [website for HydroLAKES](https://www.hydrosheds.org/products/hydrolakes).
2. Scroll down to _Data download_ and download _Lake polygons (including all attributes) in shapefile format_.
3. Move the downloaded _HydroLAKES_polys_v10_shp_ folder to _BackgroundFiles_ folder.
4. Open the Matlab script _HydroLAKES_in_Basin.m_ 
5. Make sure the name of the chosen basin is correct on line 9 and also the name of the downloaded folder on line 26. 
6. Run the Matlab script. 
7. The output are hydrolakes inside the chosen basin, saved as vec files in the folder _HydroLAKES_. Those files will be used in the Matlab script _Analysis_ProcessingCentres_Data.m_.

## HydroRIVERS

1. Go to [website for HydroRIVERS](https://www.hydrosheds.org/products/hydrorivers).
2. Scroll down to _Data download_.
3. Download the desired data with shapefile format. 
4. Move the downloaded folder to _BackgroundFiles_ folder.
5. Open _HydroRIVERS_in_Basin.m_.
6. Change the name of basin on line 10.
7. Change _threshold_ on line 30 depending on how many rivers desired. 
8. Run the Matlab script.
9. The output are hydrorivers inside the chosen basin, saved as vec files in the folder _HydroRIVERS_. Those files will be used in the Matlab script _Analysis_ProcessingCentres_Data.m_.

# How to use the Matlab scripts from the main folder

> :warning: The scripts were created using MATLAB version R2024b. Using an older version may result in errors.

## _Extract_CLMS_data.m_

1. Open _Extract_CLMS_data.m_
2. Change inputs on line 19-109. Following variables are frequently adjusted:
- TempCoveragePct
- MaxDays
- startperiod
- endperiod

$\color{#00AB39}{\text{When working on another basin, the following variables need to be changed:}}$
- PlaceOfFiles
- BasinName
3. Run the script.


## _Extract_Dahiti_data.m_

1. Open _Extract_Dahiti_data.m_
2. Change inputs on line 18-108. Following variables are frequently changed:
- TempCoveragePct
- MaxDays
- startperiod
- endperiod

$\color{#00AB39}{\text{When working on another basin, the following variables need to be changed:}}$
- PlaceOfFiles
- BasinName

3. Run the script.


## _Extract_Hydroweb_data.m_

1. Open _Extract_Hydroweb_data.m_
2. Change inputs on line 18-108. Following variables are frequently changed:
- TempCoveragePct
- MaxDays
- startperiod
- endperiod

$\color{#00AB39}{\text{When working on another basin, the following variables need to be changed:}}$
- PlaceOfFiles
- BasinName

If the identifier was replaced with other input than _HYDROWEB_RIVERS_OPE_ in the python script _Download_Hydroweb_data.py_ the following is needed to know:

Other data product from Hydroweb might have different data structure, therefore there might be needed to make adjustments in this matlab script. Change the name of folder, where the new data is, on line 34. Change the input for which last line the txt-file should be read for accessing only the data columns. Depending on how the data product is structured the script given on line 118-138 should be changed. 

3. Run the script.


## _Analysis_ProcessingCentres_Data.m_

>:warning: The Matlab file _Analysis_ProcessingCentres_Data.m_ can only be used when the folder _Saved_Matlab_Files_
with the subfolder _Basinname_Extracted_Stations_ contains the Matlab files of CLMS, Dahiti and Hydroweb dataprocessing centres
from the same period of year. Those Matlab files are generated from Matlab files _Extract_Basinname_data.m_
by second selection.

1. Open the Matlab file _Analysis_ProcessingCentres_Data.m_
2. Change following inputs:
- PeriodYear on line 35
- Distance between stations for finding triple and double matches on line 211

$\color{#00AB39}{\text{When working on another basin, the following also needs to be changed:}}$
- Path of files on line 18-19
- BasinName on line 26
- Name of Gwm lake matlab file on line 271

3. Optional: To change the number of time series plots shown in the figure window, modify the value
(9) on lines 235, 248, 256 and 266.
4. Run the script.

# Adding custome shapefiles

If you wish to use other shapefiles to work with, instead of the 33 main world basin vectors, do the following steps:

1. Under the folder _BackgroundFiles_ create a new folder and name it _Custom_shapefiles_.
2. Add the desired shapefile to the folder _Custom_shapefiles_. 
3. Open the Matlab file _shapefile2vec.m_ and on line 11 change the name of the imported shapefile. 
4. On line 20 add the name of the attribute from the shapefile that will determine what the created vec files would be called. The names of the vec files will indicate the names for specific areas.
5. On line 30 the amount of decimals for coordinates can be changed. 
6. Run the Matlab file _shapefile2vec.m_. The vec files are saved in a folder named _Custom_vec_files_ Feel free to rename the folder, so it reveals its content.
7. Change the path given for _basinVectors_ to the renamed folder _Custom_vec_files_ in the following scripts:
- _CLMS_Extract_Stations_from_CSV.m_ in _Files2Download_CLMS_Data_ folder on line 9
- _Extract_Dahiti_data.m_ and _Extract_Hydroweb_data.m_ on line 11
- _Extract_GWM_lake_data.m_ on line 10
- _HydroLAKES_in_Basin.m_ in _BackgroundFile_ folder on line 7
- _Analysis_ProcessingCentres_Data.m_ on line 384

# Citation to datasets downloaded from websites

Make sure to cite to used datasets. Below you can find information about where to find information about how to make the citation.

## CLMS

The way to cite it: [Data policy](https://land.copernicus.eu/en/data-policy)

The DOI url to the CLMS dataset: [CLMS dataset information](https://land.copernicus.eu/en/products/water-bodies/water-level-rivers-near-real-time-v2.0#general_info) 

## Dahiti

The way to cite it: [Dahiti dataset information](https://dahiti.dgfi.tum.de/en/products/water-level-altimetry/)

## Hydroweb

Follow this guide for finding the citation:
1. Sign in on [Hydroweb webpage](https://hydroweb.next.theia-land.fr/)
2. Click on _Catalog_
<img width="1053" height="52" alt="image" src="https://github.com/user-attachments/assets/859fe405-121f-4516-b51f-e26816b6af25" />

3. In the search bar type in: Theia Hydroweb Operational Rivers
4. Click on _Details_
<img width="467" height="258" alt="image" src="https://github.com/user-attachments/assets/0df352eb-95c9-4b6c-aabe-fc1eb5fa2ad1" />

5. At the bottom of _description_ you find the details for citation.

## Gwm lakes

Coming soon...

## HydroLAKES

The downloaded _HydroLAKES_ folder comes with a "HydroLAKES_TechDoc_v10.pdf", where the information about citation is described on page 15.

The document and citation is also available on the [HydroLAKES dataset information](https://www.hydrosheds.org/products/hydrolakes).

## HydroRIVERS

The downloaded _HydroRIVERS_ folder comes with a "HydroRIVERS_TechDoc_v10.pdf", where the information about citation is described on page 7.

The document and citation is also available on the [HydroRIVERS dataset information](https://www.hydrosheds.org/products/hydrorivers).
