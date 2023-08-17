## 서비스명 : 수질정보에 따른 해수욕장 추천 웹플랫폼
    1. 주제 - 해수욕장의 수질 상태를 체크하고, 사용자들에게 안전한 해수욕장을 
       추천하는 데이터 분석 웹 프로젝트
    2. 한줄 소개 - 해수욕장의 수질상태를 확인하고, 신뢰할 수 있는 해수욕장을 
       찾아봅니다

## 팀구성원과 역할
이창근
김용우 
이혜빈
박현진
이도은
임재홍

## 서비스 설명 :
    1. 기획의도 해수욕장에서의 휴가 체험을 보다 안전하게 만들기 위해 수질 정보 
    를 제공하고, 사용자들이 정보를 쉽게 접근할 수 있도록 합니다.
    2. 웹 서비스 기능 :
         메인 기능 : 
             해수욕장 검색 : 지도 기반 검색으로 주변 해수욕장을 확인할 수 있습니다.
             수질 정보 제공 :  지역을 선택하면 해당 지역 해수욕장의 수질 정보를 표시하며
             수질 지표의 해석을 제공합니다.
             해수욕장 평가 : 사용자들의 리뷰와 평가를 바탕으로 각 해수욕장 평가
             추천 시스템 : 위치 정보와 수질 정보 바탕으로 안전한 해수욕장 추천

         서브 기능 : 
             알림 기능 : 선택한 해수욕장의 수질 상태 변화에 대한 알림을 받을 
             수 있습니다.(미정)

## 프로젝트 구성:
### 백엔드 
└── back
    ├── index.ts
    ├── logs
    │   ├── 2023-08-15.exception.log
    │   ├── error
    │   │   ├── 2023-08-15.error.log
    │   │   ├── 2023-08-16.error.log
    │   │   ├── 2023-08-17.error.log
    │   │   └── 2023-08-18.error.log
    │   ├── http
    │   │   ├── 2023-08-15.http.log
    │   │   ├── 2023-08-16.http.log
    │   │   ├── 2023-08-17.http.log
    │   │   └── 2023-08-18.http.log
    │   └── info
    │       ├── 2023-08-15.info.log
    │       ├── 2023-08-16.info.log
    │       ├── 2023-08-17.info.log
    │       └── 2023-08-18.info.log
    ├── package-lock.json
    ├── package.json
    ├── src
    │   ├── app.ts
    │   ├── config
    │   │   ├── logger.ts
    │   │   └── passport.ts
    │   ├── controllers
    │   │   ├── beachController.js
    │   │   ├── reviewController.ts
    │   │   └── userController.ts
    │   ├── db
    │   │   ├── index.ts
    │   │   ├── models
    │   │   │   ├── Beach.js
    │   │   │   ├── Review.ts
    │   │   │   └── User.ts
    │   │   └── schemas
    │   │       ├── beach.js
    │   │       ├── beachSchema.js
    │   │       ├── reviewSchema.ts
    │   │       └── userSchema.ts
    │   ├── express.d.ts
    │   ├── interfaces
    │   │   └── review.ts
    │   ├── middlewares
    │   │   ├── authenticateJwt.ts
    │   │   ├── authenticateLocal.ts
    │   │   ├── errorMiddleware.js
    │   │   └── uploadMiddleware.js
    │   ├── routes
    │   │   ├── authRouter.ts
    │   │   ├── beachRouter.js
    │   │   ├── reviewRouter.ts
    │   │   └── userRouter.ts
    │   ├── services
    │   │   ├── authenticateService.js
    │   │   ├── beachService.js
    │   │   ├── reviewService.ts
    │   │   └── userService.ts
    │   ├── swagger
    │   │   ├── authSwagger.ts
    │   │   ├── reviewSwagger.ts
    │   │   ├── swagger.ts
    │   │   └── userSwagger.ts
    │   ├── types
    │   │   ├── index.d.ts
    │   │   └── user.ts
    │   └── utils
    │       ├── gittest
    │       ├── uploads
    │       │   └── storage.js
    │       └── validators
    │           ├── reviewValidator.ts
    │           └── userValidator.ts
    ├── tsconfig.json
    └── yarn.lock

### 프론트 
└── front
    ├── README.md
    ├── package-lock.json
    ├── package.json
    ├── public
    │   ├── index.html
    │   └── manifest.json
    ├── src
    │   ├── Api.js
    │   ├── App.js
    │   ├── App.scss
    │   ├── Reducer.js
    │   ├── components
    │   │   ├── Avatar.js
    │   │   ├── Buttons.js
    │   │   ├── Footer.js
    │   │   ├── History.js
    │   │   ├── Map.js
    │   │   ├── ModalWrapper.js
    │   │   ├── NavBar.js
    │   │   ├── ReviewCard.js
    │   │   └── SearchBar.js
    │   ├── index.js
    │   └── pages
    │       ├── Login.js
    │       ├── Main.js
    │       ├── MyProfile.js
    │       ├── Network.js
    │       ├── Profile.js
    │       ├── Search.js
    │       └── SignUp.js
    └── yarn.lock


## 와이어 프레임:
![image](uploads/876e5f05bab9dafa18b32c7446a01d2f/image.png)

## 스토리보드:
(추가예정)

## 시나리오:
    1. 사용자가 메인 페이지에 접속합니다.
    2. 지도에서 지역을 선택합니다.
    3. 선택한 해수욕장의 수질 정보와 해석된 지표를 확인합니다.
    4. 다른 사용자들의 리뷰와 평가를 참고하여 해당 해수욕장의 평가를 확인합니 
       다.
    5. 필요에 따라 수질 변화에 대한 정보를 받습니다.
    6. 개인화된 추천을 받아 안전하고 만족스러운 휴가를 계획할 수 있습니다.