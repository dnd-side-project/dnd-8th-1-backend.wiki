## 콜라보, 쉐어 관련 API
### 이벤트 전체 조회 & 필터링 조회
* URL

   `/api/v1/events`

* Method
  
   `GET` 
  
* Query String

|Parameter|Description|Required or Optional|Default Value|Type|
|:---:|:---:|:---:|:---:|:---:|
|location|지역이름 ex)서울, 부산, 광주|Optional|X|String|
|type|콜라보 or 쉐어|Optional|X|String|
|page|0부터 시작|Optional|O|int|
|size|페이지네이션 사이즈|Optional|20|int|

* **Success Response:**
  * **Code:** 200 <br />
    **Content:** 

```JSON
       { //데이터가 있는 경우
          "status": 200,
          "message": "이벤트 조회 성공",
          "data": {
              "content": [
                  {
                     "id": 1,
                     "title": "title",
                     "location": "부산",
                     "type": "콜라보",
                     "imgUrl": "image_url",
                     "deadline": "2023-03-01T12:00:00",
		     "createdAt" : "2023-03-01T12:00:00",
		     "profile": {
			 "id": "프로필ID",
			 "imgUrl": "프로필이미지",
			 "name": "프로필 댄스팀 이름"
		        }
                  },
                  {
                     "id": 2,
                     "title": "title2",
                     "location": "서울",
                     "type": "콜라보",
                     "imgUrl": "image_url3",
                     "deadline": "2023-04-01T12:00:00",
		     "createdAt" : "2023-03-01T12:00:00",
		     "profile": {
			  "id": "프로필ID",
			  "imgUrl": "프로필이미지",
			  "name": "프로필 댄스팀 이름"
		        }
                  }
                        ],
          "offset": 0,       
	  "pageNumber": 0,
	  "pageSize": 200,
	  "totalPages": 1,
	  "totalElements": 5,
	  "numberOfElements": 5                   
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

## 콜라보, 쉐어 매칭 관련 API
## JWT 토큰 재발급 관련 API
## 멤버 관련 API
## 활동 내역 관련 API
## 공연 관련 API
## 프로필 관련 API
## 후기 관련 API
## S3 관련 API