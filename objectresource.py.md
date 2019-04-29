import json
import os
import re
import ast
import requests
import zipfile
import itertools 
from robot.api import logger

class ResourceType:
    def __init__(self, http_handler):
        self._http_handler = http_handler

    def create_resource_type(self, name, dataType, typeId, accessType):
        body = {
            "ResourceDataType": dataType,
            "Name": name,
            "TypeId": typeId,
            "AccessType": accessType,
            "IsReusable": True
        }
        resource_type_post_body = json.dumps(body)
        response = self._http_handler.do_post('/api/v3/resourcetypes', resource_type_post_body)
        return response
    
    def create_resource_type_with_smartobject(self, name, dataType, typeId, accessType, SmartObjectTypeId):
        body = {
            "SmartObjectTypeId" : SmartObjectTypeId,
            "ResourceDataType": dataType,
            "Name": name,
            "TypeId": typeId,
            "AccessType": accessType,
            "IsReusable": False
        }
        resource_type_post_body = json.dumps(body)
        response = self._http_handler.do_post('/api/v3/resourcetypes', resource_type_post_body)
        value = response[1]
        data= json.loads(value)
        print(data)
        return data['Id'] 
    
    def create_multipleinstance_resource_type_with_smartobject(self, name, dataType, typeId, accessType, SmartObjectTypeId, Isreusable, MultipleInstance):
        body = {
            "SmartObjectTypeId" : SmartObjectTypeId,
            "ResourceDataType": dataType,
            "Name": name,
            "TypeId": typeId,
            "AccessType": accessType,
            "IsReusable": Isreusable,
            "MultipleInstances": MultipleInstance
        }
        resource_type_post_body = json.dumps(body)
        response = self._http_handler.do_post('/api/v3/resourcetypes', resource_type_post_body)
        value = response[1]
        data= json.loads(value)
        print(data)
        return data['Id']
    
    
    def create_multipleinstance_resource_type_without_smartobject(self, name, dataType, typeId, accessType, Isreusable, MultipleInstance):
        body = {
            
            "ResourceDataType": dataType,
            "Name": name,
            "TypeId": typeId,
            "AccessType": accessType,
            "IsReusable": Isreusable,
            "MultipleInstances": MultipleInstance
        }
        resource_type_post_body = json.dumps(body)
        response = self._http_handler.do_post('/api/v3/resourcetypes', resource_type_post_body)
        value = response[1]
        data= json.loads(value)
        print(data)
        return data['Id']
    
    def ResourceTaggingwithSmartObject(self, ResourceTypeCreationID1, ResourceTypeCreationID2,  SmartObjectIdentifier):   
        self.ResourceTypeCreationID1=ResourceTypeCreationID1
        self.ResourceTypeCreationID2=ResourceTypeCreationID2
        self.SmartObjectIdentifier=SmartObjectIdentifier
        body = {
                "CreatedResourceTypeInstances": [
               {
      
                "ResourceTypeId": ResourceTypeCreationID1,
                "SmartObjectTypeId": SmartObjectIdentifier,
      
                },
                
                
                {
      
                "ResourceTypeId": ResourceTypeCreationID2,
                "SmartObjectTypeId": SmartObjectIdentifier,
      
                }
                ]
        }
        
        resource_type_put_body = json.dumps(body)
        response = self._http_handler.do_put('/api/v3/smartobjecttypes/' +SmartObjectIdentifier +"/resourcetypeinstances",resource_type_put_body)
        print(response[0])
        value = response[0]
        #data= json.loads(value)
        #print(data)
        #data1 = json.load(data)
        return value

        
    def update_resource_type(self, resource_id, name, data_type, type_id, access_type):
        body = {
            "Id": resource_id,
            "ResourceDataType": data_type,
            "Name": name,
            "TypeId": type_id,
            "AccessType": access_type,
            "IsReusable": True
        }
        resource_type_put_body = json.dumps(body)
        response = self._http_handler.do_put('/api/v3/resourcetypes/{}'.format(resource_id), resource_type_put_body)
        return response

    def get_resource_type_id_given_typeid(self, typeid):
        response = self._http_handler.do_get('/api/v3/resourcetypes?filter[0].Key=typeid&filter[0].Value={}'.format(typeid))
        return response[1].Rows[0].Id

    def get_resource_types(self):
        response = self._http_handler.do_get('/api/v3/resourcetypes')
        return response

    def delete_resource_type(self, resource_type_handle):
        response = self._http_handler.do_delete('/api/v3/resourcetypes/{}'.format(resource_type_handle))
        return response

    def get_smartobject_type_id_from_type(self, type_id):
        response = self._http_handler.do_get('/api/v3/smartobjecttypes?filter[0].Key=typeid&filter[0].Value=' + type_id)
        return response
    def Write_resource_value(self, ResourceTypeCreationID1,  value):
        x='/api/v3/resources/' + ResourceTypeCreationID1 + '/write/' + value
        response = self._http_handler.do_postwithoutbody(x)
        value1 = response[0]
        value = str(value1)
        return  value 
        
class Resource:
    def __init__(self, http_handler):
        self._http_handler = http_handler

    def get_resource_id_given_resource_type_id(self, resource_type_id):
        response = self._http_handler.do_get('/api/v3/resources?filter[0].Key=resourcetypeid&filter[0].Value={}'.format(resource_type_id))
        return response


class ResourceAttribute:
    def __init__(self, http_handler):
        self._http_handler = http_handler

    def write_resource_attribute(self, smart_object_template_id, parameter_name, name, value):
        body = [{
            "ParameterName": parameter_name,
            "Name": name,
            "Value": value
        }]
        return self._http_handler.do_put('/api/v3/smartobjecttemplates/{}/resourceattributes'.format(smart_object_template_id), json.dumps(body))


class SmartObjectTypeObsolete:
    def __init__(self, http_handler):
        self._http_handler = http_handler

    def create_ipso_object_type(self, objName, urn, objTypeId, resHandle):
        body = {
            "Name": objName,
            "ObjectUrn": urn,
            "TypeId": objTypeId,
            "ResourceTypes": [{"Id": resHandle}],
            "MultipleInstances": True,
            "Description": "Testing custom ipso object"
        }
        ipso_object_type_post_body = json.dumps(body)
        response = self._http_handler.do_post('/api/v3/smartobjecttypes/obsolete', ipso_object_type_post_body)
        return response

    def create_ipso_object_type_with_dedicated_resource(self, object_name, object_type_id, object_urn, resource_data_type, resource_name, resource_type_id, resource_access_type, resource_reusable):
        body = {
            "Name": object_name,
            "ObjectUrn": object_urn,
            "TypeId": object_type_id,
            "MultipleInstances": True,
            "Description": "null",
            "ResourceTypes": [{"ResourceDataType": resource_data_type, "Name": resource_name, "TypeId": resource_type_id, "AccessType": resource_access_type, "IsReusable": False}]
        }
        ipso_object_type_post_body = json.dumps(body)
        response = self._http_handler.do_post('/api/v3/smartobjecttypes/obsolete', ipso_object_type_post_body)
        return response

    def update_ipso_object_type_with_dedicated_resource_and_reusable_resource(self, object_id, object_name, object_type_id, object_urn,
                                        dedicated_resource_id, dedicated_resource_data_type, dedicated_resource_name, dedicated_resource_type_id, dedicated_resource_access_type, dedicated_resource_reusable,
                                        reusable_resource_id, reusable_resource_data_type, reusable_resource_name, reusable_resource_type_id, reusable_resource_access_type, reusable_resource_reusable):
        body = {
            "Id": object_id,
            "Name": object_name,
            "ObjectUrn": object_urn,
            "TypeId": object_type_id,
            "MultipleInstances": False,
            "Description": "null",
            "ResourceTypes": [{"Id": reusable_resource_id, "ResourceDataType": reusable_resource_data_type, "Name": reusable_resource_name, "TypeId": reusable_resource_type_id, "AccessType": reusable_resource_access_type, "IsReusable": True},
                              {"Id": dedicated_resource_id, "ResourceDataType": dedicated_resource_data_type, "Name": dedicated_resource_name, "TypeId": dedicated_resource_type_id, "AccessType": dedicated_resource_access_type, "IsReusable": False}]
        }
        ipso_object_type_post_body = json.dumps(body)
        response = self._http_handler.do_put('/api/v3/smartobjecttypes/obsolete/{}'.format(object_id), ipso_object_type_post_body)
        return response

    def update_ipso_object_type_with_dedicated_resource(self, object_id, object_name, object_type_id, object_urn,
                                        dedicated_resource_id, dedicated_resource_data_type, dedicated_resource_name, dedicated_resource_type_id, dedicated_resource_access_type, dedicated_resource_reusable):
        body = {
            "Id": object_id,
            "Name": object_name,
            "ObjectUrn": object_urn,
            "TypeId": object_type_id,
            "MultipleInstances": False,
            "Description": "null",
            "ResourceTypes": [{"Id": dedicated_resource_id, "ResourceDataType": dedicated_resource_data_type, "Name": dedicated_resource_name, "TypeId": dedicated_resource_type_id, "AccessType": dedicated_resource_access_type, "IsReusable": False}]
        }
        ipso_object_type_post_body = json.dumps(body)
        response = self._http_handler.do_put('/api/v3/smartobjecttypes/obsolete/{}'.format(object_id), ipso_object_type_post_body)
        return response

#Change Santhosh 
class SmartObjectType:
    def __init__(self, http_handler):
        self._http_handler = http_handler
        logger.debug("Importing library SmartObjectType")

    def delete_ipso_object_type(self, objHandle):
        response = self._http_handler.do_delete('/api/v3/smartobjecttypes/{}'.format(objHandle))
        return response
    
    def deletesmartobjectbyID(self, smartObjID):
        response = self._http_handler.do_delete('/api/v3/smartobjecttypes/'+ smartObjID)
        return response
    
    def import_ipso_object_type_from_file(self, fileName):
        print(os.getcwd())
        response = self._http_handler.do_post_upload_file('/api/v3/smartobjecttypes/import', fileName)
        return response
    
    #Change Santhosh
    def CreateSmartObject(self, TypeId, Name, ObjectUrn):
        body = {
            "Name": Name,
            "ObjectUrn": ObjectUrn,
            "TypeId": TypeId
            }
        
        jsonbody = json.dumps(body)
        response = self._http_handler.do_post('/api/v3/smartobjecttypes', jsonbody)
        print(response[1])
        value = response[1]
        data= json.loads(value)
        print(data)
        #data1 = json.load(data)
        return data['Id']
        #dictionary = {} 
        #print (Convert(value, dictionary)) 
    
    
   
    
    
    def get_smartobject_type_id_from_type(self, type_id):
        response = self._http_handler.do_get('/api/v3/smartobjecttypes?filter[0].Key=typeid&filter[0].Value=' + type_id)
        return response
    def get_smartobject_from_identifier(self,smartobjid):
        response = self._http_handler.do_get('/api/v3/smartobjecttypes/'  +smartobjid)
        value = response[1]
        return  value
    
    def Validating_data_in_tuple(self,value, valuerequired): 
        print(value)
        print(valuerequired)  
        if valuerequired in  value: 
          print(valuerequired)
          
    
    def export_object_type_from_id(self, id, pathtoexport, exportedzipfilepath):
           type_id = self.get_smartobject_type_id_from_type(id)
           print type_id
           fname =  pathtoexport
           with open(fname, 'w') as f:
               f.write(str(type_id))
           #with open ("C:/Repository/file.txt", "r") as myfile:
               #data=myfile.readlines() 
           #print '"{}"'.format(data)
           import re
           string = open(pathtoexport).read()
           new_str = re.sub('[^a-zA-Z0-9\n\.]', ' ', string)
           open(pathtoexport, 'w').write(new_str)
           #new_str.close 
           #inFile = open("C:/Repository/file.txt")
           #outFile = open("C:/Repository/file1.txt", "w")
           #linestring = open('C:/Repository/file.txt', 'r').read()
           #print linestring
           
           #f = open('C:/Repository/file.txt')
           #for word in f.read().split():
                #print(word)
          
           
           huge_list = []

           with open(pathtoexport, "r") as f:
                for line in f:
                    huge_list.extend(line.split())
           print(huge_list)
           s1=huge_list[14]
           s2=huge_list[15]
           s3=huge_list[16]
           s4=huge_list[17]
           s5=huge_list[18]
           s6="-"
           print s2
           
           Value ="-".join([s1,s2,s3,s4,s5])
           print Value
           #print " ".join(map(str, type_id))
           #x = re.findall('(Id,-)',type_id)
          
           #ip = []
           #ip.append(type_id)
           #print (ip[0])
           #json_data = type_id
           
           ##print my_list

           
           
           
           body = {
               "SmartObjectTypeIds": [Value]
           }
           ipso_object_type_post_body = json.dumps(body)
           response = self._http_handler.do_post('/api/v3/hardwareDefinitions/export/smartobjecttypes', ipso_object_type_post_body)
           f = open(exportedzipfilepath, "wb")
           f.write(response[1])
           f.close()
           return "response"
       
    #Change Santhosh 
    
     
    def deletesmartobjectypebyspecificId(self, id, pathtoexport, exportedzipfilepath):
           type_id = self.get_smartobject_type_id_from_type(id)
           print type_id
           fname =  pathtoexport
           with open(fname, 'w') as f:
               f.write(str(type_id))
           #with open ("C:/Repository/file.txt", "r") as myfile:
               #data=myfile.readlines() 
           #print '"{}"'.format(data)
           import re
           string = open(pathtoexport).read()
           new_str = re.sub('[^a-zA-Z0-9\n\.]', ' ', string)
           open(pathtoexport, 'w').write(new_str)
           #new_str.close 
           #inFile = open("C:/Repository/file.txt")
           #outFile = open("C:/Repository/file1.txt", "w")
           #linestring = open('C:/Repository/file.txt', 'r').read()
           #print linestring
           
           #f = open('C:/Repository/file.txt')
           #for word in f.read().split():
                #print(word)
          
           
           huge_list = []

           with open(pathtoexport, "r") as f:
                for line in f:
                    huge_list.extend(line.split())
           print(huge_list)
           s1=huge_list[14]
           s2=huge_list[15]
           s3=huge_list[16]
           s4=huge_list[17]
           s5=huge_list[18]
           s6="-"
           print s2
           
           Value ="-".join([s1,s2,s3,s4,s5])
           print Value
           #print " ".join(map(str, type_id))
           #x = re.findall('(Id,-)',type_id)
          
           #ip = []
           #ip.append(type_id)
           #print (ip[0])
           #json_data = type_id
           
           ##print my_list

           
           
           
           #body = {
            #   "SmartObjectTypeIds": [Value]
           #}
           #Deletingbody = json.dumps(Value)
           response = self._http_handler.do_delete('/api/v3/smartobjecttypes/{}'.format(Value))
           return "response"  
           
    def get_smartobject_types(self):
        response = self._http_handler.do_get('/api/v3/smartobjecttypes')
        return response
    #extracting a zip file in a path:
    ##Change Santhosh
    def extracting_zipfile(self,zipfileextracttopath,zipfilepath):
        zip_ref = zipfile.ZipFile(zipfilepath, 'r')
        zip_ref.extractall(zipfileextracttopath)
        zip_ref.close()
    ##Change Santhosh
    def json_compare(self, filepath1, filepath2):
        #p1 = open(filepath1)
        #p2 = open(filepath2)
        #newLines = simplejson.readlines()
        #sortedNew = sorted([repr(x) for x in p1])
        #sortedLast = sorted([repr(x) for x in p2])
        #if (sortedNew == sortedLast):
         #   print("same json data")
        with open(filepath1) as f:
         x = json.load(f)
        print(x)
        with open(filepath2) as g:
         y = json.load(g)
        print(x)
        if x == y:
            print("same json data")
    
    def  DeletionofGateway(self, Gatewayid):
         self.Gatewayid= Gatewayid
         response = self._http_handler.do_delete('/api/v3/dataCollectors/' + Gatewayid)
        
         value1 = response[0]
         value = str(value1)
         return  value
     
    def delete_template_by_ID_Device (self, device_template_id):
        return self._http_handler.do_delete('/api/v3/devicetemplates/' +device_template_id)
#need to be changed Santhosh

    
         
    
class SmartObjectTemplate:
    def __init__(self, http_handler):
        self._http_handler = http_handler
        logger.debug("Importing library SmartObjectTemplate")

    def register_smart_object_template(self, smart_object_template_name, smart_object_type_id, resource_type_id):
        body = {
            "Name": smart_object_template_name,
            "SmartObjectTypeId": smart_object_type_id,
            "ResourceTemplates": [{"ResourceTypeId": resource_type_id, "IsRequestObserve": True}]
        }
        smart_object_template_post_body = json.dumps(body)
        response = self._http_handler.do_post('/api/v3/smartobjecttemplates', smart_object_template_post_body)
        return response

    def delete_smart_object_template(self, smart_object_template_id):
        response = self._http_handler.do_delete('/api/v3/smartobjecttemplates/{}'.format(smart_object_template_id))
        return response
