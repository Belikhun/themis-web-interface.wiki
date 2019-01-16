# /test/problems/list - Lấy danh sách đề

## **HTTP/1.1 GET** ```/api/test/problems/list```

* *Permission*: ```everyone```
* *Require Logged In*: ```false```

### Success 200:

| Field | Type   | Description              |
| ----- | ------ | ------------------------ |
| id    | string | ID đề                    |
| name  | string | Tên đề                   |
| point | number | Điểm đề                  |
| image | string | Đường dẫn tới ảnh của đề |

###Example:
```json
{
	"code": 0,
	"status": 200,
	"description": "Success!",
	"user": null,
	"data": [
		{
			"id": "bai1",
			"name": "Ước Số",
			"point": "10",
			"image": "\/api\/test\/problems\/image?id=bai1"
		},
		{
			"id": "bai2",
			"name": "Số Hoàn Chỉnh",
			"point": 10,
			"image": "\/api\/test\/problems\/image?id=bai2"
		},
		{
			"id": "bai3",
			"name": "Số nguyên tố",
			"point": "10",
			"image": "\/api\/test\/problems\/image?id=bai3"
		},
		{
			"id": "bai4",
			"name": "Dãy số nguyên tố",
			"point": "10",
			"image": "\/api\/test\/problems\/image?id=bai4"
		}
	],
	"runtime": 0.0038559436798095703
}
```