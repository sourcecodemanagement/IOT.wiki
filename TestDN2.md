*** Settings ***
#Resource          ../ResourceFiles/endToEnd_keywords.robot    #Test Teardown    Perform teardown actions
Resource          ../ResourceFiles/sample1.robot

Library           SSHLibrary
Library           HttpLibrary.HTTP
Library           HttpLibrary
Library           RequestsLibrary
Resource  ../ResourceFiles/ddm_bootstrap_server_keywords.robot
Resource  ../ResourceFiles/leshan_client_keywords.robot
Resource  ../ResourceFiles/anjay_client_keywords.robot
Resource  ../ResourceFiles/gateway_leshan_api_keywords.robot
Resource  ../ResourceFiles/device_appiot_keywords.robot
Resource  ../ResourceFiles/gateway_appiot_keywords.robot
Resource  ../ResourceFiles/object_resource_keywords.robot
#Library   ResourceInstanceTestData
Library   BootstrapServerRequestFactory
Library   AppIoTObjectFactory  ${HTTP_HANDLER}
#Library   device.Device  ${HTTP_HANDLER}
Library   AppIoTObjectFactory    ${HTTP_HANDLER}
Variables   ../Variables/ResourceInstanceTestData.py
#
*** Variable ***
#${DeviceName}   ${DeviceName1}
#*** Variable ***
${ep_base_name}    %{USERNAME}





*** Test Cases ***


DDM-783 : Location Transformer: create - Version 1
    
    #Creating Location and Fetching ID:
    ${Name}  Generate Random String  5  [LOWER]
    ${Locationid}    CreatingLocation
    ${SmartObjectIdentifier}=   CreateRandomSmartObjectType
    
    #Creating DeviceType with User input
    ${DeviceTypeIdentifier}=   CreateRandomDeviceType   ${SmartObjectIdentifier} 
    #Creating Resource Collection
    ${ResourceCollectionid}     CreateResourceCollection    ${Name}   ${Locationid}   ${DeviceTypeIdentifier}    ${SmartObjectIdentifier}
    #Creating Transformer Device
    

DDM-626 : Simultaneously create two new ResourceTypes in a SmartObjectType
    
    #Creating Resource type 1:
    ${SmartObjectIdentifier}=   CreateRandomSmartObjectType
    ${resource_name_1}  Generate Random String  4  [LOWER] 
    ${resource_type_id_1}  Generate Random String  4  [NUMBERS]
   
    ${resource_data_type}  Set variable  String
    ${resource_access_type}  Set variable  Read
    ${ResourceTypeCreationID1}=  Create Resource Type_new   ${resource_name_1}  ${resource_type_id_1}  ${resource_data_type}  ${resource_access_type}  ${SmartObjectIdentifier} 
    
    #Creating Resource type 2:        
    ${resource_name_2}  Generate Random String  4  [LOWER] 
    ${resource_type_id_2}  Generate Random String  4  [NUMBERS]
   
    ${resource_access_type}  Set variable  Read
    ${ResourceTypeCreationID2}=  Create Resource Type_new   ${resource_name_2}  ${resource_type_id_2}  ${resource_data_type}  ${resource_access_type}   ${SmartObjectIdentifier}
    
    #verifying both Resource Types above are created
    log  ${resource_type_id_1}
    log  ${resource_type_id_2}
    
     
    # Registering two resource Type to SmartObject
    ${Status}=   Registering ResourceType with SmartObject_Put Method   ${ResourceTypeCreationID1}   ${ResourceTypeCreationID2}   ${SmartObjectIdentifier}
    #Checking whether ResourceType is registered with a positive response
    Run Keyword If    '${Status}'=='204'   object_resource_keywords.Positive Log   
    #Verifying SmartObject is saved:  
    ${Value}=  Get SmartobjectsId From identifier  ${SmartObjectIdentifier}
    log  ${Value}
    ${Value}    Convert To String   ${Value}
    # Validating data present in response body  ${Value}    Name=u'${resource_name_2}'
    ${Check1}   Get Regexp Matches  ${Value}   ${resource_name_1}
    Should Contain   ${Check1}   ${resource_name_1}  
    
    
    ${Check2}   Get Regexp Matches  ${Value}   ${resource_name_2}
    Should Contain   ${Check2}   ${resource_name_2} 
    # Data Clean up
    ${status}   Delete Random SmartObject    ${SmartObjectIdentifier}
    
   


DDM-283 : Import an exported SmartObjectType with multiple Resource Type Instances
  
    #Validating in second Device Network
    ${ee}  Export IPSO Object Type    ${SmartObjectTypeID}  ${file_name}  ${Smartobjecfilepath}
    extractingzip  ${zipfileextracttopath}   ${Smartobjecfilepath}
    
    comparingjson  ${jsonfilepath1}   ${jsonfilepath2}
    
DDM-743 : Device Type : Delete - Version 1
    ${Locationid}  CreatingLocation
    log  ${Locationid} 
     
    ${SmartObjectIdentifier}=   CreateRandomSmartObjectType
    log  ${SmartObjectIdentifier}
    #Creating DeviceType with User input
    ${DeviceTypeIdentifier}=   CreateRandomDeviceType   ${SmartObjectIdentifier} 
    log  ${DeviceTypeIdentifier}
    ${status}   Delete_DeviceTypeid   ${DeviceTypeIdentifier}
    #Validating whether the Device Type is deleted
    Should Be Equal   ${status}   204
    # Data Clean Up
    ${status}   Delete Random SmartObject    ${SmartObjectIdentifier}
    ${status}   Delete Location ID  ${Locationid}
    
    
DDM-746 : Gateway Template : Create - Version 1
    
    ${Locationid}  CreatingLocation
    log  ${Locationid} 
    ${SmartObjectIdentifier}=   CreateRandomSmartObjectType
    log  ${SmartObjectIdentifier}
    #Creating DeviceType with User input
    ${DeviceTypeIdentifier}=   CreateRandomDeviceType   ${SmartObjectIdentifier} 
    log  ${DeviceTypeIdentifier}
    ${TagsIdentifier}=   CreateTags
    log   ${TagsIdentifier} 
    ${GatewayTypeIdentifier}=  CreateGatewayTypes    ${DeviceTypeIdentifier}
    log  ${GatewayTypeIdentifier}
    
    ${DataCollectorTemplateId}=  CreateGatewayTemplate  ${GatewayTypeIdentifier}   ${TagsIdentifier}
    log  ${DataCollectorTemplateId}
    
    #Data Clean Up
    
    ${status}   Delete_DeviceTypeid   ${DeviceTypeIdentifier}
    ${status}   Delete Random SmartObject    ${SmartObjectIdentifier}
    ${status}   Delete Gatewaytype   ${GatewayTypeIdentifier}
    ${status}   Delete Location ID  ${Locationid}
    