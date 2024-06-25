Model link
Tacotron2 :  https://drive.google.com/file/d/1xGtPU87eoxVHkGHdbz6fXaYue8dbWldc/view?usp=drive_link
Waveglow : https://drive.google.com/file/d/1fTaqprg8XAYKmhrPAlCh-cTIErZyeQK2/view?usp=drive_link


`import requests`
`import time`
`import glob`
`import os`
 
`# Generate API KEY, see: https://docs.speechflow.io/#/?id=generate-api-key`
`# KeyId: P9wSZy1ML3rERWZb`
`# KeySecret: H2ZRYn9IGlz58glQ`
`API_KEY_ID = "P9wSZy1ML3rERWZb"`
`API_KEY_SECRET = "H2ZRYn9IGlz58glQ"`
`# The language code of the speech in media file.`
`# See more lang code: https://docs.speechflow.io/#/?id=ap-lang-list`
`LANG = "vi"`
`# The local path or remote path of media file.`
`FILE_PATH = "E:\VinDataVietnamese\customData\data_2h30.wav"`
 
`# The translation result type.`
`# 1, the default result type, the json format for sentences and words with begin time and end time.`
`# 2, the json format for the generated subtitles with begin time and end time.`
`# 3, the srt format for the generated subtitles with begin time and end time.`
`# 4, the plain text format for transcription results without begin time and end time.`
`RESULT_TYPE = 4`
 
`headers = {"keyId": API_KEY_ID, "keySecret": API_KEY_SECRET}`
 
 
`def create(path):`
    `create_data = {`
        `"lang": LANG,`
    `}`
    `files = {}`
    `create_url = "https://api.speechflow.io/asr/file/v1/create"`
    `if path.startswith('http'):`
        `create_data['remotePath'] = path`
        `print('submitting a remote file')`
        `response = requests.post(create_url, data=create_data, headers=headers)`
    `else:`
        `print('submitting a local file')`
        `create_url += "?lang=" + LANG`
        `files['file'] = open(path, "rb")`
        `response = requests.post(create_url, headers=headers, files=files)`
    `if response.status_code == 200:`
        `create_result = response.json()`
        `print(create_result)`
        `if create_result["code"] == 10000:`
            `task_id = create_result["taskId"]`
        `else:`
            `print("create error:")`
            `print(create_result["msg"])`
            `task_id = ""`
    `else:`
        `print('create request failed: ', response.status_code)`
        `task_id = ""`
    `return task_id`
 
 
`def query(task_id,path):`
    `query_url = "https://api.speechflow.io/asr/file/v1/query?taskId=" + task_id + "&resultType=" + str(RESULT_TYPE)`
    `print('querying transcription result')`
    `while (True):`
        `response = requests.get(query_url, headers=headers)`
        `if response.status_code == 200:`
            `query_result = response.json()`
            `if query_result["code"] == 11000:`
                `# print('transcription result:')`
                `# print(query_result)`
                `name = path.split("\\")[-1]`
                `name = name.split(".")[0]`
                `with open("E:\\VinDataVietnamese\\customData\\output_folder\\"+name+"_compare.txt","w") as w:`
                    `res  = query_result['result']`
                    `res = res.replace("\n","")`
                    `w.write(res)`
                    `w.close()`
                `break`
            `elif query_result["code"] == 11001:`
                `# print('waiting')`
                `time.sleep(3)`
                `continue`
            `else:`
                `print(query_result)`
                `print("transcription error:")`
                `print(query_result['msg'])`
                `break`
        `else:`
            `print('query request failed: ', response.status_code)`
 
 
`def main(path):`
    `task_id = create(path)`
    `if (task_id != ""):`
        `query(task_id,path)`
 
 
`if __name__ == "__main__":`
    `files = glob.glob("E:\VinDataVietnamese\customData\output_folder\*.wav")`
    `count = 0`
    `for f in files:`
        `name = f.split("\\")[-1]`
        `name = name.split(".")[0]`
        `if os.path.exists("E:\VinDataVietnamese\customData\output_folder\{}_compare.txt".format(name)) == False:`
            `count += 1`
            `# print("E:\\VinDataVietnamese\\customData\\cut_data\\{}_compare.txt".format(name))`
            `print(count)`
            `main(f)`
    `print(count)`