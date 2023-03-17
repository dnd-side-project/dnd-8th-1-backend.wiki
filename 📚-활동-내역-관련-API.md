## 자신이 작성한 후기 조회
* URL

   `/api/v1/mypage/performances/reviews`

* Method
  
   `GET` 
  
* Header Parameter

|Parameter|Description|Required or Optional|Default Value|Type|
|:---:|:---:|:---:|:---:|:---:|
|authorization|서버에서 발급한 access Token|Required|X|String|

* **Success Response:**
  * **Code:** 200 <br />
  *  **Response Body:** 

```JSON
{
    "status": 200,
    "message": "작성 후기 조회 성공",
    "data": [
        {
            "reviewId": 28,
            "content": "너와 나의 연결고리",
            "createdDate": "2023-03-08T20:25:39.716997",
            "performance": {
                "id": 32,
                "title": "3월 6일날 공연합니다!"
            }
        },
        {
            "reviewId": 27,
            "content": "멋진 공연이었어여~",
            "createdDate": "2023-03-04T07:27:52.92434",
            "performance": {
                "id": 1001,
                "title": "Beenzino The Tour : with Rachica"
            }
        }
    ]
}            
```

## 자신이 작성한 공연 조회
* URL

   `/api/v1/mypage/performances`

* Method
  
   `GET` 
  
* Header Parameter

|Parameter|Description|Required or Optional|Default Value|Type|
|:---:|:---:|:---:|:---:|:---:|
|authorization|서버에서 발급한 access Token|Required|X|String|

* **Success Response:**
  * **Code:** 200 <br />
  *  **Response Body:** 

```JSON
{
    "status": 200,
    "message": "작성한 공연 조회 성공",
    "data": [
        {
            "id": 38,
            "createdDate": "2023-03-17T15:59:30.436992",
            "imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg",
            "title": "엄청난 퍼포먼스, 시선을 사로잡는 화려함",
            "profile": {
                "name": "랄랄"
            }
        },
        {
            "id": 37,
            "createdDate": "2023-03-17T15:58:22.814942",
            "imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg",
            "title": "공연제목",
            "profile": {
                "name": "랄랄"
            }
        }
    ]
}          
```

## 자신이 작성한 이벤트 조회
* URL

   `/api/v1/mypage/events`

* Method
  
   `GET` 
  
* Header Parameter

|Parameter|Description|Required or Optional|Default Value|Type|
|:---:|:---:|:---:|:---:|:---:|
|authorization|서버에서 발급한 access Token|Required|X|String|

* **Success Response:**
  * **Code:** 200 <br />
  *  **Response Body:** 

```JSON
{
    "status": 200,
    "message": "작성 후기 조회 성공",
    "data": [
        {
            "reviewId": 28,
            "content": "너와 나의 연결고리",
            "createdDate": "2023-03-08T20:25:39.716997",
            "performance": {
                "id": 32,
                "title": "3월 6일날 공연합니다!"
            }
        },
        {
            "reviewId": 27,
            "content": "멋진 공연이었어여~",
            "createdDate": "2023-03-04T07:27:52.92434",
            "performance": {
                "id": 1001,
                "title": "Beenzino The Tour : with Rachica"
            }
        }
    ]
}            
```

## 자신이 지원한 이벤트 조회
* URL

   `/api/v1/mypage/events/applications`

* Method
  
   `GET` 
  
* Header Parameter

|Parameter|Description|Required or Optional|Default Value|Type|
|:---:|:---:|:---:|:---:|:---:|
|authorization|서버에서 발급한 access Token|Required|X|String|

* **Success Response:**
  * **Code:** 200 <br />
  *  **Response Body:** 

```JSON
{
    "status": 200,
    "message": "작성 후기 조회 성공",
    "data": [
        {
            "reviewId": 28,
            "content": "너와 나의 연결고리",
            "createdDate": "2023-03-08T20:25:39.716997",
            "performance": {
                "id": 32,
                "title": "3월 6일날 공연합니다!"
            }
        },
        {
            "reviewId": 27,
            "content": "멋진 공연이었어여~",
            "createdDate": "2023-03-04T07:27:52.92434",
            "performance": {
                "id": 1001,
                "title": "Beenzino The Tour : with Rachica"
            }
        }
    ]
}            
```


