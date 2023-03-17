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

* Path Variable

|Parameter|Description|Required or Optional|Default Value|Type|
|:---:|:---:|:---:|:---:|:---:|
|memberId|프로필을 가지는 member의 고유 Id|Required|X|Integer|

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

   `/api/v1/profiles`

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
	"name": "랄랄", 
	"location": "부산", 
	"type": "댄서", 
	"imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg", 
        "genres": ["발레", "힙합"],
	"description":"저는 춤을 사랑하며, 제 인생의 동반자입니다. 누구나 즐길 수 있는 음악 위에 춤추는걸 좋아합니다.", 
	"openChatUrl": "lsh8155@naver.com",
        "portfolio": {
           "youtube": null,
           "tiktok": null,
           "instagram": null
        },
	"careerStartDate": "2023-02-15"
}
```

* **Success Response:**
  * **Code:** 201 <br />
  *  **Response Body:** 

```JSON
{
    "status": 201,
    "message": "프로필 등록 성공",
    "data": {
        "id": 13,
        "type": "댄서",
        "name": "랄랄",
        "imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg",
        "location": "부산",
        "genres": [
            "힙합",
            "발레"
        ],
        "careerStartDate": "2023-02-15",
        "description": "저는 춤을 사랑하며, 제 인생의 동반자입니다. 누구나 즐길 수 있는 음악 위에 춤추는걸 좋아합니다.",
        "openChatUrl": "lsh8155@naver.com",
        "portfolio": {
            "youtube": null,
            "instagram": null,
            "tiktok": null
        }
    }
}
```

## 프로필 수정
* URL

   `/api/v1/profiles`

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
    "id": 13,
    "name": "soso", 
    "location": "부산", 
    "type": "댄스팀", 
    "imgUrl": "lsh815@naver.com", 
    "genres": ["왁킹", "힙합"],
    "description": "저는 춤을 사랑하며, 제 인생의 동반자입니다. 누구나 즐길 수 있는 음악 위에 춤추는걸 좋아합니다.", 
    "openChatUrl": "lsh81ft55@naverffff.com",
    "portfolio": {
        "youtube": null,
        "instagram": null,
        "tiktok": null
    },
    "careerStartDate": "2023-02-15"
}
```

* **Success Response:**
  * **Code:** 200 <br />
  *  **Response Body:** 

```JSON
{
    "status": 200,
    "message": "프로필 수정 성공",
    "data": {
        "id": 13,
        "type": "댄스팀",
        "name": "soso",
        "imgUrl": "lsh815@naver.com",
        "location": "부산",
        "genres": [
            "왁킹",
            "힙합"
        ],
        "careerStartDate": "2023-02-15",
        "description": "저는 춤을 사랑하며, 제 인생의 동반자입니다. 누구나 즐길 수 있는 음악 위에 춤추는걸 좋아합니다.",
        "openChatUrl": "lsh81ft55@naverffff.com",
        "portfolio": {
            "youtube": null,
            "instagram": null,
            "tiktok": null
        }
    }
}
```


## 프로필 삭제
* URL

   `/api/v1/profiles`

* Method
  
   `DELETE` 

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
    "message": "프로필 삭제 성공"
}
```
