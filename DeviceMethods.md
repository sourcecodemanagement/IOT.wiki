import json
import os
import re
import ast
import requests
import zipfile
import itertools 
from robot.api import logger



class DeviceMethodsUpdated:
    def __init__(self, http_handler):
        self._http_handler = http_handler
    def CreateDeviceTypeRandom(self, Name, SmartObjectTypeId):
        self.Name= Name
        self.SmartObjectTypeId= SmartObjectTypeId
        body= {
                 "SmartObjectTypeInstanceIds": [
                    {
                         "SmartObjectTypeId": SmartObjectTypeId
                    }
                    ],
  
     
     
  
                  "Name": Name,
                  "DeviceStandard": "LWM2M",

                  "IsRequestDiscovery": "true"
                }
        jsonbody = json.dumps(body)
        response = self._http_handler.do_post('/api/v3/devicetypes', jsonbody)
        value = response[1]
        data= json.loads(value)
        print(data)
        #data1 = json.load(data)
        return data['Id']     
    def CreateRandomDeviceTemplate(self, DeviceTypeIdentifier, TemplateName):
        self.DeviceTypeIdentifier= DeviceTypeIdentifier
        self.TemplateName= TemplateName
        body= {
  
  
                    "DeviceTypeId": DeviceTypeIdentifier,
  
                    "Name": TemplateName,
  
                }
        jsonbody = json.dumps(body)
        response = self._http_handler.do_post('/api/v3/devicetemplates', jsonbody)
        value = response[1]
        data= json.loads(value)
        print(data)
        #data1 = json.load(data)
        return data['Id'] 
    
    def delete_device_usingID(self , device_type_id):
        response = self._http_handler.do_delete('/api/v3/devices/' +  device_type_id)
        
        value1 = response[0]
        value = str(value1)
        return  value
        
        
    def Delete_Multiple_Devices(self, jsonrequest):
        #self.DeviceTypeID1 = DeviceTypeID1
        #print(value)
        #self.DeviceTypeID2 = DeviceTypeID2
        #list = '["DeviceTypeID1","DeviceTypeID2"]'
        #print(list)
        #stringvalue="list"
        #print(stringvalue)
        ##print(body)
        ##print(jsonbody)
        
        response = self._http_handler.do_post('/api/v3/devices/multiple/delete',jsonrequest)
        
        value1 = response[0]
        value = str(value1)
        return  value
    def CreateMultiDeviceJson(self, List1, List2, DeviceIdentifier1, DeviceName1,  DeviceIdentifier2, DeviceName2):
      #(self, LocationId ,DataCollectorId,DeviceTypeId, DeviceTemplateId  ):
        self.DeviceIdentifier1=DeviceIdentifier1
        self.DeviceName1=DeviceName1
        self.DeviceIdentifier2=DeviceIdentifier2
        self.DeviceName2=DeviceName2
        self.rowhasvalues="True"
        
        x='true'
        a= [{"LocationId": List1[0],"DataCollectorId":List1[1],"DeviceTypeId":List1[2],"DeviceTemplateId":List1[3],"DeviceIdentifier":DeviceIdentifier1,"Name":DeviceName1,"rowhasvalues":x,"devicerow":1},{"LocationId": List1[0],"DataCollectorId":List2[1],"DeviceTypeId":List2[2],"DeviceTemplateId":List2[3],"DeviceIdentifier":DeviceIdentifier2,"Name":DeviceName2,"rowhasvalues":x,"devicerow":2}]
         
        
        #a= [{"LocationId":List1[0],"DataCollectorId":List1[1],"DeviceTypeId":List1[2],"DeviceTemplateId":List1[3],"DeviceIdentifier":List1[4],"Name":List1[5],"identity":"","preSharedKey":"","ICC ID":"","BootstrapServerName":"","positioningresource":"","y_latitude":"","x_longitude":"","rowhasvalues":"true","devicerow":2,"SettingCategories":[]},{"LocationId":List1[0],"DataCollectorId":List1[1],"DeviceTypeId":List1[2],"DeviceTemplateId":List1[3],"DeviceIdentifier":"asdf","Name":"asdf","identity":"","preSharedKey":"","ICC ID":"","BootstrapServerName":"","positioningresource":"","y_latitude":"","x_longitude":"","rowhasvalues":"true","devicerow":2,"SettingCategories":[]}]
        
        print(a)
        b = json.dumps(a) 
       
        
        c= b.replace('/','')
        d= c.replace(" ", "")
        print(d)
        return d
        
    def RegisterMulti(self,MultiDeviceRegisterJson):
        #MultiDeviceRegisterJson_1=   MultiDeviceRegisterJson.replace('/','')
        print( MultiDeviceRegisterJson)
        # value= MultiDeviceRegisterJson['DataCollectorId']
        #j = json.loads(MultiDeviceRegisterJson)
        #value= j['DataCollectorId']
        
        #jsonbody = json.loads(MultiDeviceRegisterJson)
        response= self._http_handler.do_post('/api/v3/devices/multiple', MultiDeviceRegisterJson) 
        return  response
    
    def GetDevicefromGateway(self, Gatewayid):
        print(Gatewayid)
        x='/api/v3/dataCollectors/' + Gatewayid + '/devices'
        print(x)
        response=self._http_handler.do_get(x)
        #returning response code
        value1 = response[0]
        value = str(value1)
        return value
    
    def GetMassregistrationTemplate(self): 
        response=self._http_handler.do_get('/api/v3/devices/getmassregistrationtemplate')
        return response

    def DeviceMassRegister(self, data_collector_id, location_id, device_type_id, device_template_id, device_identifier, Name):
        
        
        body = {
            "LocationId": location_id,
            "DataCollectorId": data_collector_id,
            "DeviceTypeId": device_type_id,
            "DeviceTemplateId": device_template_id,
            "DeviceIdentifier": device_identifier,
            "Name": Name,
            
            
        }
        resource_type_post_body = json.dumps(body)
        response = self._http_handler.do_post('/api/v3/devices', resource_type_post_body)
        value = response[1]
        data= json.loads(value)
        print(data)
        return data['Id']  
    
    def delete_device_type(self, device_type_id):
        #return self._http_handler.do_delete('/api/v3/devices/{id}'.format(device_type_id))
        response = self._http_handler.do_delete('/api/v3/devicetypes/' +  device_type_id)
        
        value1 = response[0]
        value = str(value1)
        return  value   
    
    def resource_collection(self, Name, LocationIds, DeviceTypeIds, SmartObjectTypeIds  ):
        self.LocationIds= LocationIds
        self.DeviceTypeIds= DeviceTypeIds
        self.SmartObjectTypeIds = SmartObjectTypeIds
        self.ResourceTypeIds = ResourceTypeIds
        x= {"Name":Name, "LocationIds":[LocationIds],"DeviceTypeIds":[DeviceTypeIds],"SmartObjectTypeIds":[SmartObjectTypeIds]}
        b = json.dumps(x) 
        c= b.replace('/','')
        d= c.replace(" ", "")
        response= self._http_handler.do_post('/api/v3/resourcecollections/', d) 
        value = response[1]
        data= json.loads(value)
        print(data)
        return data['Id'] 