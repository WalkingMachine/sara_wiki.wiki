## Acronyms 
* OID : open image dataset (google)

## Tools
* Train-YOLOv3-with-OpenImagesV4
* OIDv4_ToolKit

## Directory
* ~/Github/OIDv4_ToolKits/OID/Dataset : Downloaded images from OID

## Files
* ~/Github/Train-YOLOv3-with-OpenImageV4/CSVheadstoTXT.py : convert xml to txt for Darknet

## What to do ?
1. Clone both repository
2. On server :   
#### Get DATAS  
2.1. ```cd ~/Github/OIDv4_ToolKits ```      
2.2.  ```python3 main.py downloader --classes CLASSE1 CLASSE2 --type_csv all```
#### Convert DATAS to .txt (darknet format)
2.3. ```cp ~/Github/OIDv4_ToolKit/CSVheadstoTXT.py ~/Github/OIDv4_ToolKit/OID/Dataset/train/```     
2.4.     