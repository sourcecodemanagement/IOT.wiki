import os
import sys


APPIOT_URL = 'https://ddmiit-api.ddm.iot-accelerator.ericsson.net/'
#API_KEY = 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJkbklkIjoiMDAwMDAwMDAtMDAwMC0wMDAwLTAwMDAtMDAwMDAwMDAwMDAwIiwicGVybWlzc2lvbnMiOm51bGwsImlzcyI6ImFwcGlvdHdlYmFwaSIsImF1ZCI6ImFwcGlvdHdlYmFwaSIsImV4cCI6MTU1OTgyMjA0NSwibmJmIjoxNTUxODczMjU1LCJpYXQiOjE1NTE4NzMyNTUsIm5hbWUiOiJ0ZXN0MSIsInRva2VuVHlwZSI6ImFjY2Vzc1Rva2VuIiwidXNlcklkIjoiMDAwMDAwMDAtMDAwMC0wMDAwLTAwMDAtMDAwMDAwMDAwMDAwIn0=.48QZpIJ6m//EW4tOt8+mnrC7BJ44+9kPnEPE2eTAZO8='
#DEVICE_NETWORK_ID = 'edd93bb5-9ede-4a0d-8ec3-70b0973f8a38'
#DEVICE_NETWORK_ID = '2a1a6b25-9988-4009-b83c-8f11506dc247'
DEVICE_NETWORK_ID = '23cf46ca-ef61-4f68-963b-469ea645a2bc'
API_KEY = 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJkbklkIjoiMDAwMDAwMDAtMDAwMC0wMDAwLTAwMDAtMDAwMDAwMDAwMDAwIiwicGVybWlzc2lvbnMiOm51bGwsImlzcyI6ImFwcGlvdHdlYmFwaSIsImF1ZCI6ImFwcGlvdHdlYmFwaSIsImV4cCI6MTU2Mzg5MDU5MiwibmJmIjoxNTU2MDI4MjAxLCJpYXQiOjE1NTYwMjgyMDEsIm5hbWUiOiJhc2RhZmRhc2RmYSIsInRva2VuVHlwZSI6ImFjY2Vzc1Rva2VuIiwidXNlcklkIjoiMDAwMDAwMDAtMDAwMC0wMDAwLTAwMDAtMDAwMDAwMDAwMDAwIn0=.KgokEolPeY4oBaCAC3FwArfNYJ7nk5wA4MsBM1xty3g='



#File2 = 'json1.json'
#DDM-626 : Simultaneously create two new ResourceTypes in a SmartObjectType
#goal_dir = os.path.join(os.getcwd(), "../../my_dir")

#DDM 282 


'''ExpectedJsonPath =  os.path.join(os.getcwd(), "\\Tests\\Validation Files\\Repository\\ExpectedJson\\ExpectedFile.json")
SmartObjectTypeID =  "3333"
file_name = os.path.join(os.getcwd(),  "\\Tests\\Validation Files\\Repository\\file.txt")      
Smartobjecfilepath =  'C:/Users/ESSMKUA/Documents/RobotProject/appiot-ci/robot-tests/Tests/Validation Files/Repository/demofile3.zip'  
zipfileextracttopath = os.path.join(os.getcwd(),  "\\Tests\\Validation Files\\Repository\\ActualJson")  
jsonfilepath1 =   os.path.join(os.getcwd(),  "\\Tests\\Validation Files\\Repository\\ActualJson\\SmartObjectTypes.json")    
jsonfilepath2 =  os.path.join(os.getcwd(),  "\\Tests\\Validation Files\\Repository\\ExpectedJson\\ExpectedFile.json") 
DeviceName = "DigitalInputDeviceType"
WriteValue = "10"
'''
ExpectedJsonPath =  '../robot-tests/Tests/Validation Files/Repository/ExpectedJson/ExpectedFile.json'
SmartObjectTypeID =  "3333"
file_name = '../robot-tests/Tests/Validation Files/Repository/file.txt'
Smartobjecfilepath = '../robot-tests/Tests/Validation Files/Repository/demofile3.zip'
zipfileextracttopath = '../robot-tests/Tests/Validation Files/Repository/ActualJson'
jsonfilepath1 = '../robot-tests/Tests/Validation Files/Repository/ActualJson/SmartObjectTypes.json'
jsonfilepath2 = '../robot-tests/Tests/Validation Files/Repository/ExpectedJson/ExpectedFile.json'


DeviceName = "DigitalInputDeviceType"
WriteValue = "10"
#DDM 283:

# DDM-561 : Validate error message when calling execute api on multi instance resource

