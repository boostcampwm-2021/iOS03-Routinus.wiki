- 이슈 ([PullRequest 링크](https://github.com/boostcampwm-2021/iOS03-Routinus/pull/274))

    처음 앱을 설치하고 데이터를 패치해올때 제일 처음 띄워지는 홈화면에서 데이터가 깜빡거리면서 부자연스럽게 업데이트되는 현상 발생

    <img src = "https://user-images.githubusercontent.com/79497422/144701902-cae295d4-2342-4eb4-8fb8-0f49110fc629.gif" width = "300" height = "600">

    기존 홈화면 데이터를 패치해오는 시점이 viewDidLoad에서 실행되었는데 런치스크린이 끝나고 

    viewDidLoad에서 데이터를 비동기로 패치해오기 때문에 데이터가 갱신되는게 화면에 깜빡거리면서 보임

    데이터를 자연스럽게 받아올 수 있는 방안이 없을까 고민 🧐

### 시도1. 런치스크린이 띄워질동안 데이터를 패치해오자

    런치스크린이 동작할 동안 AppDeleagate의 **application(_:willFinishLaunchingWithOptions:)** 으로 데이터를 패치하고 적용하는 방안

    → 현재 구조상 Coordinator에서 상위부터 하위까지의 모듈을 주입해주는 방식이라 application에서 초기화하는 구조는 현재구조와 어울리지 않음

### 시도2. 런치스크린을 Custom Class로 적용하여 해당 ViewController안에서 데이터를 패치해오자

![image](https://user-images.githubusercontent.com/79497422/144701970-1ae1237e-d3f8-4fcb-89c4-185e1610d4bc.png)

    ??? 커스텀 클래스를 적용할 수 없다??!?

    찾아보니 Use as Launch Screen옵션을 설정하면 런치스크린을 사용할 수 없다고 한다.

![image](https://user-images.githubusercontent.com/79497422/144701963-101a3cf1-f169-46b8-9154-62330042f07d.png)

    런치스크린을 사용안하기엔 초기 화면이 검정색으로 띄워져서 결국 더 어색해 지는 이슈가 있었다.

    런치스크린을 사용하면서 자연스러운 패치 방법은 없을까?

### 시도3. animation을 적용한 LaunchView를 만들어 자연스러운 패치로직을 적용하자  

    viewDidLoad시점에 fadeout animation효과를 적용한 LaunchView를 add하고  0.5초뒤에 remove하여 자연스러운 패치로직을 적용

    → 런치스크린이 끝나고 자연스러운 애니매이션 효과와 함께 홈화면의 데이터도 자연스럽게 패치해오는 효과를 볼 수 있었다!

### animation 적용 결과

<img src = "https://user-images.githubusercontent.com/79497422/144701911-540c39fc-b41b-4200-913d-19748d15c387.gif" width = "300" height = "600">
