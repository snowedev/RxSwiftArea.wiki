## 1. 동기 / 비동기

<img align="right" width=20% src="https://user-images.githubusercontent.com/42789819/132990134-59fbc960-0620-429a-9507-a1674ed4ea66.png">

초단위로 시간이 계속 흐르는 `타이머`가 있고 Json을 `Load`할 수 있는 버튼이 있다고 할 때 `Load`를 눌렀을 때 `타이머`가 멈추지 않으면서 `Load`에 따른 동작도 동시에 병행되려면 **이 작업은 모두 비동기적으로 이루어져야한다.**  
> 동기적으로 이루어진다면 Load 버튼을 누름과 동시에 데이터를 받아오기 전까지 타이머는 멈출것이다.


***


그러면 Load에 대한 동작 코드를 이렇게 짤 수 있다.  

이 때, 고려해야할 것은 UI 처리는 Main에서 이루어져야한다는 것이다.  
그렇기 때문에 데이터를 받아오는 부분만 Concurrent Queue인 global() 쓰레드에서 처리해주었다.

```swift
let MEMBER_LIST_URL = "https://my.api.mockaroo.com/members_with_avatar.json?key=44ce18f0"

// 데이터의 로드는 비동기로 하되 그 결과 값은 메인 스레드로 탈출 클로저를 활용하여 넘겨준다.
// 굳이 탈출 클로저를 사용하는 이유는 그냥 return 값으로 둘 경우 데이터를 받기 전까지 return문에서 문제가 생기기 때문.
func downloadJson(_ url: String, _ completion: @escaping(String?) -> Void) {
        DispatchQueue.global().async {
            let url = URL(string: url)!
            let data = try! Data(contentsOf: url)
            let json = String(data: data, encoding: .utf8)
            DispatchQueue.main.async {
                completion(json)
            }
        }
    }

    @IBOutlet var activityIndicator: UIActivityIndicatorView!

    @IBAction func onLoad() {
        editView.text = ""
        setVisibleWithAnimation(activityIndicator, true)
        
      	self.downloadJson(MEMBER_LIST_URL) { json in
            self.editView.text = json
            self.setVisibleWithAnimation(self.activityIndicator, false)
        }
    }
}
```



이렇게 비동기로 처리할 수 있는데 문제는 이러한 코드가 많아질 경우 굉장히 복잡해지며 상용구 코드가 많아진다는 단점이 있었다.  

만약 Json을 4번 연속적으로 순서대로 받아야한다면 코드는 아래와 같아질 것이다.

```swift
@IBAction func onLoad() {
        editView.text = ""
        setVisibleWithAnimation(activityIndicator, true)
        
        self.downloadJson(MEMBER_LIST_URL) { json in
            self.editView.text = json
            self.setVisibleWithAnimation(self.activityIndicator, false)
            
            self.downloadJson(MEMBER_LIST_URL) { json in
                self.editView.text = json
                self.setVisibleWithAnimation(self.activityIndicator, false)
                
                self.downloadJson(MEMBER_LIST_URL) { json in
                    self.editView.text = json
                    self.setVisibleWithAnimation(self.activityIndicator, false)
                    
                    self.downloadJson(MEMBER_LIST_URL) { json in
                        self.editView.text = json
                        self.setVisibleWithAnimation(self.activityIndicator, false)
                    }
                }
            }
        }
    } 
```

</br>
 

## 2. 불편함에서 온 아이디어

애초에 탈출 클로저를 사용하지 않고 비동기로 생긴 데이터를 return 값으로 받을 수 있다면 보다 코드가 간결해질텐데..

```swift
// 탈출 클로저
self.downloadJson(MEMBER_LIST_URL) { json in
            self.editView.text = json
            self.setVisibleWithAnimation(self.activityIndicator, false)
        }

// 일반 Return문
let json = downloadJson(MEMBER_LIST_URL)
self.editView.text = json
self.setVisibleWithAnimation(self.activityIndicator, false)
```



비동기적으로 생겨나는 데이터를 클로저로 주지않고 return 값으로 줄 수 있게 만드는 방법

```swift
let MEMBER_LIST_URL = "https://my.api.mockaroo.com/members_with_avatar.json?key=44ce18f0"

class 나중에생기는데이터<T> {
    private let task: (@escaping (T) -> Void) -> Void
  
    init(task: @escaping (@escaping (T) -> Void) -> Void) {
      	self.task = task
    }
  
    func 나중에오면(_ f: @escaping (T) -> Void) {
      	task(f)
    }
}

class ViewController: UIViewController {
    
  	//...
  
    func downloadJson(_ url: String) -> 나중에생기는데이터<String?> {
        return 나중에생기는데이터() { f in
            DispatchQueue.global().async {
                let url = URL(string: url)!
                let data = try! Data(contentsOf: url)
                let json = String(data: data, encoding: .utf8)
                
                DispatchQueue.main.async {
                    f(json)
                }
            }
        }
    }
    
    @IBOutlet var activityIndicator: UIActivityIndicatorView!
    
    @IBAction func onLoad() {
        editView.text = ""
        setVisibleWithAnimation(activityIndicator, true)
        
        let json: 나중에생기는데이터<String?> = downloadJson(MEMBER_LIST_URL)
        json.나중에오면 { json in
            self.editView.text = json
            self.setVisibleWithAnimation(self.activityIndicator, false)
        }
    }
}
```

그래서 위와 같이 동작하는 유틸리티들(PromiseKit, Bolt)이 생겨남!

* PromiseKit
* Bolt

그리고..

* **`RxSwift`** 