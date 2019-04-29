from httprequests import *
import requests

class HttpHandler(object):

    def __init__(self, url=None, api_key="", device_network="", debug=False):
        self.headers = {
            'Authorization': "Bearer " + api_key,
            "Content-type": "application/json",
            'X-DeviceNetwork': device_network}
        self.api_key = api_key
        self.device_network = device_network
        self.url = url
        self.debug = debug
   
        
        
    def do_get_as_json(self, path):
        return do_get(self.url + path, 'json', self.headers, self.debug)

    def do_get_as_object(self, path):
        return do_get(self.url + path, 'object', self.headers, self.debug)

    def do_get_as_string(self, path):
        return do_get(self.url + path, 'string', self.headers, self.debug)

    def do_get(self, path):
        return do_get(self.url + path, 'object', self.headers, self.debug)

    def do_post(self, path, body):
        return do_post(self.url + path, body, self.headers, self.debug)
    def do_postwithoutbody(self, path):
        return do_postwithoutbody(self.url + path, 'object', self.headers, self.debug)
    
    def do_post_upload_file(self, path, fileName):
        files = {'file': (fileName, open(fileName, 'rb'))}
        headers = {
            'Authorization': "Bearer " + self.api_key,
            'X-DeviceNetwork': self.device_network}
        return do_post_upload_file(self.url + path, files=files, headers=headers)

    def do_put(self, path, body):
        return do_put(self.url + path, body, self.headers, self.debug)

    """def do_delete_updated(self, self, path, body1, body2):
        return do_delete_updated(self.url + path, body1, body2,  self.headers, self.debug)"""
    
    def do_delete(self, path):
        return do_delete(self.url + path, self.headers, self.debug)
    
    def do_delete_multi(self, path, body):
        return do_delete_multi(self.url + path, body, self.headers, self.debug)
    @staticmethod
    def print_json(json_obj):
        logger.console(json.dumps(json_obj, indent=4, sort_keys=True))
