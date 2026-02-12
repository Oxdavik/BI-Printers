# BI-Printers

It's a Business Intelligence Project in group. The main theme is to understand the different creation processes to create an Extract Load Transform (ETL) flow.
To build this project, We used Talend Open Studio,DBT, server-json-api, Power BI to create dashboards.

# Project in depth:

FullPrint3D is a 3D Printer Company and wishes to use its data to understand customer's behavior, trends, optimizing cost,etc...
To build this project, we have 19 tables and divided the projects into three parts:
<img width="1245" height="350" alt="image" src="https://github.com/user-attachments/assets/bb5881b9-b077-4081-9e4a-dfe6f4c4f00a" />

<img width="553" height="704" alt="image" src="https://github.com/user-attachments/assets/e895adc2-3f74-4ad3-bb17-883c9c6d9059" />





# Prerequisites
First, you will need to download the ZIP File which contains a pdf file (the report in french), other zip files (Talend Jobs), SQL files (Scripts)
You will need to setup the environment by running docker-compose build to install all the necessary containers.
After that you will need to create a folder inside pgadmin: projet_bi and 3 schemas: dsid_dwh, dsid_raw and dsid_wrk.
Then you will need to run the different scripts on this specific order: 1- Raw, 2-Commande, 3-Impression, 4-Commande.

