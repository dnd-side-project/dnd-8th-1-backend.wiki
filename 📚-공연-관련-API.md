## 공연 전체 조회
* URL

   `/api/v1/performances`

* Method
  
   `GET` 

* **Success Response:**
  * **Code:** 200 <br />
  *  **Response Body:** 

```JSON
{
    "status": 200,
    "message": "공연 조회 성공",
    "data": {
        "content": [
            {
                "id": 1006,
                "title": "춤추는 도시, 인천",
                "imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg",
                "startDate": "2023-03-09T01:35:39",
                "genres": [
                    "기타",
                    "스트릿댄스",
                    "락킹"
                ],
                "location": "인천",
                "profile": {
                    "id": 1003,
                    "name": "DORIS",
                    "imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg"
                }
            },
            {
                "id": 1005,
                "title": "댄스컬: 사랑하면 춤을 춰라",
                "imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg",
                "startDate": "2023-03-08T01:29:53",
                "genres": [
                    "힙합",
                    "팝핀",
                    "브레이킹"
                ],
                "location": "대구",
                "profile": {
                    "id": 1002,
                    "name": "SSAMBA",
                    "imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg"
                }
            },
            {
                "id": 1003,
                "title": "다시 돌아온 저스트절크; 스맨파 도전 그 이후",
                "imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg",
                "startDate": "2023-03-06T01:11:13",
                "genres": [
                    "힙합"
                ],
                "location": "부산",
                "profile": {
                    "id": 1006,
                    "name": "프라우드먼",
                    "imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg"
                }
            },
            {
                "id": 1002,
                "title": "훅의 첫 단독 공연",
                "imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg",
                "startDate": "2023-03-04T16:04:05",
                "genres": [
                    "스트릿댄스",
                    "락킹"
                ],
                "location": "서울",
                "profile": {
                    "id": 1005,
                    "name": "훅",
                    "imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg"
                }
            },
            {
                "id": 1001,
                "title": "Beenzino The Tour : with Rachica",
                "imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg",
                "startDate": "2023-03-01T00:59:31",
                "genres": [
                    "힙합"
                ],
                "location": "부산",
                "profile": {
                    "id": 1004,
                    "name": "라치카",
                    "imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg"
                }
            }
        ],
        "numberOfElements": 5,
        "offset": 0,
        "pageNumber": 0,
        "pageSize": 15,
        "totalElements": 5,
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


## 공연 글 등록
* URL

   `/api/v1/performances`

* Method
  
   `POST` 
  
* **Request**

   `content-Type : application/json`

|Parameter|Description|Required or Optional|Default Value|Type|
|:---:|:---:|:---:|:---:|:---:|
|Header parameter|authorization|Required|X|String|

```JSON
{
    "title": "공연제목", 
    "location": "공연지역", 
    "address" : "공연 상세 주소",
    "startDate": "2023-02-15", 
    "startTime" : "2023-02-15T19:03:45", 
    "genres": ["걸스힙합", "팝핀", "왁킹"],
    "imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg",
    "description": "공연상세설명"
}
```

* **Success Response:**
  * **Code:** 201 <br />
  *  **Response Body:** 

```JSON
{
    "status": 201,
    "message": "공연 등록 성공",
    "data": {
        "id": 36,
        "title": "공연제목",
        "imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg",
        "startDate": "2023-02-15",
        "startTime": "2023-02-15T19:03:45",
        "location": "공연지역",
        "genres": [
            "걸스힙합",
            "팝핀",
            "왁킹"
        ],
        "description": "공연상세설명",
        "address": "공연 상세 주소",
        "profile": {
            "id": 13,
            "name": "1MILLION",
            "imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg"
        }
    }
}
```


## 공연 글 수정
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
	"id": "공연 글 Id",
	"title": "공연제목", 
	"imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg", 
	"startDate": "2023-02-15", 
	"startTime" : "2023-02-15T19:03:45", 
	"location": "공연지역", 
	"genres": ["발레", "힙합"],
	"description": "공연상세설명", 
	"address" : "공연 상세 주소"
}
```

* **Success Response:**
  * **Code:** 200 <br />
  *  **Response Body:** 

```JSON
{
    "status": 200,
    "message": "공연 수정 성공",
    "data": {
        "id": 36,
        "title": "공연제목",
        "imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg",
        "startDate": "2023-02-15",
        "startTime": "2023-02-15T19:03:45",
        "location": "공연지역",
        "genres": [
             "발레" ,
             "힙합"
         ],
        "description": "공연상세설명",
        "address": "공연 상세 주소",
        "profile": {
            "id": 13,
            "name": "1MILLION",
            "imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg"
        }
    }
}
```

## 공연 글 조회
* URL

   `/api/v1/events/{performId}`

* Method
  
   `GET` 
  
* Path Variable

|Parameter|Description|Required or Optional|Default Value|Type|
|:---:|:---:|:---:|:---:|:---:|
|performId|공연 글의 고유Id|Required|X|integer|

* **Success Response:**
  * **Code:** 200 <br />
  *  **Response Body:** 

```JSON
{
    "status": 200,
    "message": "공연 상세조회 성공",
    "data": {
        "id": 36,
        "title": "공연제목",
        "imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg",
        "startDate": "2023-02-15",
        "startTime": "2023-02-15T19:03:45",
        "location": "공연지역",
        "genres": [
            "힙합",
            "발레"
        ],
        "description": "공연상세설명",
        "address": "공연 상세 주소",
        "profile": {
            "id": 13,
            "name": "1MILLION",
            "imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg"
        }
    }
}
```


## 공연 글 삭제
* URL

   `/api/v1/events/{performId}`

* Method
  
   `DELETE` 
  
* Path Variable

|Parameter|Description|Required or Optional|Default Value|Type|
|:---:|:---:|:---:|:---:|:---:|
|performId|공연 글의 고유Id|Required|X|String|

* **Success Response:**
  * **Code:** 200 <br />
  *  **Response Body:** 

```JSON
{
    "status": 200,
    "message": "공연 삭제 성공"
}
```

## 공연 글 삭제
* URL

   `/api/v1/performances/{performId}`

* Method
  
   `DELETE` 
  
* Path Variable

|Parameter|Description|Required or Optional|Default Value|Type|
|:---:|:---:|:---:|:---:|:---:|
|performId|공연 글의 고유Id|Required|X|Integer|

* **Success Response:**
  * **Code:** 200 <br />
  *  **Response Body:** 

```JSON
{
    "status": 200,
    "message": "공연 삭제 성공"
}
```


## 공연 팀 이름 검색
* URL

   `/api/v1/performances`

* Method
  
   `GET` 

* Query String

|Parameter|Description|Required or Optional|Default Value|Type|
|:---:|:---:|:---:|:---:|:---:|
|team|공연 주최자 이름 ex)'팀1' 검색, '팀1'이 주최자인 공연 정보가 나옵니다.|Required|X|String|


* **Success Response:**
  * **Code:** 200 <br />
  *  **Response Body:** 

```JSON
{
    "status": 200,
    "message": "팀 이름으로 공연 조회 성공",
    "data": {
        "comming": [
            {
                "id": 33,
                "title": "3월 24일 홍대에서 공연합니다",
                "imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg",
                "startDate": "2023-03-24T00:29:00",
                "genres": [
                    "커버댄스",
                    "힙합"
                ],
                "location": "서울",
                "profile": {
                    "id": 13,
                    "name": "1MILLION",
                    "imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg"
                }
            },
            {
                "id": 34,
                "title": "3월 23일날 공연합니다",
                "imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg",
                "startDate": "2023-03-23T00:00:00",
                "genres": [
                    "힙합"
                ],
                "location": "부산",
                "profile": {
                    "id": 13,
                    "name": "1MILLION",
                    "imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg"
                }
            }
        ],
        "ended": [
            {
                "id": 35,
                "title": "공연제목",
                "imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg",
                "startDate": "2023-02-15T19:03:45",
                "genres": [
                    "걸스힙합",
                    "왁킹",
                    "팝핀"
                ],
                "location": "공연지역",
                "profile": {
                    "id": 13,
                    "name": "1MILLION",
                    "imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg"
                }
            },
            {
                "id": 36,
                "title": "공연제목",
                "imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg",
                "startDate": "2023-02-15T19:03:45",
                "genres": [
                    "힙합",
                    "발레"
                ],
                "location": "공연지역",
                "profile": {
                    "id": 13,
                    "name": "1MILLION",
                    "imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg"
                }
            }
        ]
    }
}
```
