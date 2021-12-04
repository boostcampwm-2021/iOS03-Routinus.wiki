### 현상 [(PullRequest Link)](https://github.com/boostcampwm-2021/iOS03-Routinus/pull/190)
    
    Challenge화면에서 Largetitle을 사용하고 검색화면에서는 LargeTitle을 사용안하는 상태일때 검색화면으로 Navigation push를 하면 LargeTitle 잔상이 남는 버그
    
<img src = "https://user-images.githubusercontent.com/79497422/144702385-182510cc-4fa9-4979-8070-d1786a04dfcb.gif" width = "300" height = "600">

### 기존 방식
    
    기존에는 LargeTitle을 사용하는 View의 viewWillAppear에서 preferLargeTitle을 true로 주고
    
    LargeTitle을 사용하지 않는 View에선 viewWillAppear에서 preferLargeTitle옵션을 false로 적용
    
```swift
ChallengeViewController

override func viewWillAppear(_ animated: Bool) {
    super.viewWillAppear(animated)
  	self.navigationController.navigationBar.prefersLargeTitles = true
}

SearchViewController

override func viewWillAppear(_ animated: Bool) {
    super.viewWillAppear(animated)
	self.navigationController.navigationBar.prefersLargeTitles = false
}
```

    원인을 찾아보다 애플 공식 문서의 prefersLargeTitles 정보를 찾게 되었다.

> If the prefersLargeTitles property of the navigation bar is false, this property has no effect and the navigation item’s title is always displayed as a small title.

    prefersLargeTitles는 단순히 small title과 LargeTitle적용만 하도록 작동되어 있었고 이 property는 효과가 없다는 부분이 눈에 띄었다.

    이부분에서 혹시 어떠한 결함이 있지 않을까하여 더 찾아보던 와중 animation glitch 결함으로 인한 이슈였었다는 글을 찾게 되었다.

    ios 13 뿐만아니라 12/11 에서도 발생한 버그였다.


### 해결방안
    
    viewWillAppear에서 preferLargeTitle을 true로 주고있었는데
    
    LargeTitle 사용 안하는 옵션을 preferLargeTitle → LargeTitleDisplayMode로 해결!
    
    preferLargeTitle을 viewDidLoad에서 한번만 선언하고 LargeTitleDisplayMode를 .always로 설정
    
    Largetitle을 사용 안하는 부분은 .never로 선언해주니 smooth하게 애니매이션이 되었다.

```swift
ChallengeViewController

override func viewDidLoad(_ animated: Bool) {
    super.viewDidLoad(animated)
	self.navigationController.navigationBar.prefersLargeTitles = true
        self.navigationItem.largeTitleDisplayMode = .always
}

SearchViewController

override func viewDidLoad(_ animated: Bool) {
    super.viewDidLoad(animated)
    self.navigationItem.largeTitleDisplayMode = .never
}
```

<img src = "https://user-images.githubusercontent.com/79497422/144702385-182510cc-4fa9-4979-8070-d1786a04dfcb.gif" width = "300" height = "600">

- 출처 참고
 
   [https://coderedirect.com/questions/265511/large-title-to-small-title-switch-in-navigation-bar-is-not-smooth-ios-13-sticky](https://coderedirect.com/questions/265511/large-title-to-small-title-switch-in-navigation-bar-is-not-smooth-ios-13-sticky)

    [https://stackoverflow.com/questions/58234317/ios-13-buggy-large-title-uinavigationbar-while-pushing](https://stackoverflow.com/questions/58234317/ios-13-buggy-large-title-uinavigationbar-while-pushing)
