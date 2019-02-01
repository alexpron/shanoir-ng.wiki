Connect to web interface of dcm4che archive 5:
* http://localhost:8081/dcm4chee-arc/ui2/#/device/devicelist
* Click configuration in the left menu bar
* And create 2 AET titles:
* * Click on AE list and click on create/plus
* * * In New Network Connection
* * * * Name: SHANOIR-SCU
* * * * Host: import
* * * * Port: 11115
* * * In Network AE
* * * * Name: SHANOIR-SCU
* * Click apply
* * Click on AE list and click on create/plus
* * * In New Network Connection
* * * * Name: SHANOIR-SCP
* * * * Host: import
* * * * Port: 44105
* * * In Network AE
* * * * * Name: SHANOIR-SCP
* * Click apply
* * Both configs need to match the application.yml of import