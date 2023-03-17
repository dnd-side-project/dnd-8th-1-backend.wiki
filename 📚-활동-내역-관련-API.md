## 자신이 작성한 후기 조회
* URL

   `/api/v1/mypage/performances/reviews`

* Method
  
   `GET` 
  
* Query String

|Parameter|Description|Required or Optional|Default Value|Type|
|:---:|:---:|:---:|:---:|:---:|
|location|지역이름 ex)서울, 부산, 광주|Optional|X|String|
|type|콜라보 or 쉐어|Optional|X|String|
|page|0부터 시작|Optional|O|Integer|
|size|페이지네이션 사이즈|Optional|20|Integer|

* **Success Response:**
  * **Code:** 200 <br />
  *  **Response Body:** 

```JSON
{ //데이터가 있는 경우
    "status": 200,
    "message": "이벤트 조회 성공",
    "data": {
        "content": [
            {
                "id": 38,
                "title": "저희 팀과 함께해요!",
                "location": "부산",
                "type": "콜라보",
                "imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg",
                "deadline": "2023-02-15T19:03:45",
                "createdAt": "2023-03-17T11:47:49.216031",
                "profile": {
                    "id": 13,
                    "name": "1MILLION",
                    "imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg"
                }
            },
            {
                "id": 36,
                "title": "3월 15일 함께 콜라보 하실분~",
                "location": "서울",
                "type": "콜라보",
                "imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg",
                "deadline": "2023-03-15T15:00:00",
                "createdAt": "2023-03-04T07:20:20.256283",
                "profile": {
                    "id": 67,
                    "name": "손진영이",
                    "imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg"
                }
            },
            {
                "id": 24,
                "title": "춤에 대한 지식을 공유하고 싶습니다.",
                "location": "제주",
                "type": "쉐어",
                "imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg",
                "deadline": "2023-03-07T15:00:00",
                "createdAt": "2023-03-04T03:08:36.18009",
                "profile": {
                    "id": 13,
                    "name": "1MILLION",
                    "imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg"
                }
            }
        ],
        "numberOfElements": 3,
        "offset": 0,
        "pageNumber": 0,
        "pageSize": 15,
        "totalElements": 3,
        "totalPages": 1
    }
}            
```

```JSON
{ // 데이터가 없는 경우 
      "status": 200,
      "message": "이벤트 조회 성공",
      "content": [],
      "offset": 0,       
      "pageNumber": 0,
      "pageSize": 200,
      "totalPages": 1,
      "totalElements": 5,
      "numberOfElements": 5                   
}
```
