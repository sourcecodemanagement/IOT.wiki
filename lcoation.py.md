import json

class Location:
    def __init__(self, http_handler):
        self._http_handler = http_handler

    def create_location(self, name):
        body = {
            "Name": name,
        }
        jsonbody = json.dumps(body)
        response= self._http_handler.do_post('/api/v3/locations', jsonbody)
        value = response[1]
        data= json.loads(value)
        print(data)
        #return self._http_handler.do_post('/api/v3/locations', json.dumps(body))
        return data['Id']   
    def delete_location(self, location_id):
        return self._http_handler.do_delete('/api/v3/locations/{}'.format(location_id))

    def get_location_for_name(self, location_name):
        return self._http_handler.do_get('/api/v3/locations?search={}'.format(location_name))