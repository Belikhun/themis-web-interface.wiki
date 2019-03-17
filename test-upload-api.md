# /avt/test/upload - Nộp bài làm

## **HTTP/1.1 POST** ```/api/test/upload```

* *Permission*: ```everyone```
* *Require Logged In*: ```true```
* *Require Enabled*: ```true```
* *Accept Extension*: ```"pas", "cpp", "c", "pp", "exe", "class", "py", "java"```

### Parameter:

| Field | Method | Type   | Description | Required |
| ----- | ------ | ------ | ----------- | -------- |
| file  | POST   | text   | Tệp tải lên | *        |
| token | POST   | string | API Token   | *        |

### Success 200:

Tải tệp lên thành công.

### 400 Bad request (return code: ```42```):

| Field | Type | Description            |
| ----- | ---- | ---------------------- |
| file  | number  | Kích thước tệp tải lên |
| max   | number  | Kích thước tối đa      |

### Example:

```json
{
    "code":0,
    "status":200,
    "description":"Nộp bài thành công.",
    "user":"admin",
    "data": [],
    "runtime":0.05415487289428711
}
```