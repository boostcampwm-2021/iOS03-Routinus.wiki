Routinus의 기획을 고려했을 때 다른 유저가 생성한 챌린지에 참여한다던지, 내가 생성한 챌린지에 다른 사람이 참여하는 경우를 구현하기 위해 서버가 필요했습니다.

그러나 저희는 iOS 4명으로 이루어진 팀이였기에 백엔드에 많은 시간을 투자할 수 없었고, 간편한 Firebase를 사용하기로 했습니다.

이때 저희는 Swift Package Manager를 통해 Firebase SDK를 프로젝트에 추가했습니다.

Google 레퍼런스에서 안내하는 방식이 SPM이였고, 별다른 방법이 써있지 않았기 때문에 자연스럽게 SDK를 사용하게 되었습니다.

<img width="600" alt="" src="https://user-images.githubusercontent.com/20144453/144704194-ec6b6eb7-81e9-4695-88e3-d4c220118cfa.png">

## 너무너무너무너무 오래 걸리는 빌드

SDK를 추가하고, 레퍼런스에서 안내하는 방법대로 진행하니 어려운 점은 없었습니다.

다만, 빌드 속도가 너무 오래걸리는 문제가 있었습니다.

<img width="300" alt="" src="https://user-images.githubusercontent.com/20144453/144704252-72dd5ef6-88f0-4079-a4f8-204abc973f28.png">

빌드 파일은 1700개가 넘었고, 최초 빌드 시간은 M1 맥북 기준 90초 였습니다.

(4명 모두 인텔 맥을 쓰는 저희는 더욱 체감이 심했습니다 😭)

## Rest API로 변경

때문에 다른 방안을 찾아보았고, 논의 끝에 Rest API 방식으로 변경하였습니다.

<img width="600" alt="" src="https://user-images.githubusercontent.com/20144453/144704377-cc5d3c30-9df1-4dcd-9303-dd910f8a276d.png">

## 고생했던 부분

편리한 SDK 방식과 다르게 Rest API 방식은 신경써야할 부분이 많았습니다.

### 좀 더 raw한 데이터를 처리하기 위해 DTO 수정

<img width="500" alt="" src="https://user-images.githubusercontent.com/20144453/144704524-3be7ace6-ea03-407f-981f-1048b372ed93.png">

<br>

<img width="300" alt="" src="https://user-images.githubusercontent.com/20144453/144704540-3cd46dac-1a58-451b-b5fa-733b1002837b.png">

<img width="400" alt="" src="https://user-images.githubusercontent.com/20144453/144704895-8f1a408f-5aa2-4fb1-bbb6-ceb7c2d041e0.png">

### 원하는 파라미터를 전달하기 위해 StructuredQuery 사용

어렵지 않은 쿼리임에도 불구하고, StructuredQuery의 문법을 학습하는데 시간이 더 소요되었습니다.

<img width="600" alt="" src="https://user-images.githubusercontent.com/20144453/144704640-1404c569-673a-445a-b77d-0c8521201e83.png">

### URLSession을 사용하기 때문에 Result 타입으로 예외 처리

## 결과

하지만, 고생 끝에 RestAPI로 변경하고나니 빌드 속도가 1/10 수준으로 줄어들었습니다 !!

(배포 시 아카이빙은 다른 팀원이 해주셨는데, 아키이빙 속도도 눈에 띄게 빨라졌다고 하네요)

<img width="300" alt="" src="https://user-images.githubusercontent.com/20144453/144704699-b2244176-0f0d-455a-91c9-0b597af0440e.png">

변경하는 과정이 순탄치않고 시간도 꽤 걸렸지만, 개발환경도 많이 쾌적해지고 팀원들도 좋아해서 매우 뿌듯했던 경험이였습니다 😄