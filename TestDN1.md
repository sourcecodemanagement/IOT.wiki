*** Settings ***
#Resource          ../ResourceFiles/endToEnd_keywords.robot    #Test Teardown    Perform teardown actions
Resource          ../ResourceFiles/sample1.robot

Library           SSHLibrary
Library           HttpLibrary.HTTP
Library           HttpLibrary
Library           RequestsLibrary
Library           SeleniumLibrary
Resource   ../ResourceFiles/ddm_bootstrap_server_keywords.robot
Resource   ../ResourceFiles/leshan_client_keywords.robot
Resource   ../ResourceFiles/anjay_client_keywords.robot
Resource   ../ResourceFiles/gateway_leshan_api_keywords.robot
Resource   ../ResourceFiles/device_type_and_templates_appiot_keywords.robot
Resource   ../ResourceFiles/device_appiot_keywords.robot
Resource   ../ResourceFiles/gateway_appiot_keywords.robot
Resource   ../ResourceFiles/object_resource_keywords.robot
#Library   ResourceInstanceTestData
Library   BootstrapServerRequestFactory
Library   AppIoTObjectFactory  ${HTTP_HANDLER}
#Library   device.Device  ${HTTP_HANDLER}
Library   AppIoTObjectFactory    ${HTTP_HANDLER}
#Variables   ../Variables/ResourceInstanceTestData.py
#
*** Variable ***
#${DeviceName}   ${DeviceName1}
#*** Variable ***
${ep_base_name}    %{USERNAME}




*** Test Cases ***

DDM-561 : Validate error message calling write api call on multi instance resource
   #Setting values in for put and post method.
   #Test Data Setup:
   #Reusable Multiple Instance Resource Creation
    ${SmartObjectIdentifier}=   CreateRandomSmartObjectType
    ${resource_name_1}  Generate Random String  4  [LOWER] 
    ${resource_type_id_1}  Generate Random String  4  [NUMBERS]
   
    ${resource_data_type}  Set variable  String
    ${resource_access_type}  Set variable  Write
    ${Isreusable}  Set variable  false
    ${MultipleInstance}   Set variable  true
    #Method for Multi Instance Resource Type
    ${ResourceTypeCreationID1}=  Create Resource Mutiple Instance_Reusable  ${resource_name_1}  ${resource_type_id_1}  ${resource_data_type}  ${resource_access_type}  ${SmartObjectIdentifier}    ${Isreusable}    ${MultipleInstance} 
    #Non Reusable Multiple Instance Resource Creation
    
    ${resource_name_2}  Generate Random String  4  [LOWER] 
    ${resource_type_id_2}  Generate Random String  4  [NUMBERS]
   
    ${resource_data_type2}  Set variable  String
    ${resource_access_type2}  Set variable  Write
    ${Isreusable}  Set variable  true
    ${MultipleInstance}   Set variable  true
    #Method for Multi Instance Resource Type
    ${ResourceTypeCreationID2}=  Create Resource Mutiple Instance_NonReusable  ${resource_name_2}  ${resource_type_id_2}  ${resource_data_type2}  ${resource_access_type2}  ${Isreusable}    ${MultipleInstance} 
    #Write using Post
    ${value}    Set variable    10
    ${status}=    Write Resource_post   ${ResourceTypeCreationID1}    ${value}
   
   log  ${DeviceName} 
   ${devicetypeid}  Set variable  ${DeviceName}
   ${write_value}=  Set variable  ${WriteValue} 
   #Put Write Value  reusable resource
   log  ${devicetypeid}
   ${device}=  get_device  ${devicetypeid}   
   Write Resource_put  ${device}  ${3200}  ${5750}  ${write_value}
   Post value   reusable resource 
   ${device}=  get_device  ${devicetypeid}   
   Write Resource_post  ${device}  ${1122}  ${5750}  ${write_value}
   ${device}=  get_device  ${devicetypeid}   
   Write Resource_put  ${device}  ${3200}  ${5750}  ${write_value}



DDM-282 : Export SmartObjectType with multiple instances of ResourceType
   

   
    ${importing}    SmartObjectFileImport   ${Smartobjecfilepath}  
    #Exporting specfic smartobject
    ${ee}  Export IPSO Object Type    ${SmartObjectTypeID}   ${file_name}   ${Smartobjecfilepath}
    
    extractingzip  ${zipfileextracttopath}    ${Smartobjecfilepath}
    #comparing two json one expected another actual files to verify that resource instance and other values are as expected.:
    comparingjson  ${jsonfilepath1}   ${jsonfilepath2}
    
    
   
DDM-283 : Import an exported SmartObjectType with multiple Resource Type Instances_Validation in DeviceNetwork 1
    
    ${ee}  Export IPSO Object Type    ${SmartObjectTypeID}  ${file_name}  ${Smartobjecfilepath}
    #${Path}   Set Variable  'C:/Repository/demofile3.zip'
    ${importing}  SmartObjectFileImport  ${Smartobjecfilepath} 
    ${ee}  Export IPSO Object Type    ${SmartObjectTypeID}  ${file_name}  ${Smartobjecfilepath} 
    #Run Keyword if  '${ee}'=='${importing}'  PositiveLog
    #deleting the same smartobject
    ${deleting}  delete_smartobjectyp byspecificId  ${SmartObjectTypeID}  ${file_name}  ${Smartobjecfilepath}
    #Runs with device network on sample2 file. 
    #Checking whether smartobject is deleted by trying to export the same object it should pass if error message comes.
    # Negative run shows there is no duplicate
    ${Status}=  Run Keyword And Return Status   Export IPSO Object Type    ${SmartObjectTypeID}  ${file_name}  ${Smartobjecfilepath}
    Run Keyword if  '${Status}'=='False'  object_resource_keywords.Positive Log
    #Importing again:
    ${importing}  SmartObjectFileImport  ${Smartobjecfilepath}
    #Validating whether the content is properly imported by exporting the same and json compare:
    ${ee}  Export IPSO Object Type    ${SmartObjectTypeID}  ${file_name}  ${Smartobjecfilepath}
    extractingzip  ${zipfileextracttopath}   ${Smartobjecfilepath}
    #comparing two json one expected another actual files to verify that resource instance and other values are as expected.:
    comparingjson  ${jsonfilepath1}   ${jsonfilepath2}

DDM-351 and DDM 217 : Device : Mass Register Upload 
    #Mass Registering Two Devices
    
    ${MultiDeviceRegisterJson}  ${Gatewayid}  ${Gatewayid1}  ${DeviceIdentifier}   ${DeviceIdentifier1}   ${Locationid}   ${DeviceTypeIdentifier}    ${DeviceTypeIdentifier1}  ${GatewayTypeIdentifier}   ${GatewayTypeIdentifier1}   ${SmartObjectIdentifier}    Mass Register Data SetUp  
    log  ${MultiDeviceRegisterJson}
    log  ${Gatewayid}
    
    log  ${DeviceIdentifier} 
    log  ${DeviceIdentifier1} 
    ${RegisterMultiDevices}   RegisterMultiDevices   ${MultiDeviceRegisterJson}
    log  ${RegisterMultiDevices}
    
   
    #Verifying Devices are registered under the DataCollector
    ${DevicesRegisteredVerification1}=   GetDevicesinGateway   ${Gatewayid}        
    ${DevicesRegisteredVerification2}=   GetDevicesinGateway   ${Gatewayid1}
    Should Be Equal   ${DevicesRegisteredVerification1}    200
    Should Be Equal   ${DevicesRegisteredVerification2}    200
    
    #Data clean up
    ${status}   Delete Gateway   ${Gatewayid}
    ${status}   Delete Gateway   ${Gatewayid1}
    ${status}   Delete Location ID  ${Locationid}
    ${status}   Delete Gatewaytype   ${GatewayTypeIdentifier}
    ${status}   Delete Gatewaytype   ${GatewayTypeIdentifier1}
    ${status}   Delete_DeviceTypeid   ${DeviceTypeIdentifier}
    ${status}   Delete_DeviceTypeid   ${DeviceTypeIdentifier1}
    ${status}   Delete Random SmartObject    ${SmartObjectIdentifier}
#DDM-352 : Device : Mass Register Get Template
DDM-216 : Device - Delete multiple devices using checkbox - Version 1
    #Deleting Multiple atleast two Devices in a api multiple delete devices
    ${DeviceId1}=   Device Creation   
    ${DeviceId2}=   Device Creation 
    ${Deleting Multiple Devices}=  Delete Multi Devices   ${DeviceId1}   ${DeviceId2}
    #Validating Devices are deleted
    Should Be Equal   ${Deleting Multiple Devices}   200
    
DDM-206 : Device : Delete a Device from a Location - Version 1
    
    
    ${Locationid}  CreatingLocation
    log  ${Locationid} 
     
    ${SmartObjectIdentifier}=   CreateRandomSmartObjectType
    log  ${SmartObjectIdentifier}
    #Creating DeviceType with User input
    ${DeviceTypeIdentifier}=   CreateRandomDeviceType   ${SmartObjectIdentifier} 
    log  ${DeviceTypeIdentifier}
    #Creating DeviceTemplate for same DeviceType
    ${DeviceTemplateIdentifier}=  CreateDeviceTemplate  ${DeviceTypeIdentifier}
    log  ${DeviceTemplateIdentifier} 
    
    #Creating Gateway type using existing methods
    ${TagsIdentifier}=   CreateTags
    log   ${TagsIdentifier} 
    ${GatewayTypeIdentifier}=  CreateGatewayTypes    ${DeviceTypeIdentifier}
    log  ${GatewayTypeIdentifier}
    
    #CreateGAtewayTemplate
    ${DataCollectorTemplateId}=  CreateGatewayTemplate  ${GatewayTypeIdentifier}   ${TagsIdentifier}
    log  ${DataCollectorTemplateId}
   
    ${Gatewayid}   CreatingGateway  ${Locationid}  ${DataCollectorTemplateId}  ${GatewayTypeIdentifier}
    log  ${Gatewayid}
    #MassRegistration Json Setup For Two Devices  ${SmartObjectIdentifier}  ${DeviceTypeIdentifier}   ${DeviceTemplateIdentifier}   ${GatewayTypeIdentifier}
    #${DeviceIdentifier}  Generate Random String  4   [LOWER]
    ${DeviceName}  Generate Random String  4   [LOWER]
    ${DeviceIdentifier}   Set Variable   ${DeviceName}
    ${Device}=  Register Devices   ${Gatewayid}  ${Locationid}   ${DeviceTypeIdentifier}   ${DeviceTemplateIdentifier}  ${DeviceName}   ${DeviceIdentifier}
    log  ${Device}
   
    
    #${status}   AppIot DeleteDevice Template ID   ${DeviceTemplateIdentifier} 
    
    ${Deleting}=  Delete Device by ID   ${Device}
    #Verifying the deleting Status
    Should Be Equal   ${Deleting}   204
    
    
    
    #Clean Up Code:
    ${status}   Delete Gateway   ${Gatewayid}
    ${status}   Delete Location ID  ${Locationid}
    ${status}   Delete Gatewaytype   ${GatewayTypeIdentifier}
    ${status}   Delete_DeviceTypeid   ${DeviceTypeIdentifier}
    ${status}   Delete Random SmartObject    ${SmartObjectIdentifier}
    
    
  