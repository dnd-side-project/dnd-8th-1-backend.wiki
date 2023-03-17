## 프로필 6개 랜덤 조회
* URL

   `/api/v1/profiles/home`

* Method
  
   `GET` 
  
* **Success Response:**
  * **Code:** 200 <br />
  *  **Response Body:** 

```JSON
{
    "status": 200,
    "message": "프로필 6개 랜덤 조회 성공",
    "data": [
        {
            "id": 13,
            "name": "1MILLION",
            "imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg",
            "type": "댄서"
        },
        {
            "id": 1001,
            "name": "HANWA",
            "imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg",
            "type": "댄서"
        },
        {
            "id": 1003,
            "name": "DORIS",
            "imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg",
            "type": "댄서"
        },
        {
            "id": 1006,
            "name": "프라우드먼",
            "imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg",
            "type": "댄스팀"
        },
        {
            "id": 67,
            "name": "손진영이",
            "imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg",
            "type": "댄서"
        },
        {
            "id": 1005,
            "name": "훅",
            "imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg",
            "type": "댄스팀"
        }
    ]
}           
```


## 다른 사용자의 프로필 상세 조회
* URL

   `/api/v1/profiles/{memberId}`

* Method
  
   `GET`

* **Success Response:**
  * **Code:** 201 <br />
  *  **Response Body:** 

```JSON
{
    "status": 200,
    "message": "프로필 상세 조회 성공",
    "data": {
        "id": 1006,
        "name": "루이",
        "email": "rouisbitton@gmail.com",
        "imgUrl": "https://lh3.googleusercontent.com/a/AGNmyxYu491qWIU1A6-1y9AqTtLTfKswd-3JZyar0l5HPA=s96-c",
        "profile": {
            "id": 1006,
            "type": "댄스팀",
            "name": "프라우드먼",
            "imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg",
            "location": "울산",
            "genres": [],
            "careerStartDate": "2020-03-26",
            "description": "'프라우드먼'라는 이름으로 활동하고 있는 저희 댄스팀은 6명의 멤버로 구성되어 있습니다. K-pop, 힙합, 락 등 다양한 음악에 맞춰 다채로운 무대를 선보입니다. 무대 위에서의 퍼포먼스는 물론이고, 음악과 무대 디자인, 영상 등 전반적인 공연 구성도 완벽합니다. 국내외 다양한 공연장에서 활동하며, 매년 많은 팬들이 기다리는 단독 콘서트도 열고 있습니다.",
            "openChatUrl": "https://open.kakao.com/o/s4SHqsBe",
            "portfolio": {
                "youtube": "https://www.youtube.com/@user-hu8on9zg9f",
                "instagram": "https://www.instagram.com/monika_shin/",
                "tiktok": "https://www.tiktok.com/tag/%EB%AA%A8%EB%8B%88%EC%B9%B4?lang=ko-KR"
            }
        }
    }
}
```


## 프로필 등록
* URL

   `/api/v1/events`

* Method
  
   `PATCH` 

* **Request**

   `content-Type : application/json`

|Parameter|Description|Required or Optional|Default Value|Type|
|:---:|:---:|:---:|:---:|:---:|
|Header parameter|authorization|Required|X|String|

```JSON
{			
      "id": "이벤트 글 Id", 
      "title": "저희 팀과 함께해요!", 
      "location": "부산", 
      "type": "콜라보", 
      "imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg", 
      "recruitType": "댄스팀",  
      "description":"상세정보", 
      "recruitCount": 4 ,
      "deadline": "2023-02-15T19:03:45"
}
```

* **Success Response:**
  * **Code:** 200 <br />
  *  **Response Body:** 

```JSON
{
    "status": 200,
    "message": "이벤트 수정 성공",
    "data": {
        "id": 38,
        "profile": {
            "id": 13,
            "name": "1MILLION",
            "imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg"
        },
        "type": "콜라보",
        "title": "우리 팀에 올래?",
        "recruitType": "댄스팀",
        "recruitCount": 4,
        "deadline": "2023-02-15T19:03:45",
        "location": "부산",
        "description": "상세정보",
        "imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg",
        "applied": false
    }
}
```

## 프로필 수정
* URL

   `/api/v1/events/{eventId}`

* Method
  
   `GET` 
  
* Path Variable

|Parameter|Description|Required or Optional|Default Value|Type|
|:---:|:---:|:---:|:---:|:---:|
|eventId|이벤트 글의 고유Id|Required|X|String|

* **Success Response:**
  * **Code:** 200 <br />
  *  **Response Body:** 

```JSON
{
    "status": 200,
    "message": "이벤트 상세 조회 성공",
    "data": {
        "id": 38,
        "profile": {
            "id": 13,
            "name": "1MILLION",
            "imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg"
        },
        "type": "콜라보",
        "title": "우리 팀에 올래?",
        "recruitType": "댄스팀",
        "recruitCount": 4,
        "deadline": "2023-02-15T19:03:45",
        "location": "부산",
        "description": "상세정보",
        "imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg",
        "applied": false
    }
}
```


## 프로필 삭제
* URL

   `/api/v1/events/{eventId}`

* Method
  
   `DELETE` 
  
* Path Variable

|Parameter|Description|Required or Optional|Default Value|Type|
|:---:|:---:|:---:|:---:|:---:|
|eventId|이벤트 글의 고유Id|Required|X|String|

* **Success Response:**
  * **Code:** 200 <br />
  *  **Response Body:** 

```JSON
{
    "status": 200,
    "message": "이벤트 삭제 성공"
}
```
