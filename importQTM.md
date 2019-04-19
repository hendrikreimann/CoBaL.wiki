This function imports data from the .mat files created by QTM into the CoBaL format, along with the associated labview data files. 

Optional parameters (passed as name-value pairs)
visualize: true/false - will provide visual feedback when toggled
SyncronizationMode: 'events', 'table', 'encoded' - decide how to synchronize between labview and QTM data
labview: true/false - toggle labview import on or off (default on)
qtm: true/false - toggle QTM import on or off (default on)

The code will go into the labview and qtm folders and attempt to import all files of the appropriate type found there. First it will parse the protocol.csv file in the labview folder and save the information to protocolInfo.mat. 

...