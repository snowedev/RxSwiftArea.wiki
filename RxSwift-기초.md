## RxSwift 이해하기

* RxSwift : **비동기적으로 생겨나는 데이터(나중에 생기는 데이터)를 클로저로 주지않고 return 값으로 줄 수 있게 만들기 위해 만들어진 유틸리티**

* RxSwift에서는 `나중에오면` == `subscribe` / `나중에생기는데이터` == `Observable`

* 나중에 생기는 데이터를 사용할 때에는 `subscribe`을 통해 사용하면 된다.

* 사용할 때 event가 오는데 그 event의 종류는 `.next`, `.completed`, `.error` 세가지이다.

  * `.next`: 데이터가 전달될 때
  * `.completed`: 데이터가 완전히 다 전달되고 끝났을 때
  * `.error`: 에러났을 때



### 아래 코드에서 살펴봐야 하는 부분

  **1. 비동기로 생기는 데이터를 `Observable`로 감싸서 리턴하는 방법**

  **2. `Observable`로 오는 데이터를 받아서 처리하는 방법** 

```swift
import RxSwift
import SwiftyJSON
import UIKit

let MEMBER_LIST_URL = "https://my.api.mockaroo.com/members_with_avatar.json?key=44ce18f0"

class ViewController: UIViewController {
	  // ...
    
    func downloadJson(_ url: String) -> Observable<String?> {
	      // 1. 비동기로 생기는 데이터를 Observable로 감싸서 리턴하는 방법
        return Observable.create { f in
            DispatchQueue.global().async {
                let url = URL(string: url)!
                let data = try! Data(contentsOf: url)
                let json = String(data: data, encoding: .utf8)
                
                DispatchQueue.main.async {
                    f.onNext(json) // 데이터 전달(여러개도 가능)
                  	f.onComplete() // 데이터 전달 종료, 순환 참조 풀기위해서 클로져 사용이 끝났다면 없애준다.
                }
            }
                                  
            // 이것 역시 return 해주어야 함
            return Disposables.create()
        }
    }
    
    @IBOutlet var activityIndicator: UIActivityIndicatorView!
    
    @IBAction func onLoad() {
        editView.text = ""
        setVisibleWithAnimation(activityIndicator, true)
      
        // 2. Observable로 오는 데이터를 받아서 처리하는 방법
				 _ = downloadJson(MEMBER_LIST_URL)
        .subscribe { event in
            switch event {
            case .next(let json) :
                self.editView.text = json
                self.setVisibleWithAnimation(self.activityIndicator, false)
                
            case .completed:
                break
            case .error:
                break
            }
        }
    }
}

```