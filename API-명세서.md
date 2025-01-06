## API 명세서 작성 규칙

### 💌 Request 작성 규칙

- 로그인이 필수인 엔드포인트의 경우, 아래와 같이 헤더에 추가되어야 하는 항목을 함께 작성합니다.
- Request Body의 경우, 특별한 형식 없이 전달이 필요한 key-value만 작성합니다.

**Header**

Key | Value
-- | --
Authorization | Bearer {accessToken}
Cookie | refreshToken={refreshToken}


<!-- notionvc: 3466827b-de70-499f-886c-20b635c11d86 -->


---

### 💌 성공 Response 작성 규칙

- 아래 예시와 같은 공통 응답 형식을 따릅니다.
- message의 경우 `API 명칭 + 성공` 형식으로 작성합니다.
  - 예) 자산 정보 불러오기 + 성공
- result에는 클라이언트에서 요청한 데이터가 json 및 list 형태로 작성됩니다.

**특별한 응답 데이터가 없는 경우**
```json
{
  "message": "일반 로그인 성공",
  "result": null
}
```
**응답 데이터가 있는 경우**
```json
{
  "message": "회원 정보 조회 성공",
  "result": {
	"name": "김하나",
	"email": "test@email.com",
	"birthDate": "1999-01-01",
  }
}
```

---

### 💌 에러 Response 작성 규칙

- 에러 응답 역시 공통 응답 형식을 따릅니다.
- 실제 코드 작성 시에는 각 예외 상황에 맞는 ErrorCode Enum을 작성하여 처리합니다.
  - 예) `new CustomException(ErrorCode.USER_NOT_FOUND)`
- 사용가능한 HTTP 상태 코드는 아래의 5가지 코드 중 적절한 하나를 선택하여 처리합니다.

**사용가능한 HTTP Status Code**

Code | Error Message
-- | --
400 | Bad Request
401 | Unauthorized
403 | Forbidden
404 | Not Found
500 | Server Error


<!-- notionvc: fd9436a0-3bc1-420f-a4bf-e8f5e688714d -->

**어디서 어떤 상태 코드를 써야할까?**

- 조회 요청에 대해 find한 값이 없을 때는 `Not found 404`
- 다른 요청에 대해 해당 로직에 필요한 값은 `Bad Request 400` (ex. 삭제하려는 id에 해당하는 토픽이 없음)
- DB 또는 백엔드 로직 상 문제가 발생한 상황이면 `Internal Sever Error 500` (ex. Interceptor, Resolver를 거쳤음에도, null이 아닌 memberId로 회원 조회가 불가능한 경우)
- 토큰 인증 과정에서 문제가 발생한 경우에는 `Unauthorized 401` (ex. 로그아웃된 토큰, 유요하지 않은 토큰)

<br>

---

## 실제 API 명세서

개발 전 Notion으로 필요한 API에 대해 작성한 다음, 추가적으로 Swagger-ui를 활용해 자동화 문서로 관리합니다.

### Notion 명세서
🔗 [Notion 페이지 바로가기](https://selective-metal-489.notion.site/API-12618ad5b14380248e22d39ec959340c?pvs=4)

### Swagger-ui를 통해 관리된 전체 API 목록

![omnm_api](https://github.com/user-attachments/assets/55b70a4e-e10f-4989-8712-2fec3681c0e3)