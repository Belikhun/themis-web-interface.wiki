# /test/viewlog - Xem tệp nhật ký

## **HTTP/1.1 GET** ```/api/test/viewlog```

* *Permission*: ```everyone```
* *Require Logged In*: ```true```

### Parameter:

| Field | Method | Type   | Description | Required |
| ----- | ------ | ------ | ----------- | -------- |
| f     | GET    | string | Tên tệp     | *        |

### Success 200:

- **Type**: array
- **Description**: chứa các dòng trong tệp nhật ký.

### Example:

```json
{
	"code": 0,
	"status": 200,
	"description": "Thành công!",
	"user": "admin",
	"data": [
		"﻿admin‣bai2: 5,00",
		"bai2.pas",
		"Dịch thành công",
		"",
		"admin‣bai2‣test1: 0,25",
		"Thời gian ≈ 0,077417080 giây",
		"Kết quả khớp đáp án!",
		"admin‣bai2‣test10: 0,25",
		"Thời gian ≈ 0,100728298 giây",
		"Kết quả khớp đáp án!",
	],
	"runtime": 0.001689910888671875
}
```