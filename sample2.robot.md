*** Settings ***
Resource  ../ResourceFiles/common.robot
Resource  ../ResourceFiles/http_response_codes.robot
Library   device.DeviceType   ${HTTP_HANDLER} 
Library   ObjectResource.SmartObjectType  ${HTTP_HANDLER}  

*** Variables ***


*** Keywords ***

delete_device_keyword
    [Arguments]  ${a}
    ${x}=  get_device_type_id_for_type_name  ${a}
    
SmartObjectFileImport
    [Arguments]    ${Smartobjecfilepath}
    # ${x}     Set Variable    ${CURDIR}\\Validation Files\\Repository\\demofile3.zip
    ${File}     Convert To String     ${Smartobjecfilepath}
    #log   ${File}
    
    ${smart}=  import_ipso_object_type_from_file    ${File}
    
PositiveLog
    log  pass