### 로그인 요청

`POST /login?code={asdf3421}`

##### Request
query params

`code`

##### Response

200 Ok
```json
{
    "name": "Jeong In Ho",
    "email": "derosatam76@gmail.com",
    "userId": "eNoLJ",
    "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJleHAiOjE2MjA2OTc3MjAsInVzZXJJZCI6ImVOb0xKIn0.Pv8Lfs90B7LRyCqKrob3RGjDtMgAk9ahdB8pRM1MY9Q"
}
```

400 Bad Request
```json
{
    "timestamp": "2021-05-12T08:17:36.148+00:00",
    "status": 400,
    "error": "Bad Request",
    "message": "OAuth 인증에 실패 했습니다.",
    "path": "/login"
}
```

---

### 로그아웃 요청

`GET /logout`

#### Request

header

`Authorization: Bearer {token}`

#### Response

200 Ok

401 Unauthorized
```json
{
    "timestamp": "2021-05-12T08:20:59.720+00:00",
    "status": 401,
    "error": "Unauthorized",
    "message": "유효하지 않은 토큰입니다.",
    "path": "/logout"
}
```

---

### 숙소 검색 요청

`GET /houses`

#### Request

header

``

body

```json
{
  "date": { 
     "start": "date()",
     "end": "date()"
  },
  "charge": {
     "start": 10000,
     "end": 1000000
  },
  "people": {
    "guest(성인 + 어린이)": 3,
    "kid(유아)": 2
  },
  "location": {  // FE는 임의의 초기값
    "Latitude(위도)": 37.566826,
    "longitude(경도)": 126.9786567
  }
}
```

#### Response

200 Ok

```json
[
  { 
    "id": 1,
    "image": url,
    "location": {  // FE는 임의의 초기값
      "Latitude(위도)": 37.566826,
      "longitude(경도)": 126.9786567
    },
    "name": "Specious and Comfortable cozy bouse #4",
    "charge": "15400", // 1박 값만
    "grade": 4.60,
    "review": 270,
    "description": "강남역 5번 출구에서 도보로 이동가능합니다. ...",
    "option": "최대 인원 3명 • 원룸 • 침대 1개 • 욕실 1개 ..."
  }, 
  { 
    "id": 2,
    "image": url,
    "location": {
      "Latitude(위도)": 37.566826,
      "longitude(경도)": 126.9786567
    },
    "name": "Specious and Comfortable cozy bouse #4",
    "charge": "15400", // 1박 값만
    "grade": 4.60,
    "review": 270,
    "description": "강남역 5번 출구에서 도보로 이동가능합니다. ...",
    "option": "최대 인원 3명 • 원룸 • 침대 1개 • 욕실 1개 ..."
  }
]
```

---

### 가격 범위 요청 (그래프를 그리기 위한)

`GET /houses/charges`

#### Request

header

``

body

```json
{
  "date": { 
     "start": "date()",
     "end": "date()"
  },
  "location": {
    "Latitude(위도)": 37.566826,
    "longitude(경도)": 126.9786567
  }
}
```

#### Response

200 Ok

```json
[
  1000, 1000, 1020, 2000, ..., 100000
]
```

---

### 숙소 예약 페이지 요청

`GET /houses/{id}`

#### Request

query string

`id`

body

``

#### Response

200 Ok

```json
{
  "charge": 71466,
  "fee": {
    "cleaning": 25996,
    "service": 182468,
  },
  "discount": 4
}
```

---

### 숙소 검색 요청

``

#### Request

header

``

body

``

#### Response

200 Ok



