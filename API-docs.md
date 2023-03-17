# 📚 콜라보, 쉐어 관련 API

## 이벤트 전체 조회 & 필터링 조회
* URL

   `/api/v1/events`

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


## 이벤트 글 등록
* URL

   `/api/v1/events`

* Method
  
   `POST` 

* Header Parameter

|Parameter|Description|Required or Optional|Default Value|Type|
|:---:|:---:|:---:|:---:|:---:|
|authorization|서버에서 발급한 access Token|Required|X|String|
  
* **Request**

   `content-Type : application/json`

```JSON
{			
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
  * **Code:** 201 <br />
  *  **Response Body:** 

```JSON
{
    "status": 201,
    "message": "이벤트 등록 성공",
    "data": {
        "id": 38,
        "profile": {
            "id": 13,
            "name": "1MILLION",
            "imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg"
        },
        "type": "콜라보",
        "title": "저희 팀과 함께해요!",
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


## 이벤트 글 수정
* URL

   `/api/v1/events`

* Method
  
   `PATCH` 

* Header Parameter

|Parameter|Description|Required or Optional|Default Value|Type|
|:---:|:---:|:---:|:---:|:---:|
|authorization|서버에서 발급한 access Token|Required|X|String|

* **Request**

   `content-Type : application/json`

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

## 이벤트 글 조회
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


## 이벤트 글 삭제
* URL

   `/api/v1/events/{eventId}`

* Method
  
   `DELETE` 

* Header Parameter

|Parameter|Description|Required or Optional|Default Value|Type|
|:---:|:---:|:---:|:---:|:---:|
|authorization|서버에서 발급한 access Token|Required|X|String|
  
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

## 이벤트 조기 마감
* URL

   `/api/v1/events/deadline`

* Method
  
   `PATCH` 
  
* Header Parameter

|Parameter|Description|Required or Optional|Default Value|Type|
|:---:|:---:|:---:|:---:|:---:|
|authorization|서버에서 발급한 access Token|Required|X|String|

* **Request**

   `content-Type : application/json`

```JSON
{			
      "eventId": "이벤트 글 Id", 
}
```

* **Success Response:**
  * **Code:** 200 <br />
  *  **Response Body:** 

```JSON
{
    "status": 200,
    "message": "해당 이벤트를 조기 마감하였습니다."
}
```

# 📚 콜라보, 쉐어 매칭 관련 API

