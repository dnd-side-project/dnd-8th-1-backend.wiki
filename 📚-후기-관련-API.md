## 공연 후기 전체 조회
* URL

   `/api/v1/performances/{performId}/reviews`

* Method
  
   `GET` 
  
* Path Variable

|Parameter|Description|Required or Optional|Default Value|Type|
|:---:|:---:|:---:|:---:|:---:|
|performId|상세조회하는 공연글 고유 Id|Required|X|Integer|

* **Success Response:**
  * **Code:** 200 <br />
  *  **Response Body:** 

```JSON
{
    "status": 200,
    "message": "리뷰 조회에 성공했습니다.",
    "data": [
        {
            "reviewId": 27,
            "content": "멋진 공연이었어여~",
            "hasProfile": true,
            "createdDate": "2023-03-04T07:27:52.92434",
            "writer": {
                "id": 13,
                "name": "랄랄"
            }
        },
        {
            "reviewId": 25,
            "content": "저 무대에서는 실력있는 댄서들이 엄청난 퍼포먼스를 선보였어냥. 강렬한 음악과 함께, 그들의 완벽한 싱크로율과 다이내믹한 움직임을 보며 나는 놀라움을 금치 못했어냥.",
            "hasProfile": true,
            "createdDate": "2023-03-04T03:05:26.324066",
            "writer": {
                "id": 2,
                "name": "무지개고양이"
            }
        },
        {
            "reviewId": 1002,
            "content": "이번 공연에서는 댄스 뿐 아니라 노래도 함께 부르는 장면들이 많아서 더욱 즐거웠어요! 또한 무대 연출과 조명, 음향까지 완벽하게 구성돼서 몰입도 높게 즐길 수 있었습니다.",
            "hasProfile": true,
            "createdDate": "2023-03-04T02:03:11",
            "writer": {
                "id": 1001,
                "name": "HANWA"
            }
        },
        {
            "reviewId": 1001,
            "content": "항상 멋진 댄스 퍼포먼스를 보여주는데, 이번 라이브 공연에서도 댄서들의 에너지와 열정이 넘쳤습니다! 무대 위에서 표현하는 감정과 실력, 그리고 팀워크까지 모두 완벽해서 너무 인상 깊었습니다.",
            "hasProfile": true,
            "createdDate": "2023-03-03T02:01:40",
            "writer": {
                "id": 1002,
                "name": "SSAMBA"
            }
        },
        {
            "reviewId": 1003,
            "content": "댄서들의 힙합 댄스는 정말 멋있고 힘차게 보여서 끝까지 집중해서 관람했습니다. 또한 각각의 댄서들이 팀워크를 통해 하나로 통합되어서 쇼를 완성하는 모습이 인상적이었습니다.",
            "hasProfile": true,
            "createdDate": "2023-03-02T02:03:41",
            "writer": {
                "id": 1003,
                "name": "DORIS"
            }
        }
    ]
}          
```


## 공연 후기 등록
* URL

   `/api/v1/performances/{performId}/reviews`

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
	"review": "랄라라라라"
}
```

* **Success Response:**
  * **Code:** 201 <br />
  *  **Response Body:** 

```JSON
{
    "status": 201,
    "message": "리뷰가 성공적으로 등록되었습니다.",
    "data": [
        {
            "reviewId": 29,// 등록된 후기글
            "content": "랄라라라라",
            "hasProfile": true,
            "createdDate": "2023-03-17T16:22:49.290256",
            "writer": {
                "id": 13,
                "name": "랄랄"
            }
        },
        {
            "reviewId": 27,
            "content": "멋진 공연이었어여~",
            "hasProfile": true,
            "createdDate": "2023-03-04T07:27:52.92434",
            "writer": {
                "id": 13,
                "name": "랄랄"
            }
        },
        {
            "reviewId": 25,
            "content": "저 무대에서는 실력있는 댄서들이 엄청난 퍼포먼스를 선보였어냥. 강렬한 음악과 함께, 그들의 완벽한 싱크로율과 다이내믹한 움직임을 보며 나는 놀라움을 금치 못했어냥.",
            "hasProfile": true,
            "createdDate": "2023-03-04T03:05:26.324066",
            "writer": {
                "id": 2,
                "name": "무지개고양이"
            }
        },
        {
            "reviewId": 1002,
            "content": "이번 공연에서는 댄스 뿐 아니라 노래도 함께 부르는 장면들이 많아서 더욱 즐거웠어요! 또한 무대 연출과 조명, 음향까지 완벽하게 구성돼서 몰입도 높게 즐길 수 있었습니다.",
            "hasProfile": true,
            "createdDate": "2023-03-04T02:03:11",
            "writer": {
                "id": 1001,
                "name": "HANWA"
            }
        },
        {
            "reviewId": 1001,
            "content": "항상 멋진 댄스 퍼포먼스를 보여주는데, 이번 라이브 공연에서도 댄서들의 에너지와 열정이 넘쳤습니다! 무대 위에서 표현하는 감정과 실력, 그리고 팀워크까지 모두 완벽해서 너무 인상 깊었습니다.",
            "hasProfile": true,
            "createdDate": "2023-03-03T02:01:40",
            "writer": {
                "id": 1002,
                "name": "SSAMBA"
            }
        },
        {
            "reviewId": 1003,
            "content": "댄서들의 힙합 댄스는 정말 멋있고 힘차게 보여서 끝까지 집중해서 관람했습니다. 또한 각각의 댄서들이 팀워크를 통해 하나로 통합되어서 쇼를 완성하는 모습이 인상적이었습니다.",
            "hasProfile": true,
            "createdDate": "2023-03-02T02:03:41",
            "writer": {
                "id": 1003,
                "name": "DORIS"
            }
        }
    ]
}
```


## 후기 수정
* URL

   `/api/v1/performances/reviews`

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
    "id": 29,
    "review": "시간이 가는 줄도 모르고 빠져들었어요"
}
```

* **Success Response:**
  * **Code:** 200 <br />
  *  **Response Body:** 

```JSON
{
    "status": 200,
    "message": "리뷰가 성공적으로 수정되었습니다.",
    "data": {
        "reviewId": 29,
        "content": "시간이 가는 줄도 모르고 빠져들었어요",
        "hasProfile": true,
        "createdDate": "2023-03-17T16:22:49.290256",
        "writer": {
            "id": 13,
            "name": "랄랄"
        }
    }
}
```

## 후기 삭제
* URL

   `/api/v1/performances/reviews/{reviewId}`

* Method
  
   `DELETE` 

* Header Parameter

|Parameter|Description|Required or Optional|Default Value|Type|
|:---:|:---:|:---:|:---:|:---:|
|authorization|서버에서 발급한 access Token|Required|X|String|
  
* Path Variable

|Parameter|Description|Required or Optional|Default Value|Type|
|:---:|:---:|:---:|:---:|:---:|
|reviewId|후기의 고유Id|Required|X|String|

* **Success Response:**
  * **Code:** 200 <br />
  *  **Response Body:** 

```JSON
{
    "status": 200,
    "message": "리뷰가 성공적으로 삭제되었습니다."
}
```

## 최근 등록된 후기 랜덤 6개 조회
* URL

   `/api/v1/performances/recent/reviews`

* Method
  
   `GET` 

* **Success Response:**
  * **Code:** 200 <br />
  *  **Response Body:** 

```JSON
{
    "status": 200,
    "message": "최근 리뷰 조회에 성공했습니다.",
    "data": [
        {
            "reviewId": 30,
            "content": "랄라라라라",
            "hasProfile": true,
            "createdDate": "2023-03-17T16:39:00.18834",
            "writer": {
                "id": 13,
                "name": "랄랄"
            },
            "performance": {
                "id": 38,
                "title": "엄청난 퍼포먼스, 시선을 사로잡는 화려함",
                "imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg"
            }
        },
        {
            "reviewId": 28,
            "content": "너와 나의 연결고리",
            "hasProfile": true,
            "createdDate": "2023-03-08T20:25:39.716997",
            "writer": {
                "id": 13,
                "name": "랄랄"
            },
            "performance": {
                "id": 32,
                "title": "3월 6일날 공연합니다!",
                "imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg"
            }
        },
        {
            "reviewId": 27,
            "content": "멋진 공연이었어여~",
            "hasProfile": true,
            "createdDate": "2023-03-04T07:27:52.92434",
            "writer": {
                "id": 13,
                "name": "랄랄"
            },
            "performance": {
                "id": 1001,
                "title": "Beenzino The Tour : with Rachica",
                "imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg"
            }
        },
        {
            "reviewId": 25,
            "content": "저 무대에서는 실력있는 댄서들이 엄청난 퍼포먼스를 선보였어냥. 강렬한 음악과 함께, 그들의 완벽한 싱크로율과 다이내믹한 움직임을 보며 나는 놀라움을 금치 못했어냥.",
            "hasProfile": true,
            "createdDate": "2023-03-04T03:05:26.324066",
            "writer": {
                "id": 2,
                "name": "무지개고양이"
            },
            "performance": {
                "id": 1001,
                "title": "Beenzino The Tour : with Rachica",
                "imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg"
            }
        },
        {
            "reviewId": 1004,
            "content": "정말 최고의 공연이였습니다. 카메라로 계속 찍는다고 정신이 없었어요!! 그만큼 인상 깊었던 공연이였습니다.",
            "hasProfile": true,
            "createdDate": "2023-03-04T03:03:41",
            "writer": {
                "id": 1001,
                "name": "HANWA"
            },
            "performance": {
                "id": 1007,
                "title": "이번 공연 쉽지 않다!",
                "imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg"
            }
        },
        {
            "reviewId": 1005,
            "content": "댄서분들의 실력은 정말 뛰어나요!! 공연 시간 끝나는줄 모르고 즐겼어요!!",
            "hasProfile": true,
            "createdDate": "2023-03-04T03:02:41",
            "writer": {
                "id": 1002,
                "name": "SSAMBA"
            },
            "performance": {
                "id": 1008,
                "title": "재치있는 무대로 준비했습니다!",
                "imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg"
            }
        },
        {
            "reviewId": 1002,
            "content": "이번 공연에서는 댄스 뿐 아니라 노래도 함께 부르는 장면들이 많아서 더욱 즐거웠어요! 또한 무대 연출과 조명, 음향까지 완벽하게 구성돼서 몰입도 높게 즐길 수 있었습니다.",
            "hasProfile": true,
            "createdDate": "2023-03-04T02:03:11",
            "writer": {
                "id": 1001,
                "name": "HANWA"
            },
            "performance": {
                "id": 1001,
                "title": "Beenzino The Tour : with Rachica",
                "imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg"
            }
        },
        {
            "reviewId": 1001,
            "content": "항상 멋진 댄스 퍼포먼스를 보여주는데, 이번 라이브 공연에서도 댄서들의 에너지와 열정이 넘쳤습니다! 무대 위에서 표현하는 감정과 실력, 그리고 팀워크까지 모두 완벽해서 너무 인상 깊었습니다.",
            "hasProfile": true,
            "createdDate": "2023-03-03T02:01:40",
            "writer": {
                "id": 1002,
                "name": "SSAMBA"
            },
            "performance": {
                "id": 1001,
                "title": "Beenzino The Tour : with Rachica",
                "imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg"
            }
        },
        {
            "reviewId": 1006,
            "content": "지금까지 봤던 댄스는 차원이 다른 댄스였다!! 사랑해요~",
            "hasProfile": true,
            "createdDate": "2023-03-02T05:03:41",
            "writer": {
                "id": 1003,
                "name": "DORIS"
            },
            "performance": {
                "id": 1009,
                "title": "꽃 같은 아름다움을 선사하는 공연!",
                "imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg"
            }
        },
        {
            "reviewId": 1003,
            "content": "댄서들의 힙합 댄스는 정말 멋있고 힘차게 보여서 끝까지 집중해서 관람했습니다. 또한 각각의 댄서들이 팀워크를 통해 하나로 통합되어서 쇼를 완성하는 모습이 인상적이었습니다.",
            "hasProfile": true,
            "createdDate": "2023-03-02T02:03:41",
            "writer": {
                "id": 1003,
                "name": "DORIS"
            },
            "performance": {
                "id": 1001,
                "title": "Beenzino The Tour : with Rachica",
                "imgUrl": "https://www.culture.go.kr/upload/rdf/22/07/show_2022071814552019267.jpg"
            }
        }
    ]
}
```
