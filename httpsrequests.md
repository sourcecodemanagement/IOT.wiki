import json

import requests
from robot.api import logger
from robot.api.deco import keyword

from formatconvertor import FormatConvertor


@keyword("httpget")
def do_get(path, data_format='object', headers=None, is_debug=False):
    r = requests.get(path, headers=headers)
    logger.console('GET {} result {}'.format(path, r.status_code))
    logger.info('GET {} result {}'.format(path, r.status_code))
    return construct_response(r, [200, 204], data_format, is_debug=is_debug)

@keyword("httppost")
def do_postwithoutbody(path, data_format='object', headers=None, is_debug=False):
    r = requests.post(path, headers=headers)
    logger.console('POST {} result {}'.format(path, r.status_code))
    logger.info('POST {} result {}'.format(path, r.status_code))
    return construct_response(r, [200, 204], data_format, is_debug=is_debug)

@keyword("httppost")
def do_post(path, body, headers=None, is_debug=False):
    r = requests.post(path, data=body, headers=headers)
    logger.console('POST {} {} result {}'.format(path, body, r.status_code))
    logger.info('POST {} {} result {}'.format(path, body, r.status_code))
    return construct_response(r, [200,201], is_debug=is_debug)

@keyword("httppostuploadfile")
def do_post_upload_file(path, files, headers=None, is_debug=False):
    r = requests.post(path, files=files, headers=headers)
    logger.console('POST {} {} result {}'.format(path, files, r.status_code))
    logger.info('POST {} {} result {}'.format(path, files, r.status_code))
    return construct_response(r, [200,201], is_debug=is_debug)

@keyword("httpput")
def do_put(path, body, headers=None, is_debug=False):
    r = requests.put(path, headers=headers, data=body)
    logger.console('PUT {} {} result {}'.format(path, body, r.status_code))
    logger.info('PUT {} {} result {}'.format(path, body, r.status_code))
    return construct_response(r, [200], is_debug=is_debug)


@keyword("httpdelete")
def do_delete(path, headers=None, is_debug=False):
    r = requests.delete(path, headers=headers)
    logger.console('DELETE {} result {}'.format(path, r.status_code))
    logger.info('DELETE {} result {}'.format(path, r.status_code))
    return construct_response(r, [200, 204], is_debug=is_debug)

@keyword("httpdelete")
def do_delete_multi(path, body, headers=None, is_debug=False):
    r = requests.post(path, data=body, headers=headers)
    logger.console('DELETE {} {} result {}'.format(path, body, r.status_code))
    logger.info('DELETE {} {} result {}'.format(path, body, r.status_code))
    return construct_response(r, [200,201], is_debug=is_debug)


#Santhosh : Changed data_format from object to content
def construct_response(response, expected_status_codes, data_format='content', is_debug=False):
    return_value = response.status_code, {}
    if response.status_code not in expected_status_codes:
        data_format='string'
    
    if response.text:
        if data_format == 'object':
            return_value = response.status_code, FormatConvertor.json2obj(response.text)
        elif data_format == 'json':
            return_value = response.status_code, response.json()
        elif data_format == 'string':
            return_value = response.status_code, response.text
        elif data_format == 'content':
            return_value = response.status_code, response.content
        
        
        
    logger.info(return_value)
    if is_debug:
        logger.console(return_value)

    return return_value


def log_json(json_obj):
    logger.console(json.dumps(json_obj, indent=4, sort_keys=True))
