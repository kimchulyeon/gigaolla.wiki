# 🛠 API V2
<br/>

```
{
  msg: "SUCCESS",
  code: "001",
  location: "AOS", 
  result: [{
      // 경찰직
      CLASSES_KEY: "police",  // 직렬
      TOTAL_STUDENT: "150", // 재학생
      CHANGE_TOTAL_STUDENT: "0", // 전달 대비 재학생 수 증감
      TESTED_STUDENT: "140",  // 응시생
      CHANGE_TESTED_STUDENT: "0", // 전달 대비 응시생 수 증감
      THIS_MONTH_AVERAGE: [{TOTAL: "293"},{FIRST_SUBJECT: "95"},{SECOND_SUBJECT: "100"},{THIRD_SUBJECT: "98"}], // 요번 달 과목별 평균
      LAST_MONTH_AVERAGE: [{TOTAL: "293"},{FIRST_SUBJECT: "95"},{SECOND_SUBJECT: "100"},{THIRD_SUBJECT: "98"}],  // 저번 달 과목별 평균
      TOTAL_AVERAGE_SCORE: "295", // 요번 달 모든 과목 합계 평균 점수
      TEST_RATE: "95", // 응시율
      CHANGE_TOPTEN_SCORE: "3", // 상위 10% 전달 대비 성적 증감율
      CHANGE_LOWTEN_SCORE: "-4", //  하위 10% 전달 대비 성적 증감율
      HIGHER_SCORE: [{TOTAL: "293"},{FIRST_SUBJECT: "95"},{SECOND_SUBJECT: "100"},{THIRD_SUBJECT: "98"}], // 요번 달 최고 득점자 
      RANGE: [10,10,10,10,10,10,10,10,10,10], // 점수별 인원 분포
    },
    {
      // 소방직
      CLASSES_KEY: "firefighter",  // 직렬
      TOTAL_STUDENT: "150", // 재학생
      CHANGE_TOTAL_STUDENT: "0", // 전달 대비 재학생 수 증감
      TESTED_STUDENT: "140",  // 응시생
      CHANGE_TESTED_STUDENT: "0", // 전달 대비 응시생 수 증감
      THIS_MONTH_AVERAGE: [{TOTAL: "491"},{FIRST_SUBJECT: "95"},{SECOND_SUBJECT: "100"},{THIRD_SUBJECT: "98"},{FOURTH_SUBJECT: "100"},{FIFTH_SUBJECT: "98"}], // 요번 달 과목별 평균
      LAST_MONTH_AVERAGE: [{TOTAL: "491"},{FIRST_SUBJECT: "95"},{SECOND_SUBJECT: "100"},{THIRD_SUBJECT: "98"},{FOURTH_SUBJECT: "100"},{FIFTH_SUBJECT: "98"}],  // 저번 달 과목별 평균
      TOTAL_AVERAGE_SCORE: "295", // 요번 달 모든 과목 합계 평균 점수
      TEST_RATE: "95", // 응시율
      CHANGE_TOPTEN_SCORE: "3", // 상위 10% 전달 대비 성적 증감율
      CHANGE_LOWTEN_SCORE: "-4", //  하위 10% 전달 대비 성적 증감율
      HIGHER_SCORE: [{TOTAL: "491"},{FIRST_SUBJECT: "95"},{SECOND_SUBJECT: "100"},{THIRD_SUBJECT: "98"},{FOURTH_SUBJECT: "100"},{FIFTH_SUBJECT: "98"}], // 요번 달 최고 득점자 
      RANGE: [10,10,10,10,10,10,10,10,10,10],

      
    },
    {
      // 행정직
      CLASSES_KEY: "admin",  // 직렬
      TOTAL_STUDENT: "150", // 재학생
      CHANGE_TOTAL_STUDENT: "0", // 전달 대비 재학생 수 증감
      TESTED_STUDENT: "140",  // 응시생
      CHANGE_TESTED_STUDENT: "0", // 전달 대비 응시생 수 증감
      THIS_MONTH_AVERAGE: [{TOTAL: "491"},{FIRST_SUBJECT: "95"},{SECOND_SUBJECT: "100"},{THIRD_SUBJECT: "98"},{FOURTH_SUBJECT: "100"},{FIFTH_SUBJECT: "98"}], // 요번 달 과목별 평균
      LAST_MONTH_AVERAGE: [{TOTAL: "491"},{FIRST_SUBJECT: "95"},{SECOND_SUBJECT: "100"},{THIRD_SUBJECT: "98"},{FOURTH_SUBJECT: "100"},{FIFTH_SUBJECT: "98"}],  // 저번 달 과목별 평균
      TOTAL_AVERAGE_SCORE: "295", // 요번 달 모든 과목 합계 평균 점수
      TEST_RATE: "95", // 응시율
      CHANGE_TOPTEN_SCORE: "3", // 상위 10% 전달 대비 성적 증감율
      CHANGE_LOWTEN_SCORE: "-4", //  하위 10% 전달 대비 성적 증감율
      HIGHER_SCORE: [{TOTAL: "491"},{FIRST_SUBJECT: "95"},{SECOND_SUBJECT: "100"},{THIRD_SUBJECT: "98"},{FOURTH_SUBJECT: "100"},{FIFTH_SUBJECT: "98"}], // 요번 달 최고 득점자 
      RANGE: [10,10,10,10,10,10,10,10,10,10],
    }
  ]
}


```


## ✍🏼 COMMENT

#### (1) 쿼리스트링 형식 <br/>
- 2021년 11월 전체 직렬 데이터 열람 시 : __BASE_URL?Month=202111__ <br/>
- 2021년 11월 경찰직 종합 데이터 열람 시 : __BASE_URL?Month=202111&CLASS_KEY=police__
- 2021년 11월 경찰직 1반 데이터 열람 시 : __BASE_URL?Month=202111&CLASS_KEY=police&CLASS=1__

#### (2) RANGE는 점수대별 인원 분포도입니다. 
- [] 배열에 10개의 숫자는 차례대로 0 ~ 9점 대 인원 수, 10 ~ 19점 대 인원 수...90 ~ 100점 대 인원 수를 나타냅니다.

#### (3) CHANGE_TOPTEN_SCORE와 CHANGE_LOWTEN_SCORE는 전달 대비 상위 10%와 하위 10%의 점수 증감율입니다. 
- 상위 10%, 하위 10%를 상위 10명, 하위 10명으로 대체 가능합니다
- 웹사이트 출력하는 달의 학생 성적 순으로 상위 10%의 총 점수를 해당 달 기준 전 달의 상위 10%의 총 점수의 증감율입니다.

#### (4) 각 월별 응시율 데이터만 따로 있는 API 주소 제작 가능할까요?
- 경찰직 종합 매달 응시율 ex) 11월 응시율: '98', 12월 응시율: '97', 1월 응시율: '99' (응시율 단위는 %이지만 숫자만 적힌 문자데이터)
- 경찰직 반별 매달 응시율 ex) 11월 응시율: '98', 12월 응시율: '97', 1월 응시율: '99' (응시율 단위는 %이지만 숫자만 적힌 문자데이터)


#### (5) 모의고사 데이터만 필요합니다