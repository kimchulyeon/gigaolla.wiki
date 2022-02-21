# 🛠 API V2
<br/>

```
{
  Month: "202111"
  msg: "SUCCESS",
  code: "001",
  location: "AOS",
  count: 3,
  test: "정규 모의고사"  
  result: [{
      // 경찰직
      CLASS_KEY: "경찰직",  // 직렬
      TOTAL_STUDENT: "150", // 재학생
      TESTED_STUDENT: "140",  // 응시생
      AVERAGE_PER_SUBJECT: [{"경찰학": 50},{"형사법": 70},{"헌법": 75}], // 요번 달 과목별 평균
      LAST_MONTH_AVERAGE: [{"경찰학": 55},{"형사법": 40},{"헌법": 80}],  // 저번 달 과목별 평균
      TOTAL_AVERAGE_SCORE: "295", // 요번 달 평균 총 합계 점수
      TEST_RATE: "95", // 응시율
      TOP_RANK: "3", // 상위 10% 전달 대비 성적 증감율
      LOW_RANK: "-4", // 상위 10% 전달 대비 성적 증감율
      STUDENT_LIST : [
        { // RANKING순으로 경찰직 총 학생 리스트 (모든 반 학생들 리스트)
          ID: "kingwangzzang",
          NAME: "이성함",
          CLASS: "1",
          RANKING: "1",
          SCORE: [{"경찰학": 90},{"형사법": 70},{"헌법": 75}]
        },
        {
          ID: "future-police123",
          NAME: "김아름",
          CLASS: "2",
          RANKING: "2",
          SCORE: [{"경찰학": 90},{"형사법": 70},{"헌법": 75}]
        },
        {...}
      ]
    },
    {
      // 소방직
      CLASS_KEY: "소방직", //직렬
      TOTAL_STUDENT: "130", // 재학생
      TESTED_STUDENT: "110",// 응시생
      AVERAGE_PER_SUBJECT: [{"소방한국사":50},{"소방영어":70},{"소방행정법":75},{"소방학개론":70},{"소방관계법규":75}], // 요번 달 과목별 평균
      LAST_MONTH_AVERAGE: [{"소방한국사":50},{"소방영어":70},{"소방행정법":75},{"소방학개론":70},{"소방관계법규":75}], // 저번 달 과목별 평균
      TEST_RATE: "95", // 응시율
      TOP_RANK: "3", // 상위 10% 전달 대비 성적 증감율
      LOW_RANK: "-4", // 상위 10% 전달 대비 성적 증감율
      STUDENT_LIST : [{ // RANKING순으로 소방직 총 학생 리스트 (모든 반 학생들 리스트)
        ID: "queen123",
        NAME: "이아름",
        CLASS: "1",
        RANKING: "1",
        SCORE: [{"소방한국사":50},{"소방영어":70},{"소방행정법":75},{"소방학개론":70},{"소방관계법규":75}]
     },
     {
       ID: "future-police123",
       NAME: "김아름",
       CLASS: "2",
       RANKING: "2",
       SCORE: [{"소방한국사":50},{"소방영어":70},{"소방행정법":75},{"소방학개론":70},{"소방관계법규":75}]
    },{...}]
  },
  {
    // 행정직
    CLASS_KEY: "행정직", //직렬
    TOTAL_STUDENT: "120", // 재학생
    TESTED_STUDENT: "100", // 응시생
    AVERAGE_PER_SUBJECT: [{"국어":50},{"영어":70},{"한국사":75},{"행정법":70},{"행정학":75}], // 요번 달 과목별 평균
    LAST_MONTH_AVERAGE: [{"국어":50},{"영어":70},{"한국사":75},{"행정법":70},{"행정학":75}], // 저번 달 과목별 평균
    TEST_RATE: "95", // 응시율
    TOP_RANK: "3", // 상위 10% 전달 대비 성적 증감율
    LOW_RANK: "-4", // 상위 10% 전달 대비 성적 증감율
    STUDENT_LIST : [{ // RANKING순으로 행정직 총 학생 리스트 (모든 반 학생들 리스트)
      ID: "king123",
      NAME: "이나랑",
      CLASS: "1",
      RANKING: "1",
      SCORE: [{"국어":50},{"영어":70},{"한국사":75},{"행정법":70},{"행정학":75}]
    },
     {
       ID: "future321",
       NAME: "김우성",
       CLASS: "2",
       RANKING: "2",
       SCORE: [{"국어":50},{"영어":70},{"한국사":75},{"행정법":70},{"행정학":75}]
    },{...}] 
  }]
}

```


## ✍🏼 COMMENT

#### (1) 쿼리스트링 형식 <br/>
- 2021년 11월 전체 직렬 데이터 열람 시 : __BASE_URL?Month=202111__ <br/>
- 2021년 11월 경찰직 데이터 열람 시 : __BASE_URL?Month=202111&CLASS_KEY=경찰직__
- 2021년 11월 경찰직 1반 데이터 열람 시 : __BASE_URL?Month=202111&CLASS_KEY=경찰직&CLASS=1__
