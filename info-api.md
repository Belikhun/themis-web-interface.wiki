# /info - Lấy thông tin tài khoản

## **HTTP/1.1 GET** ```/api/info```

* *Permission*: ```everyone```
* *Require Logged In*: ```false```

### Parameter:

| Field | Method | Type   | Description   | Required |
| ----- | ------ | ------ | ------------- | -------- |
| u     | GET    | string | Tên tài khoản | *        |

### Success 200:

| Field    | Type   | Description   |
| -------- | ------ | ------------- |
| id       | string | ID Tài khoản  |
| username | string | Tên tài khoản |
| name     | string | Tên           |

### Example:

```json
{
	"code": 0,
	"status": 200,
	"description": "Thành công!",
	"user": "admin",
	"data": {
		"id": "admin",
		"username": "admin",
		"name": "Admin"
	},
	"runtime": 0.0015490055084228516
}
```