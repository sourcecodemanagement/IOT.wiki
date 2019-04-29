import json

from robot.api import logger

from formatconvertor import FormatConvertor

from time import time
from __main__ import name

create_device = '/api/v3/devices'
delete_device = '/api/v3/devices/{}'
get_device_list_brief = '/api/v3/devices/getallforfilter'
get_device_list_detail = '/api/v3//devices/List'
device_details_including_smart_objects = '/api/v3/devices/{}'
firmware_upgrade = '/api/v3/devices/{}/firmwareupgrade'
devices = '/api/v3/devices'
search_devices = '/api/v3/devices?search={}'
get_all_settings = 'api/v3/devices/{}/settingcategories/'
device_queueitems = 'api/v3/devices/{}/queueitems'

device_types = '/api/v3/devicetypes'
get_device_types = '/api/v3/devicetypes/{}'
search_device_types = '/api/v3/devicetypes?search={}'

device_templates = '/api/v3/devicetemplates'
get_device_templates = '/api/v3/devicetemplates/{}'
get_device_templates_as_list = '/api/v3/devicetemplates/list'
search_devices = '/api/v3/devices?search={}'



class _DeviceTypeAPI:
    def __init__(self):
        pass

    search_device_types = '/api/v3/devicetypes?search={}'


class _DeviceTemplateAPI:
    def __init__(self):
        pass

    get_device_templates_as_list = '/api/v3/devicetemplates?pageSize=5000'


class Device(object):
    def __init__(self, http_handler, device_network_handler, name, lookup=True):
        self._http_handler = http_handler
        self._device_network_handler = device_network_handler
        self.name = name
        self.id = None
        self.device_type_id = None
        self.setting_categories = None
        self.device_template_id = None
        self.device_identifier = None
        self.data_collector_id = None
        self.device_standard = "LWM2M"
        self.location_id = None
        self.location_name = None
        self.bootstrap_server_name = None
        self.smart_objects = None
        self._resources = {}

        # More to check state
        self.initial_registration_time = None
        self.latest_registration_time = None
        self.deregistration_time = None
        self.last_seen = None

        self._setting_categories = None
        self.queueitems = {}

        if lookup:
            self.refresh_device()

    def refresh_device(self, refresh_all_resource_values=True):
        device_id = self.get_device_id_for_endpoint()
        response_code, response_data = self._http_handler.do_get(
            device_details_including_smart_objects.format(device_id))
        if response_code is not 200 or not response_data:
            return None
        result = FormatConvertor.json_2_snake_str_obj(response_data, self)
        self.__dict__.update(result)
        if refresh_all_resource_values:
            self.refresh_all_resources_and_values()

    def refresh_settings(self):
        status_code, response_data = self._http_handler.do_get(get_all_settings.format(self.id))
        self._setting_categories = response_data

    def get_queueitems(self):
        status_code, response_data = self._http_handler.do_get(device_queueitems.format(self.id))
        self.queueitems = response_data
        return self.queueitems

    def get_device_id_for_endpoint(self):
        if self.id is None:
            response_code, device_data = self._http_handler.do_get(search_devices.format(self.name))
            if device_data:
                self.id = device_data.Rows[0].Id
        return self.id

    def get_device_smart_object_id_by_smart_object_type(self, smart_object_type):
        return next((smart_object.Id for smart_object in self.smart_objects if smart_object.TypeId == smart_object_type), None)

    def get_device_lifetime(self):
        return self.get_setting_value("Client registration", "LifeTimeInSec")

    def refresh_all_resources_and_values(self):
        for smart_object in self.smart_objects:
            response, resource_data = self._http_handler.do_get(
                '/api/v3/smartobjects/{}/resources/values'.format(smart_object.Id))
            if response is 200 and resource_data:
                self._resources[smart_object.TypeId] = resource_data.Resources

    def refresh_resources_and_values_for_smart_object_type(self, smart_object_type):
        smart_object_id = self.get_device_smart_object_id_by_smart_object_type(smart_object_type)
        response, resource_data = self._http_handler.do_get(
            '/api/v3/smartobjects/{}/resources/values'.format(smart_object_id))
        if response is 200 and resource_data:
            self._resources[smart_object_type] = resource_data.Resources

    def get_resource_id_for_smart_object(self, smart_object_type, resource_type):
        self.refresh_resources_and_values_for_smart_object_type(smart_object_type)
        if smart_object_type not in self._resources.keys():
            return None
        resource_list = self._resources[int(smart_object_type)]
        return next((resource.Id for resource in resource_list if resource.TypeId == int(resource_type)), None)

    def get_latest_measurement_values(self, smart_object_type, resource_type):
        self.refresh_resources_and_values_for_smart_object_type(int(smart_object_type))
        if smart_object_type not in self._resources.keys():
            logger.console('SOT not in self.resource_keys')
            return None
        resource_list = self._resources[int(smart_object_type)]

        return next((resource.LatestMeasurement.Values for resource in resource_list
                     if resource.TypeId == int(resource_type) and resource.LatestMeasurement is not None),
                    None)

    def get_latest_string_value(self, smart_object_type, resource_type):
        self.refresh_resources_and_values_for_smart_object_type(smart_object_type)
        if smart_object_type not in self._resources.keys():
            return None
        resource_list = self._resources[int(smart_object_type)]
        return next((resource.LatestMeasurement.sv for resource in resource_list
                     if resource.TypeId == int(resource_type) and resource.LatestMeasurement is not None),
                    None)

    def get_setting_value(self, setting_category_name, setting_key):
        self.refresh_settings()
        setting_category = next((setting_category for setting_category in self._setting_categories if setting_category.Name == setting_category_name), None)
        if setting_category is None:
            return None
        return next((setting.Value for setting in setting_category.Settings if setting.Key == setting_key), None)

    def get_setting_category_id(self, setting_category_name):
        self.refresh_settings()
        setting_category = next((setting_category.Id for setting_category in self._setting_categories if setting_category.Name == setting_category_name), None)

        return setting_category

    def get_default_setting_id(self, setting_category_name, setting_key):
        self.refresh_settings()
        setting_category = next((setting_category for setting_category in self._setting_categories if setting_category.Name == setting_category_name), None)
        if setting_category is None:
            return None
        return next((setting.DefaultSettingId for setting in setting_category.Settings if setting.Key == setting_key), None)

    def get_setting_id(self,setting_category_name, setting_key):
        self.refresh_settings()
        setting_category = next((setting_category for setting_category in self._setting_categories if setting_category.Name == setting_category_name), None)
        if setting_category is None:
            return None
        return next((setting.Id for setting in setting_category.Settings if setting.Key == setting_key), None)

    def get_resource_attributes(self, smart_object_type):
        smart_object_id = self.get_device_smart_object_id_by_smart_object_type(int(smart_object_type))
        return self._http_handler.do_get('/api/v3/smartobjects/{}/resourceattributes'.format(smart_object_id))

    def do_write_resource(self, smart_object_type, resource_type, value):
        resource_id = self.get_resource_id_for_smart_object(smart_object_type, resource_type)
        body = {
            "Id": resource_id,
            "Value": value
        }
        return self._http_handler.do_put('/api/v3/resources/{}/write'.format(resource_id), json.dumps(body))
    
    #modified santhosh
    def do_write_resource_put(self, smart_object_type, resource_type, value):
        resource_id = self.get_resource_id_for_smart_object(smart_object_type, resource_type)
        body = {
            "Id": resource_id,
            "Value": value
        }
        return self._http_handler.do_put('/api/v3/resources/{}/write'.format(resource_id), json.dumps(body))
    #modified santhosh
    def do_write_resource_post(self, smart_object_type, resource_type, value):
        resource_id = self.get_resource_id_for_smart_object(smart_object_type, resource_type)
        body = {
            "Id": resource_id,
            "Value": value
        }
        return self._http_handler.do_post('/api/v3/resources/{}/write'.format(resource_id), json.dumps(body))
    
    
    def do_read_resource(self, smart_object_type, resource_type):
        self.refresh_resources_and_values_for_smart_object_type(int(smart_object_type))
        resource_id = self.get_resource_id_for_smart_object(int(smart_object_type), int(resource_type))
        return self._http_handler.do_get('/api/v3/resources/{}/read'.format(resource_id))

    def do_observe_resource(self, smart_object_type, resource_type, duration=60):
        resource_id = self.get_resource_id_for_smart_object(smart_object_type, resource_type)
        body = {
            "Id": resource_id,
            "Timeout": duration
        }
        return self._http_handler.do_put('/api/v3/resources/{}/observe'.format(resource_id), json.dumps(body))

    def do_discover_resource(self):
        body = {
            "SendRequestSynchronously": True
        }
        return self._http_handler.do_post('/api/v3/resourceattributes/{}/read'.format(self.name), json.dumps(body))

    def trigger_firmware_update_with_package_title(self, firmware_package_title=None):
        firmware_package_id = None
        status_code, device_type_data = self._http_handler.do_get('api/v3/firmwarepackages?search={}'.format(firmware_package_title))
        if status_code == 200 and device_type_data.NbrOfRows == 1:
            firmware_package_id = device_type_data.Rows[0].Id
        body = {
            "FirmwarePackageId": firmware_package_id
        }
        return self._http_handler.do_post(firmware_upgrade.format(self.id), json.dumps(body))

    def register_device(self, data_collector_id, location_id, device_type_id, device_template_id,
                        pre_shared_key, psk_identity, bootstrap_server_name):
        self.device_identifier = self.name
        self.data_collector_id = data_collector_id
        self.device_type_id = device_type_id
        self.device_template_id = device_template_id
        self.location_id = location_id

        if bootstrap_server_name != 'None':
            self.bootstrap_server_name = bootstrap_server_name

        if pre_shared_key is not None:
            self.setting_categories = [
                {
                    "Name": "PSK",
                    "Settings": [
                        {
                            "Key": "preSharedKey",
                            "Value": pre_shared_key,
                            "DataType": "String"
                        },
                        {
                            "Key": "identity",
                            "Value": psk_identity,
                            "DataType": "String"
                        }
                    ]
                }
            ]

        device = self.to_json()
        status_code, response_data = self._http_handler.do_post(create_device, device)
        if status_code is 201:
            self.id = response_data.Id
            self.refresh_device()
        return status_code, response_data
    
    #Modified Santhosh
     

    
    #def DeviceMassRegisterPost(self):    
        
    def update_device_psk(self, psk_identity, pre_shared_key):
        setting_category_id = self.get_setting_category_id('PSK')
        setting_identity_id = self.get_setting_id('PSK', 'identity')
        setting_psk_id = self.get_setting_id('PSK', 'preSharedKey')
        default_settings_identity_id = self.get_default_setting_id('PSK', 'identity')
        default_settings_psk_id = self.get_default_setting_id('PSK', 'preSharedKey')

        setting_categories = {
            "SettingCategoryIds": [
                setting_category_id
            ],
            "CreatedSettings":[],
            "UpdatedSettings": [
                {
                    "Id": setting_identity_id,
                    "Key": "identity",
                    "Value": psk_identity,
                    "SettingCategoryId": setting_category_id,
                    "DefaultSettingId": default_settings_identity_id,
                    "DataType": "String"
                },
                {
                    "Id": setting_psk_id,
                    "Key": "preSharedKey",
                    "Value": pre_shared_key,
                    "SettingCategoryId": setting_category_id,
                    "DefaultSettingId": default_settings_psk_id,
                    "DataType": "String"
                }
            ],
            "DeletedSettings":[]
        }

        status_code, response_data = self._http_handler.do_put('api/v3/devices/{}/settingvalues'.format(self.id), json.dumps(setting_categories))

        if status_code is 204:
            self.refresh_device()
        return status_code, response_data

   
        

    def to_json(self):
        return FormatConvertor.obj_2_camel_case_json(self)

    def print_smart_objects_and_resources(self):
        for smart_object in self.smart_objects:
            logger.console('Smart object {} {}'.format(smart_object.TypeId, smart_object.Id))
            if smart_object.TypeId in self._resources.keys():
                resource_list = self._resources[smart_object.TypeId]
                for resource in resource_list:
                    logger.console('    Resource {} {}'.format(resource.TypeId, resource.Id))

    def is_currently_registered(self):
        self.refresh_device(refresh_all_resource_values=False)

        if self.latest_registration_time is None:
            logger.console('device {} has never registered.'.format(self.name))
            return False
        current_lifetime_in_secs = int(time()) - (self.latest_registration_time / 1000 )
        device_max_lifetime = self.get_device_lifetime()

        if device_max_lifetime is None:
            logger.console('Device lifetime not available in DDM')
            return False

        logger.console('device {} | registered: {} | deregistered: {} | current lifetime: {}s'.format(self.name, self.latest_registration_time, self.deregistration_time, current_lifetime_in_secs))

        if self.deregistration_time is None and (current_lifetime_in_secs < device_max_lifetime):
            return True

        if self.deregistration_time is not None:
            return True if self.latest_registration_time > self.deregistration_time else False
        return False


class DeviceType:
    def __init__(self, http_handler):
        self._http_handler = http_handler;
        
    

    def create_device_type(self, name, smartobjecttype_list, IsRequestDiscovery):
        so_list = []
        for item in smartobjecttype_list:
            so = {
                "SmartObjectTypeId" : item,
                "InstanceId" : 0
            }
            so_list.append(so)


        body = {
            "SmartObjectTypeInstanceIds": so_list,
            "Name": name,
            "DeviceStandard": "LWM2M",
            "IsRequestDiscovery": IsRequestDiscovery
        }
        return self._http_handler.do_post('/api/v3/devicetypes', json.dumps(body))

    

    def get_device_type_id_for_type_name(self, device_type_name):
        device_type_id = None
        status_code, device_type_data = self._http_handler.do_get(_DeviceTypeAPI.search_device_types.format(device_type_name))
        if status_code == 200 and device_type_data.NbrOfRows == 1:
            device_type_id = device_type_data.Rows[0].Id
        return status_code, device_type_id

    def to_json(self):
        return FormatConvertor.obj_2_camel_case_json(self)

    

class DeviceTemplate:
    def __init__(self, http_handler):
        self._http_handler = http_handler

    def get_device_template_id_for_type_id(self, device_type_id):
        status_code, device_template_list = self._http_handler.do_get(_DeviceTemplateAPI.get_device_templates_as_list)
        device_template_id = None
        if status_code == 200:
            device_template_id = next(
                (device_template.Id for device_template in device_template_list.Rows
                 if device_template.DeviceTypeId == device_type_id), None)
        return status_code, device_template_id

    def create_device_template(self, name, device_type_id, smart_object_type_id, smart_object_template_id):
        body = {
            "SmartObjectTemplates":[{
                "SmartObjectTypeId": smart_object_type_id,
                "SmartObjectSelectedTemplateId": smart_object_template_id
            }],
            "Name": name,
            "DeviceTypeId": device_type_id
        }
        return self._http_handler.do_post('/api/v3/devicetemplates', json.dumps(body))

    def delete_device_template(self, device_template_id):
        return self._http_handler.do_delete('/api/v3/devicetemplates/{}'.format(device_template_id))
    
    
    
    def to_json(self):
        return FormatConvertor.obj_2_camel_case_json(self)
    
    
        
    