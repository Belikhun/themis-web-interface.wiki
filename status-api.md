# /status - Lấy thông tin tình trạng máy chủ

## **HTTP/1.1 GET** ```/api/status```

* *Permission*: ```everyone```
* *Require Logged In*: ```false```

* *Lưu ý:* API này chưa được hoàn thành

### Success 200:

| Field              | Type   | Description |
|--------------------|--------|-------------|
| version            | string | Phiên bản   |
| versionTag         | string |             |
| author             | string |             |
| contestName        | string |             |
| contestDescription | string |             |
| username           | string |             |
| API_TOKEN          | string |             |
| SERVER_LOAD        | int    |             |
| SERVER_SOFTWARE    | string |             |
| SERVER_ADDR        | string |             |
| SERVER_PROTOCOL    | string |             |
| HTTP_USER_AGENT    | string |             |
| REMOTE_ADDR        | string |             |

### Example:

```json
{
    "code": 0,
    "status": 200,
    "description": "Server Normal",
    "user": "belivipro9x99",
    "data": {
        "version": "0.4.1",
        "versionTag": "indev",
        "author": "Belikhun",
        "contestName": "...",
        "contestDescription": "...",
        "username": "...",
        "API_TOKEN": "...",
        "SERVER_LOAD": null,
        "SERVER_SOFTWARE": "Apache",
        "SERVER_ADDR": "::1",
        "SERVER_PROTOCOL": "HTTP\/1.1",
        "HTTP_USER_AGENT": "Mozilla\/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit\/537.36 (KHTML, like Gecko) Chrome\/74.0.3729.131 Safari\/537.36",
        "REMOTE_ADDR": "::1"
    },
    "runtime": 0.005975961685180664
}
```