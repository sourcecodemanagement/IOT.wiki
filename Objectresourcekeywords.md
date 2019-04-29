*** Settings ***
Library   Collections
Library   String

Resource  ../ResourceFiles/common.robot
Library   ObjectResource.SmartObjectType   ${HTTP_HANDLER}
Library   ObjectResource.Resource   ${HTTP_HANDLER}
Library   ObjectResource.ResourceType   ${HTTP_HANDLER}
Library   ObjectResource.SmartObjectTypeObsolete   ${HTTP_HANDLER}
Library   Location.Location    ${HTTP_HANDLER}
Resource   ../ResourceFiles/device_appiot_keywords.robot
Resource   ../ResourceFiles/http_response_codes.robot

*** Variables ***


*** Keywords ***

Create Object Type with Dedicated Resource
    [Arguments]  ${object_name}  ${object_type_id}  ${object_urn}  ${resource_data_type}  ${resource_name}  ${resource_type_id}  ${resource_access_type}  ${resource_reusable}
    @{tuple}=  Create Ipso Object Type with Dedicated Resource  ${object_name}  ${object_type_id}  ${object_urn}  ${resource_data_type}  ${resource_name}  ${resource_type_id}  ${resource_access_type}  ${resource_reusable}
    ${status_code}=  Set Variable  @{tuple}[0]
    Should Be Equal  ${status_code}  ${http_ok}
    ${result}=  Set Variable    @{tuple}[1]
    Log  ${result}
    [Return]  ${result.Id}  ${result.ResourceTypes[0].Id}

Import Object Type with Reusable and Dedicated Resource
    [Arguments]  ${file_name}
    @{tuple}=  Import Ipso Object Type from File  ${file_name}
    ${status_code}=  Set Variable  @{tuple}[0]
    Should Be Equal  ${status_code}  ${http_ok}
    ${result}=  Set Variable    @{tuple}[1]
    Log  ${result}
    # return object id and resource ids
    [Return]  ${result.Id}

Update Object Type with Dedicate Resource and Reusable Resource
    [Arguments]  ${object_id}  ${object_name}  ${object_type_id}  ${object_urn}
    ...    ${dedicated_resource_id}  ${dedicated_resource_data_type}  ${dedicated_resource_name}  ${dedicated_resource_type_id}  ${dedicated_resource_access_type}  ${dedicated_resource_reusable}
    ...    ${reusable_resource_id}  ${reusable_resource_data_type}  ${reusable_resource_name}  ${reusable_resource_type_id}  ${reusable_resource_access_type}  ${reusable_resource_reusable}
    @{tuple}=  Update Ipso Object Type with Dedicated Resource and Reusable Resource
    ...    ${object_id}  ${object_name}  ${object_type_id}  ${object_urn}
    ...    ${dedicated_resource_id}  ${dedicated_resource_data_type}  ${dedicated_resource_name}  ${dedicated_resource_type_id}  ${dedicated_resource_access_type}  ${dedicated_resource_reusable}
    ...    ${reusable_resource_id}  ${reusable_resource_data_type}  ${reusable_resource_name}  ${reusable_resource_type_id}  ${reusable_resource_access_type}  ${reusable_resource_reusable}
    ${status_code}=  Set Variable  @{tuple}[0]
    Should Be Equal  ${status_code}  ${http_ok}

Update Object Type with Dedicate Resource
    [Arguments]  ${object_id}  ${object_name}  ${object_type_id}  ${object_urn}
    ...    ${dedicated_resource_id}  ${dedicated_resource_data_type}  ${dedicated_resource_name}  ${dedicated_resource_type_id}  ${dedicated_resource_access_type}  ${dedicated_resource_reusable}
    @{tuple}=  Update Ipso Object Type with Dedicated Resource
    ...    ${object_id}  ${object_name}  ${object_type_id}  ${object_urn}
    ...    ${dedicated_resource_id}  ${dedicated_resource_data_type}  ${dedicated_resource_name}  ${dedicated_resource_type_id}  ${dedicated_resource_access_type}  ${dedicated_resource_reusable}
    ${status_code}=  Set Variable  @{tuple}[0]
    Should Be Equal  ${status_code}  ${http_ok}

Create Reusable Resource Type
    [Arguments]  ${resource_name}  ${resource_type_id}  ${resource_data_type}  ${resource_access_type}
    @{tuple}=  Create Resource Type   ${resource_name}  ${resource_data_type}  ${resource_type_id}  ${resource_access_type}
    ${status_code}=  Set Variable  @{tuple}[0]
    Should Be Equal  ${status_code}  ${http_created}
    ${result}=  Set Variable    @{tuple}[1]
    Log  ${result}
    [Return]  ${result.Id}
    
 
Create Resource Type_new
    [Arguments]  ${resource_name}  ${resource_type_id}  ${resource_data_type}  ${resource_access_type}   ${SmartObjectIdentifier}
    #${IsReusable}   Set Variable  'False'
    ${ResourceId}=  create_resource_type_with_smartobject   ${resource_name}  ${resource_data_type}  ${resource_type_id}  ${resource_access_type}   ${SmartObjectIdentifier}   
    
    Log   ${ResourceId}
    [Return]   ${ResourceId}

Create Resource Mutiple Instance_Reusable
    [Arguments]  ${resource_name}  ${resource_type_id}  ${resource_data_type}  ${resource_access_type}   ${SmartObjectIdentifier}    ${Isreusable}    ${MultipleInstance} 
    #${IsReusable}   Set Variable  'False'
    ${ResourceId}=  create_multipleinstance_resource_type_with_smartobject   ${resource_name}  ${resource_data_type}  ${resource_type_id}  ${resource_access_type}   ${SmartObjectIdentifier}    ${Isreusable}    ${MultipleInstance}
    
    
    [Return]   ${ResourceId}

Create Resource Mutiple Instance_NonReusable
    [Arguments]  ${resource_name}  ${resource_type_id}  ${resource_data_type}  ${resource_access_type}    ${Isreusable}    ${MultipleInstance} 
    #${IsReusable}   Set Variable  'False'
    ${ResourceId}=  create_multipleinstance_resource_type_without_smartobject   ${resource_name}  ${resource_data_type}  ${resource_type_id}  ${resource_access_type}   ${Isreusable}   ${MultipleInstance}
    
    
    [Return]   ${ResourceId}

      
Update Reusable Resource Type DataType
    [Arguments]  ${resource_id}  ${resource_name}  ${resource_type_id}  ${resource_data_type}  ${resource_access_type}
    @{tuple}=  Update Resource Type   ${resource_id}  ${resource_name}  ${resource_data_type}  ${resource_type_id}  ${resource_access_type}
    ${status_code}=  Set Variable  @{tuple}[0]
    Should Be Equal  ${status_code}  ${http_no_content}

Update Reusable Resource Type AccessType
    [Arguments]  ${resource_id}  ${resource_name}  ${resource_type_id}  ${resource_data_type}  ${resource_access_type}
    @{tuple}=  Update Resource Type   ${resource_id}  ${resource_name}  ${resource_data_type}  ${resource_type_id}  ${resource_access_type}
    ${status_code}=  Set Variable  @{tuple}[0]
    Should Be Equal  ${status_code}  ${http_no_content}

Delete ObjectType
    [Arguments]  ${objectHandle}
    @{tuple}=  Delete IPSO Object Type  ${objectHandle}
    ${status_code}=  Set Variable  @{tuple}[0]
    Should Be Equal  ${status_code}  ${http_no_content}

Delete Reusable ResourceType
    [Arguments]  ${resourceHandle}
    @{tuple}=  Delete Resource Type  ${resourceHandle}
    ${status_code}=  Set Variable  @{tuple}[0]
    Should Be Equal  ${status_code}  ${http_no_content}

Load Ipso Object File
    [Arguments]  ${file_name}
    @{tuple}=  Import Ipso Object Type From File  ${file_name}
    ${status_code}=  Set Variable  @{tuple}[0]
    Should Be Equal  ${status_code}  ${http_ok}

Get Smartobjects
    @{tuple}=  Get Smartobject Types
    ${status_code}=  Set Variable  @{tuple}[0]
    Should Be Equal  ${status_code}  ${http_ok}
    [Return]  @{tuple}[1]

Get SmartobjectsId From TypeId
    [Arguments]  ${type_id}
    @{tuple}=  Get Smartobject Type Id From Type    ${type_id}
    ${status_code}=  Set Variable  @{tuple}[0]
    Should Be Equal  ${status_code}  ${http_ok}
    ${result}=  Set Variable   @{tuple}[1]
    [Return]  ${result.Rows[0].Id}
    
Get SmartobjectsId From identifier
    [Arguments]  ${identifier}
    ${body}=  get_smartobject_from_identifier   ${identifier}
    [Return]   ${body}
Validating data present in response body
    [Arguments]  ${value}   ${value to be present}
    ${status}    Validating_data_in_tuple   ${value}   ${value to be present}
   
Delete SmartObject
    [Arguments]  ${smartobjectId}
    @{tuple}=  Delete Ipso Object Type  ${smartobjectId}
    ${status_code}=  Set Variable  @{tuple}[0]
    Should Be Equal  ${status_code}  ${http_no_content}
    
    
Delete Random SmartObject 
    [Arguments]  ${SmartObjectIdentifier}
    ${status}=   deletesmartobjectbyID   ${SmartObjectIdentifier}
    [Return]  ${status}


Delete SmartObjects
    [Arguments]  ${smartobject_list}
    :FOR  ${i}  IN  @{smartobject_list}
    \   ${Id}=   Set Variable  ${i.Id}
    \   Delete SmartObject  ${Id}

Delete all SmartObjects
    ${smartobjects}=  Get Smartobjects
    ${number_of_pages}  Set Variable  ${smartobjects.NbrOfPages}
    :FOR  ${i}  IN RANGE  ${number_of_pages}
    \   Delete SmartObjects  ${smartobjects.Rows}
    \   ${smartobjects}=  Get Smartobjects

Get Resources
    @{tuple}=  Get Resource Types
    ${status_code}=  Set Variable  @{tuple}[0]
    Should Be Equal  ${status_code}  ${http_ok}
    [Return]  @{tuple}[1]

Delete Resources
    [Arguments]  ${resourceobject_list}
    :FOR  ${i}  IN  @{resourceobject_list}
    \   ${Id}=   Set Variable  ${i.Id}
    \   @{tuple}=  Delete Reusable ResourceType  ${Id}

Delete all Resources
    ${resourceobjects}=  Get Resources
    ${number_of_pages}  Set Variable  ${resourceobjects.NbrOfPages}
    :FOR  ${i}  IN RANGE  ${number_of_pages}
    \   Delete Resources  ${resourceobjects.Rows}
    \   ${resourceobjects}=  Get Resources

Get Resource Id From Resource Type Id
     [Arguments]  ${resource_type_id}
     @{tuple}=  Get Resource Id Given Resource Type Id  ${resource_type_id}
     ${status_code}=  Set Variable  @{tuple}[0]
     log  ${status_code}
     Should Be Equal  ${status_code}  ${http_ok}
     ${result}=  Set Variable   @{tuple}[1]
     [Return]  ${result.Rows[0].Id}
     
     
#Change Santhosh  
Registering ResourceType with SmartObject_Put Method
    [Arguments]     ${ResourceTypeCreationID1}    ${ResourceTypeCreationID2}    ${SmartObjectIdentifier}
    ${Status}=  ResourceTaggingwithSmartObject   ${ResourceTypeCreationID1}    ${ResourceTypeCreationID2}    ${SmartObjectIdentifier}
    [Return]   ${Status}
       
Export IPSO Object Type
   [Arguments]    ${SmartObjectTypeID}   ${file_name}  ${SmartObjectzipfilepath}
   ${ee}    export object type from id    ${SmartObjectTypeID}  ${file_name}  ${SmartObjectzipfilepath}
delete_smartobjectyp byspecificId
   [Arguments]    ${SmartObjectTypeID}   ${file_name}  ${SmartObjectzipfilepath}
   ${Deleting}   deletesmartobjectypebyspecificId  ${SmartObjectTypeID}   ${file_name}  ${SmartObjectzipfilepath} 
extractingzip
   [Arguments]    ${zipfileextracttopath}   ${SmartObjectzipfilepath}   
   ${extract}   extracting_zipfile    ${zipfileextracttopath}   ${SmartObjectzipfilepath} 
comparingjson
   [Arguments]     ${jsonfilepath1}   ${jsonfilepath2}
   ${jsoncompare}  json_compare   ${jsonfilepath1}  ${jsonfilepath2}  
   
CreateRandomSmartObjectType
    ${TypeId}  Generate Random String  4  [NUMBERS]
    ${Name}   Generate Random String  4   [LOWER]
    ${ObjectUrn}   Generate Random String   4   [LOWER]
    ${SmartObjectTypeCreation}   CreateSmartObjectType   ${TypeId}  ${Name}   ${ObjectUrn}
    [Return]  ${SmartObjectTypeCreation}
    
CreateSmartObjectType
    [Arguments]     ${TypeId}   ${Name}  ${ObjectUrn}
    ${CreateSmart}  CreateSmartObject   ${TypeId}   ${Name}  ${ObjectUrn}
    [Return]  ${CreateSmart}

    
CreatingLocation
    ${Name}  Generate Random String  4   [LOWER]
    ${Locationid}  create_location   ${Name}
    [Return]  ${Locationid} 

    
Delete Location ID
    [Arguments]   ${Locationid}
    ${status}=   delete_location   ${Locationid}
    [Return]  ${status}

CreateResourceCollection
    [Arguments]    ${Name}   ${Locationid}   ${DeviceTypeIdentifier}    ${SmartObjectIdentifier}
    ${status}=   resource_collection   ${Name}   ${Locationid}   ${DeviceTypeIdentifier}    ${SmartObjectIdentifier}
    [Return]  ${status}    
Positive Log
    Log   "Status is pass. Working Fine"