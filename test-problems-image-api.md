# /test/problems/image - Lấy ảnh đính kèm của đề

## **HTTP/1.1 GET** ```/api/test/problems/image```

* *Permission*: ```everyone```
* *Require Logged In*: ```false```
* *Content-type*: ```image```

### Parameter:

| Field | Method | Type   | Description | Required |
| ----- | ------ | ------ | ----------- | -------- |
| id    | GET    | string | ID đề       | *        |

### Success 200:

If exist, return problems image, otherwise return default image.