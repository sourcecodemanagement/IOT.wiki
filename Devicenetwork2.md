import os
import sys


APPIOT_URL = 'https://ddmiit-api.sensbysigma.com/'
API_KEY = 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJkbklkIjoiMDAwMDAwMDAtMDAwMC0wMDAwLTAwMDAtMDAwMDAwMDAwMDAwIiwicGVybWlzc2lvbnMiOm51bGwsImlzcyI6ImFwcGlvdHdlYmFwaSIsImF1ZCI6ImFwcGlvdHdlYmFwaSIsImV4cCI6MTU1OTY2MDM4NywibmJmIjoxNTUxNzExNjEyLCJpYXQiOjE1NTE3MTE2MTIsIm5hbWUiOiJEZW1vRE4wMiIsInRva2VuVHlwZSI6ImFjY2Vzc1Rva2VuIiwidXNlcklkIjoiMDAwMDAwMDAtMDAwMC0wMDAwLTAwMDAtMDAwMDAwMDAwMDAwIn0=.YNVjvrTNLxHf8FXBulAll50KtiBZvxRUqMHge2j7lO0='
DEVICE_NETWORK_ID = '2a1a6b25-9988-4009-b83c-8f11506dc247'


#DDM 283

ExpectedJsonPath =  '../robot-tests/Tests/Validation Files/Repository/ExpectedJson/ExpectedFile.json'
SmartObjectTypeID =  "3333"
file_name = '../robot-tests/Tests/Validation Files/Repository/file.txt'
Smartobjecfilepath = '../robot-tests/Tests/Validation Files/Repository/demofile3.zip'
zipfileextracttopath = '../robot-tests/Tests/Validation Files/Repository/ActualJson'
jsonfilepath1 = '../robot-tests/Tests/Validation Files/Repository/ActualJson/SmartObjectTypes.json'
jsonfilepath2 = '../robot-tests/Tests/Validation Files/Repository/ExpectedJson/ExpectedFile.json'
DeviceName = "DigitalInputDeviceType"
WriteValue = "10"