# /test/problems/remove - Xóa đề

## **HTTP/1.1 POST** ```/api/test/problems/remove```

* *Permission*: ```admin```
* *Require Logged In*: ```true```

### Parameter:

| Field | Method | Type   | Description | Required |
| ----- | ------ | ------ | ----------- | -------- |
| id    | POST   | string | ID đề       | *        |
| token | POST   | string | API Token   | *        |

### Example:
```json
{
    "code": 0,
    "status": 200,
    "description": "Success!",
    "user": "admin",
    "data": [],
    "runtime": 0.05415487289428711
}
```