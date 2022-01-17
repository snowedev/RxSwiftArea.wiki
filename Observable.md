## Observable의 생명주기

> 동작이 끝난 `Observable`은 재사용하지 못함

_1. create_  

_2. Subscribe_ ➡️ 이 때 `Observable`이 실행됨 그냥 `Observable`을 만든다고 실행되지 않음  
> Observable을 사용하면 event가 오는데 그 event의 종류는 `.next`, `.completed`, `.error` 세가지이다.
> * `.next`: 데이터가 전달될 때
> * `.completed`: 데이터가 완전히 다 전달되고 끝났을 때
> * `.error`: 에러났을 때 

_3. onNext_  

_---- 1차적으로는 끝 이후에는 데이터의 전달 성공/실패 여부에 의한 분기 ----_  

_4. onCompleted / onError_  
> onCompleted / onError 뭐가 되더라도 결국 끝 지점은  Disposed  

_5. Disposed_  

---

## RxSwift의 기본 사용법

```swift
import RxSwift
import SwiftyJSON
import UIKit

let MEMBER_LIST_URL = "https://my.api.mockaroo.com/members_with_avatar.json?key=44ce18f0"

class ViewController: UIViewController {
    // ...
    
    func downloadJson(_ url: String) -> Observable<String?> {
        // 1. 비동기로 생기는 데이터를 Observable로 감싸서 리턴하는 방법
        return Observable.create() { emitter in
            let url = URL(string: url)!
            let task = URLSession.shared.dataTask(with: url) { (data, _, err) in
                guard err == nil else {
                    // 에러 발생
                    emitter.onError(err!)
                    return
                }
                
                if let dat = data, let json = String(data: dat, encoding: .utf8) {
                    // 데이터 전달
                    emitter.onNext(json)
                }
                
                // 데이터 전달 완료, Observable 생명주기의 마지막 단계
                emitter.onCompleted()
            }
            
            task.resume()
            
            return Disposables.create() {
                // .dispose()가 불렸을 때 실행
                task.cancel()
            }
        }
    }
    
    @IBOutlet var activityIndicator: UIActivityIndicatorView!
    
    @IBAction func onLoad() {
        editView.text = ""
        setVisibleWithAnimation(activityIndicator, true)
        
        // 2. Observable로 오는 데이터를 받아서 처리하는 방법
        let disposable = downloadJson(MEMBER_LIST_URL)
        .subscribe {event in
            switch event {
            // .next: 데이터가 전달될 때
            case .next(let json) :
                DispatchQueue.main.async {
                    self.editView.text = json
                    self.setVisibleWithAnimation(self.activityIndicator, false)
                }
            // .completed: 데이터가 완전히 다 전달되고 끝났을 때
            case .completed:
                break
            // error: 에러났을 때
            case .error:
                break
            }
        }
        
        // 작업 취소
        // disposable.dispose()
    }
}

```