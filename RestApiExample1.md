import constant

def mark_buildengine(JobID,EngineType,isMark,buidEngineArr,VDB,Note):
    data = '{"JobID":"'+str(JobID)+'","EngineType":"'+str(EngineType)+'","isMark":'+str(isMark)+'","buidEngineArr":'+str(buidEngineArr)+'}'
    url = 'http://' + str(constant.WEB_USER) + ':' + str(constant.WEB_PASS) + '@' + str(constant.WEB_URL) + '/build/api/mark-buildengine/'
    headers = {'Content-Type': 'application/json'}
    response = requests.post(url, data=data, headers=headers)
    if constant.DEBUG_PRINT == 1:
        print("code:" + str(response.status_code))
        print("******************")
        print("headers:" + str(response.headers))
        print("******************")
        print("content:" + str(response.text))
    if (int(response.status_code) == 200):
        result = json.loads(response.text)
        return {'status': 1, 'response_code': result['status']}
    else:
        return {'status': 0, 'response_code': 0}



JobID = 15
EngineType = 1
isMark = 1
buidEngineArr = {778:10,779:8,880:9,881:7}
VDB = '2012-09-08 17:53:00'
Note = 'test Note'


print(mark_buildengine(JobID,EngineType,isMark,buidEngineArr,VDB,Note))
