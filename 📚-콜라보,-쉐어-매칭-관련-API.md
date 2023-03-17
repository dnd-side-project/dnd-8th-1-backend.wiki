## 이벤트 지원
* URL

   `/api/v1/events/apply`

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
    "eventId": 40
}
```

* **Success Response:**
  * **Code:** 201 <br />
  *  **Response Body:** 

```JSON
{
    "status": 200,
    "message": "이벤트 매칭 성공"
}
```

## 이벤트 지원 취소
* URL

   `/api/v1/events/{eventId}/cancel-apply`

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
    "message": "이벤트 신청 취소 성공"
}
```

## 이벤트 신청자 리스트 조회
* URL

   `/api/v1/events/{eventId}/applicants`

* Method
  
   `GET` 

* Header Parameter

|Parameter|Description|Required or Optional|Default Value|Type|
|:---:|:---:|:---:|:---:|:---:|
|authorization|서버에서 발급한 access Token|Required|X|String|
  
* **Success Response:**
  * **Code:** 201 <br />
  *  **Response Body:** 

```JSON
{
    "status": 200,
    "message": "신청자 리스트 조회 성공",
    "data": [
        {
            "profile": {
                "id": 13,
                "name": "1MILLION",
                "imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg",
                "description": "저는 춤을 사랑하며, 제 인생의 동반자입니다.\n\n누구나 즐길 수 있는 음악 위에 춤추는걸 좋아합니다.",
                "openChatUrl": "https://open.kakao.com/o/dsfsa232",
                "location": "부산"
            },
            "matched": false
        },
        {
            "profile": {
                "id": 2,
                "name": "무지개고양이",
                "imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg",
                "description": "어서와냥! 우리 무지개 고양이 팀을 소개할게냥!\n\n우리 팀은 전통있는 스트릿 댄스팀으로서, 우리 멤버들은 다양한 스타일의 댄스를 춤추는 전문가들이다냥. 우리는 댄스를 통해 다양한 감정과 메시지를 전달하며, 관객들을 매료시키는 것을 목표로 노력하고 있다냥! \n\n우리 팀의 특징은 고양이들로 구성되어 있다는 것이다냥. 우리 고양이 멤버들은 우아하면서도 경쾌한 춤을 추며, 관객들의 눈길을 끌어내고 있다냥.",
                "openChatUrl": "https://open.kakao.com/o/gv6J6O7e",
                "location": "부산"
            },
            "matched": true
        }
    ]
}
```
## 이벤트 지원자 요청 수락
* URL

   `/api/v1/events/{eventId}/accept`

* Method
  
   `PATCH` 

* Header Parameter

|Parameter|Description|Required or Optional|Default Value|Type|
|:---:|:---:|:---:|:---:|:---:|
|authorization|서버에서 발급한 access Token|Required|X|String|

* Path Variable

|Parameter|Description|Required or Optional|Default Value|Type|
|:---:|:---:|:---:|:---:|:---:|
|eventId|이벤트 글의 고유Id|Required|X|String|

* **Request**

   `content-Type : application/json`

|Parameter|Description|Required or Optional|Default Value|Type|
|:---:|:---:|:---:|:---:|:---:|
|memberId|지원자의 멤버 고유 Id|Required|X|Integer|

```JSON
{
    "memberId" :13
}
```

* **Success Response:**
  * **Code:** 200 <br />
  *  **Response Body:** 

```JSON
{
    "status": 200,
    "message": "신청자 수락 성공"
}
```
