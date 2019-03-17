# /test/rank - Lấy dữ liệu bảng xếp hạng

## **HTTP/1.1 POST** ```/api/test/rank```

* *Permission*: ```everyone```
* *Require Logged In*: ```false```

### Success 200:

| Field | Type  | Description      |
| ----- | ----- | ---------------- |
| list  | array | Danh sách bài    |
| rank  | array | Dữ liệu xếp hạng |

#### rank:

| Field    | Type   | Description    |
| -------- | ------ | -------------- |
| list     | array  | Danh sách bài  |
| username | string | Tên người dùng |
| name     | string | Tên            |
| total    | number    | Tổng điểm      |

### Example:

```json
{
    "code": 0,
    "status": 200,
    "description": "Thành công!",
    "user": null,
    "data": {
        "list": [
            "bai1.pas",
            "bai2.pas",
            "bai3.pas",
            "bai4.pas",
        ],
        "rank": [{
            "list": {
                "bai1.pas": 5,
                "bai2.pas": 5,
                "bai3.pas": 5,
                "bai4.pas": 5,
            },
            "username": "std1",
            "name": "Student1",
            "total": 25
        }, {
            "list": {
                "bai1.pas": 0,
                "bai2.pas": 5,
                "bai3.pas": 5,
            },
            "username": "admin",
            "name": "Admin",
            "total": 10
        }]
    },
    "runtime": 0.0068700313568115234
}
```