from robot.api import logger
from robot.api.deco import keyword
from robot.utils.asserts import *

from SettingCategory import *
from formatconvertor import FormatConvertor


class _GatewayAPI:
    def __init__(self):
        pass

    search_data_collectors = 'api/v3/datacollectors?search={}'
    get_registration_ticket = '/api/v3/dataCollectors/{}/registrationTicket'

    get_all_settings = '/api/v3/datacollectors/{}/settingcategories'

    add_setting_category = '/api/v3/dataCollectors/{}/addsettingcategory'
    remove_setting_category = '/api/v3/datacollectors/{}/removesettingcategory/{}'


class Gateway(object):
    def __init__(self, http_handler, device_network_handler, name,  lookup=True):
        self._http_handler = http_handler
        self.device_network_handler = device_network_handler

        self.name = name
        self.id = None
        self.data_collector_type_id = None
        self.data_collector_type_name = None
        self.location_id = None
        self._configured_setting_values = None
        print ('Name {} '.format(self.name))
        if lookup:
            self.refresh_status()

        logger.console('gateway: {} {}'.format(name, self.id))

    def refresh_status(self):
        response_code, response_data = self._http_handler.do_get(_GatewayAPI.search_data_collectors.format(self.name))
        if response_code is not 200 or not response_data:
            return None
        result = FormatConvertor.json_2_snake_str_obj(response_data.Rows[0], self)
        self.__dict__.update(result)
        self.refresh_settings()

    def refresh_settings(self):
        response_code, response_data = self._http_handler.do_get(_GatewayAPI.get_all_settings.format(self.id))
        if response_code is not 200 or not response_data:
            return None
        self._configured_setting_values = response_data

    def get_data_collector_id(self):
        if self.id is None:
            self.refresh_status()
        return self.id

    def get_registration_ticket(self):
        status_code, response = self._http_handler.do_get_as_string(_GatewayAPI.get_registration_ticket.format(self.id))
        return response

    @keyword("Get lwm2m server url from setting categories")
    def get_lwm2m_url(self):
        url = None
        setting_category = next((setting_category for setting_category in self._configured_setting_values if
                                 setting_category.Name == 'LwM2MServer'), None)
        if setting_category is not None:
            url = next((setting.Value for setting in setting_category.Settings if setting.Key == 'lwm2mServerUrl'), None)
        return url

    def print_settings(self):
        for setting_category in self._configured_setting_values:
            logger.console('{} {}'.format(setting_category.Name, setting_category.Id))
            for setting in setting_category.Settings:
                logger.console('    {} {} {}'.format(setting.Key, setting.Value, setting.Id))

    def get_setting_id_by_category_name_key_and_value(self, setting_category_name, setting_key, setting_value):
        setting_id = None
        setting_category = next((setting_category for setting_category in self._configured_setting_values if
                                 setting_category.Name == setting_category_name), None)
        if setting_category is not None:
            setting_id = next((setting.Id for setting in setting_category.Settings if
                               setting.Key == setting_key and setting.Value == setting_value), None)
        return setting_id

    def add_setting(self, setting_category_name, key, value):
        is_setting_category_configured = next((True for setting_category in self._configured_setting_values if
                                               setting_category.Name == setting_category_name), False)
        if is_setting_category_configured is False:
            self.add_setting_category(setting_category_name)

        setting_category_id = self.device_network_handler.get_setting_category_id_for_name(setting_category_name)
        body = {
            "Key": key,
            "Value": value,
            "SettingCategoryId": setting_category_id,
            "DataCollectorId": self.id
        }
        status_code, response = self._http_handler.do_post('api/v3/settings', json.dumps(body))
        if status_code is not 201:
            fail('Failed to add setting status code: {} setting_category_id:{} key: {} value: {} response: {}'.format(
                status_code, setting_category_id, key, value, response))

        self.refresh_settings()

    def update_setting(self, setting_category_name, key, value, new_value):
        is_setting_category_configured = next((True for setting_category in self._configured_setting_values if
                                                   setting_category.Name == setting_category_name), False)
        if is_setting_category_configured is False:
            self.add_setting_category(setting_category_name)

        setting_category_id = self.device_network_handler.get_setting_category_id_for_name(setting_category_name)
        setting_id = self.get_setting_id_by_category_name_key_and_value(setting_category_name, key, value)
        body = {
            "Id" : setting_id,
            "Key": key,
            "Value": new_value,
            "SettingCategoryId": setting_category_id,
            "DataCollectorId": self.id
        }
        status_code, response = self._http_handler.do_put('api/v3/settings/{}'.format(setting_id), json.dumps(body))
        if status_code is not 204:
            fail('Failed to add setting status code: {} setting_category_id:{} setting_id:{} key: {} value: {} response: {}'.format(
                status_code, setting_category_id, setting_id, key, value, response))

        self.refresh_settings()

    def delete_setting(self, setting_category_name, key, value):
        setting_id = self.get_setting_id_by_category_name_key_and_value(setting_category_name, key, value)
        status_code, response = self._http_handler.do_delete('api/v3/settings/{}'.format(setting_id))
        if status_code is not 204:
            fail(
                'Failed to delete setting status code: {} setting_category_id:{} key: {} value: {} response: {}'.format(
                    status_code, setting_category_name, key, value, response))

        self.refresh_settings()

    # TODO: Rename to "attach" and "detach"
    def add_setting_category(self, setting_category_name):
        setting_category_id = self.device_network_handler.get_setting_category_id_for_name(setting_category_name)
        body = {"Id": setting_category_id}
        status_code, response_data = self._http_handler.do_post(_GatewayAPI.add_setting_category.format(self.id),
                                                                json.dumps(body))
        self.refresh_settings()
        if status_code is not 204:
            fail('failed to create setting category name {} id {} status_code {} response {}'.format(
                setting_category_name, setting_category_id, status_code, response_data))

    def delete_setting_category(self, setting_category_name):
        setting_category_id = self.device_network_handler.get_setting_category_id_for_name(setting_category_name)
        status_code, response_data = self._http_handler.do_delete(
            _GatewayAPI.remove_setting_category.format(self.id, setting_category_id))
        self.refresh_settings()

        if status_code is not 204:
            fail('failed to delete setting category name {} id {} status_code {} response {}'.format(
                setting_category_name, setting_category_id, status_code, response_data))

    def execute_refresh_status(self):
        return self._http_handler.do_post('/api/v3/dataCollectors/{}/refreshStatus'.format(self.id), json.dumps({}))

    def register_data_collector(self, gateway_name, location_name, datacollector_type_name, sendtoprovisioningmanager):
        datacollector_template_id, datacollector_type_id = self.device_network_handler.get_datacollector_template_id_and_datacollector_type_id(datacollector_type_name)
        locationid = self.device_network_handler.get_location_id(location_name)
        body = {
            "SendToProvisioningManager": sendtoprovisioningmanager,
            "Name": gateway_name,
            "MACAddress": gateway_name,
            "LocationId": locationid,
            "DataCollectorTemplateId": datacollector_template_id,
            "DataCollectorTypeId": datacollector_type_id
        }
        status_code, response = self._http_handler.do_post('api/v3/dataCollectors/register', json.dumps(body))
        if status_code is 201:
            self.name = gateway_name
            self.id = response.Id
            self.refresh_status()
        return status_code, response

    def delete_data_collector(self):
        status_code, response = self._http_handler.do_delete('api/v3/dataCollectors/{}'.format(self.id))
        return status_code, response

    def get_activitylogs_for_entity(self):
        status_code, response = self._http_handler.do_get('api/v3/activitylogs?filter[0].Key=entityid&filter[0].Value={}'.format(self.id))
        return status_code, response

    def get_activity_status(self, response_message):
        status_code, response = self.get_activitylogs_for_entity()
        if status_code is not 200:
            return 'No entity'
        for item in response.Rows:
            if item.ResponseMessage is not None and response_message in item.ResponseMessage:
                return item.Status
        return 'Message doesn\'t exists:' + response_message


class GatewayType:
    def __init__(self, http_handler):
        self._http_handler = http_handler;

    def create_gateway_type1(self, name):
        status_code, response = get_setting_category_id_for_name(self._http_handler,'LwM2MServer')
        if status_code is not 200:
            return status_code, response
        id = response.Rows[0].Id
        setting_category  = {"Id" : id}
        setting_category["Name"] = 'LwM2MServer'
        setting_category["IsHardwareSettings"] = 'false'
        setting_category["IsSecuritySettings"] = 'false'
        setting_category_list = [setting_category]
        body = {
            "SettingCategories": setting_category_list,
            "Name": name,
            "HardwareTypeId": 1,
            "CreateDefaultTemplate" : 'true'
        }
        
        jsonbody= self._http_handler.do_post('api/v3/dataCollectorTypes', json.dumps(body))
         
        response = self._http_handler.do_post('/api/v3/devicetypes', jsonbody)
        value = response[1]
        data= json.loads(value)
        print(data)
        
        return data['Id']
    def delete_gateway_type(self,gateway_type_id):
        return self._http_handler.do_delete('/api/v3/dataCollectorTypes/{}'.format(gateway_type_id))

    def get_gateway_type(self,gateway_type_name):
        return self._http_handler.do_get('/api/v3/dataCollectorTypes/?search={}'.format(gateway_type_name))
#Change Santhosh

    def create_gateway_type(self, Name, HardwareTypeId, InternalDeviceTypeId):
        """status_code, response = get_setting_category_id_for_name(self._http_handler,'LwM2MServer')
        if status_code is not 200:
            return status_code, response
        id = response.Rows[0].Id
        setting_category  = {"Id" : id}
        setting_category["Name"] = 'LwM2MServer'
        setting_category["IsHardwareSettings"] = 'false'
        setting_category["IsSecuritySettings"] = 'false'
        setting_category_list = [setting_category]"""
        self.Name=Name
        self.HardwareTypeId=HardwareTypeId
        self.InternalDeviceTypeId=InternalDeviceTypeId
        body = {
            #"SettingCategories": setting_category_list,
            "Name": Name,
            "HardwareTypeId": HardwareTypeId,
            "InternalDeviceTypeId":InternalDeviceTypeId
            #"HardwareTypeId": 1,
            #"CreateDefaultTemplate" : 'true'
        }
        jsonbody = json.dumps(body)
        response= self._http_handler.do_post('api/v3/dataCollectorTypes', jsonbody)
         
        
        value = response[1]
        data= json.loads(value)
        print(data)
        
        return data['Id']   
    
    def Creating_Gateway_Template(self, DataCollectorTypeId, Name, TagIds):  
        self.DataCollectorTypeId=DataCollectorTypeId
        self.Name=Name
        self.TagIds=TagIds
        body = {
            #"SettingCategories": setting_category_list,
            "Name": Name,
            "DataCollectorTypeId": DataCollectorTypeId,
            #"HardwareTypeId": 1,
            #"CreateDefaultTemplate" : 'true'
            "TagIds": [
                 TagIds
                 ]
        }
        jsonbody = json.dumps(body)
        response= self._http_handler.do_post('/api/v3/dataCollectorTemplates', jsonbody)
         
        
        value = response[1]
        data= json.loads(value)
        print(data)
        return data['Id']  
    
    def CreateTag(self, Name):
        self.Name=Name
        body={
            "Name": Name
            }
        jsonbody = json.dumps(body)
        response= self._http_handler.do_post('/api/v3/tags', jsonbody)
         
        
        value = response[1]
        data= json.loads(value)
        print(data)
        return data['Id'] 
    
    
    def CreateGateway(self, Name, MACAddress, Locationid, DataCollectorTemplateId, GatewayTypeIdentifier): 
        self.Name=Name
        self.MACAddress=MACAddress
        self.Locationid=Locationid
        self.DataCollectorTemplateId=DataCollectorTemplateId
        self.GatewayTypeIdentifier=GatewayTypeIdentifier
        body = {
           
            "Name": Name,
            "MACAddress": MACAddress,
            "Locationid": Locationid,
            "DataCollectorTemplateId": DataCollectorTemplateId,
            "DataCollectorTypeId": GatewayTypeIdentifier
          
        }
        jsonbody = json.dumps(body)
        response= self._http_handler.do_post('/api/v3/dataCollectors/register', jsonbody)
         
        
        value = response[1]
        data= json.loads(value)
        print(data)
        return data['Id'] 
    
    def delete_data_collectortype(self, Gatewaytypeid):
        
        response = self._http_handler.do_delete('/api/v3/dataCollectorTypes/' + Gatewaytypeid)
        return response 