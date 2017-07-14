This file lists the general (shared) parameters used for the calculations. For specific parameters on the different mosaics and stimuli used, see the `AllPaperCalculations` script.

The general parameters are the following:

``` Matlab
calcParams = assignCalibrationFile(calcParams);
calcParams.cropRect = [];
calcParams.OIvSensorScale = 0;
calcParams.KpLevels = 1;
calcParams.KgLevels = 0:5:30;
calcParams.S = [380 8 51];                              
calcParams.coneIntegrationTime = 0.050;                 
calcParams.sensorFOV = 1;                               
calcParams.trainingSetSize = 1000;                     
calcParams.testingSetSize = 1000;                       
calcParams.illumLevels = 1:50;                          
calcParams.standardizeData = true;                     
calcParams.cFunction = 3;                              
calcParams.dFunction = 1;                               
calcParams.usePCA = true;                               
calcParams.numPCA = 400;                               
calcParams.calcIDStr = params2Name_FirstOrderModel(calcParams);

```