## 이벤트 지원
* URL

   `/api/v1/events/apply`

* Method
  
   `POST` 
  
* **Request**

   `content-Type : application/json`

|Parameter|Description|Required or Optional|Default Value|Type|
|:---:|:---:|:---:|:---:|:---:|
|Header parameter|authorization|Required|X|String|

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
## 이벤트 신청자 리스트 조회
## 이벤트 지원자 요청 수락