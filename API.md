#  🛠 API

## 📡 URL

BASE_URL로 대체

### Method
<The request type>

<code>GET</code><code>POST</code><code>PUT</code><code>DELETE</code>

## 직렬별 월별 데이터 조회


<code>BASE_URL/police/202202</code>

- Request
-- Head
Method: GET

2022-02 데이터
```
  {
    "재학생": "150",
    "응시생": "125",
    "과목별평균점수": [{"경찰학":50},{"형사법":50},{"헌법":50}],
    "해당달기준전달평균점수": [{"경찰학":50},{"형사법":50},{"헌법":50}]
    "응시율": "90"
    "전달과 비교해서 상위10%의 성적 증감율": "2.2",
    "전달과 비교해서 하위10%의 성적 증감율": "2.2"
  }
```
