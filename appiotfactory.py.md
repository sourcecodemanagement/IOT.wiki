from DeviceNetworkLoader import DeviceNetworkLoader
from device import Device
from gateway import Gateway


class AppIoTObjectFactory(object):
    """ AppIoT Admin API HTTP REST API handler """

    def __init__(self, http_handler, debug=False):
        self.http_handler = http_handler
        self.device_network_handler = DeviceNetworkLoader(http_handler)
        self.debug = debug

    def create_device(self, name, data_collector_id, location_id, device_type_id, device_template_id,
                      pre_shared_key, psk_identity, bootstrap_server_name):
        device = Device(self.http_handler, self.device_network_handler, name, lookup=False)
        response, device_data = device.register_device(data_collector_id, location_id, device_type_id,
                                                       device_template_id,
                                                       pre_shared_key, psk_identity, bootstrap_server_name)
        return device if response == 201 else None

    def get_device(self, device_name_or_endpoint_identifier):
        return Device(self.http_handler, self.device_network_handler, device_name_or_endpoint_identifier)

    def get_gateway(self, gateway_name):
        return Gateway(self.http_handler, self.device_network_handler, gateway_name)

    def create_gateway(self, gateway_name, location_name, datacollector_type_name, sendtoprovisioningmanager):
        gateway = Gateway(self.http_handler, self.device_network_handler, gateway_name, lookup=False)
        status_code, response = gateway.register_data_collector(gateway_name, location_name, datacollector_type_name,
                                                                sendtoprovisioningmanager)
        return gateway if status_code == 201 else None
