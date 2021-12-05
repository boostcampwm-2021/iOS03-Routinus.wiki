- 이슈 [PullRequest 링크](https://github.com/boostcampwm-2021/iOS03-Routinus/pull/336)

홈화면의 오늘루틴셀을 ProgressView로 구성하였는데 인증률에 따른 ProgressView의 게이지가 챌린지를 추가하거나 인증하기를 진행한 후 제대로 동작하지 않는 이슈

<img src = "https://user-images.githubusercontent.com/79497422/144733721-34ea6192-f921-46da-8fa4-8a82f7dd9ff4.gif" width = "330" height = "600">

- 해결 과정

1. 먼저 디버깅으로 챌린지를 참여한뒤 홈화면에 업데이트되는 ProgressView의 데이터를 디버깅으로 확인해 보았다.

    <img src = "https://user-images.githubusercontent.com/79497422/144733803-5cb9ed69-0e9d-4077-bcc0-6cb110e130c2.png" width = "500" height = "400">

    계속해서 디버깅을 실행해본 결과 데이터는 정확하게 잘 들어오는것을 확인할 수 있었다.

2. TableView를 사용하고 있기 때문에 해당 셀을 재사용 하면서 나온 이슈이지 확인해 보았지만,

    데이터가 추가되거나 업데이트되면 bind한 부분에서 DiffableDataSource를 초기화하고 snapshot을 적용해 주었기 때문에 재사용의 이슈도 아닌 것으로 확인이 되었다.

    주말동안 계속 여러 이슈를 찾아보다 월요일에 조원들에게 직접 도움을 구하였다.

3. 조원들도 같이 이슈를 확인해보니 다들 이상하다는 느낌을 알아채고 한 조원분이 [Apple Developer Forum ProgressView Issue] 
   (https://developer.apple.com/forums/thread/130808)글을 찾아 공유해 주었다.

    해당 글의 내용을 확인해보니 progress의 TintColor를 적용한 뒤의 버그 이슈였으며 1년전에 제보된 해당 이슈는 아직 버그리포트만 제시되어있고 해결은 되지 않은 상태였다.

    UIProgressView의 버그란것을 알았던 허무함을 가지고 TintColor를 사용하지 않는 방안으로 변경하였다.

4. 해결 방안으로는 두개의 UIView를 구성해 테두리와 안의 게이지 뷰를 각각구성하여 기존 ProgressView와 동일하게 적용하였다.

    <img src = "https://user-images.githubusercontent.com/79497422/144734299-72e7fe33-a916-428b-83a6-99b61350acab.gif" width = "330" height = "600">
    
    허무했지만 조원들과 같이 머리를 맞대고 버그를 같이 찾던 좋은경험과 버그리포트 이슈를 발견해준 조원에게 감사함을 느꼈던 잊지못할 경험이였다.