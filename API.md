
## 📡 URL

BASE_URL로 대체

### Method
<The request type>

<code>GET</code><code>POST</code><code>PUT</code><code>DELETE</code>

## 직렬별 월별 데이터 조회


<code>BASE_URL/police/202202</code>

- Request <br/>
-- Head <br/>
Method: <code>GET</code> <br/>

ex) __2022-02 경찰직 종합 데이터__
<br/>
```
  {
    "재학생": 150,
    "응시생": 125,
    "과목별평균점수": [{"경찰학":50},{"형사법":50},{"헌법":50}],
    "해당달기준전달평균점수": [{"경찰학":50},{"형사법":50},{"헌법":50}]
    "응시율": 90
    "전달과 비교해서 상위10%의 성적 증감율": "2.2",
    "전달과 비교해서 하위10%의 성적 증감율": "2.2"
  }
```
<br/><br/>
```
<span style="color: #2D3748; background-color: #fff5b1;">수식 및 설명</span>
```




## 직렬별 월별 반별 데이터 조회


<code>BASE_URL/police/202202/1</code>

- Request <br/>
-- Head <br/>
Method: <code>GET</code> <br/>

ex) __2022-02 경찰직1반 데이터__
<br/><br/>
```
 [
  {
    "id": "1",
    "name": "김합격",
    "class": 1,
    "rank": 10,
    "subject": [{"경찰학": 100,"형사법": 100,"헌법": 100}],
    "goal": [{"경찰학": 100,"형사법": 100,"헌법": 100}],
  },
  {
    "id": "2",
    "name": "김군",
    "class": 1,
    "rank": 11,
    "subject": [{"경찰학": 100,"형사법": 100,"헌법": 100}],
    "goal": [{"경찰학": 100,"형사법": 100,"헌법": 100}],
  }
  ...
]
```

<code>BASE_URL/police/202203/2</code> <br/>
- Request <br/>
-- Head <br/>
Method: <code>GET</code> <br/>
ex) __2022-03 경찰직2반 데이터__
```
 [
  {
    "id": "1",
    "name": "김합격",
    "class": 2,
    "rank": 10,
    "subject": [{"경찰학": 100,"형사법": 100,"헌법": 100}],
    "goal": [{"경찰학": 100,"형사법": 100,"헌법": 100}],
  },
  {
    "id": "2",
    "name": "김군",
    "class": 2,
    "rank": 11,
    "subject": [{"경찰학": 100,"형사법": 100,"헌법": 100}],
    "goal": [{"경찰학": 100,"형사법": 100,"헌법": 100}],
  }
  ...
]
```
