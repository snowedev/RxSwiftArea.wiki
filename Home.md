

***

## 4. Observable의 생명주기  / create(), subscribe()

`Observable의 생명주기` 

> 동작이 끝난 Observable은 재사용하지 못함

1. create

2. Subscribe -> 이 때 Observable이 실행됨 그냥 Observable을 만든다고 실행되지 않음

3. onNext

   ---- 끝 ----

4. onCompleted / onError

5. Disposed

   > 4번에서 onCompleted / onError 뭐가 되더라도 결국 끝 지점은  Disposed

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

> RxSwift의 기본 사용법

***

## 5. Sugar API

기본 사용법을 좀 더 간소화 시켜주는 API를 지칭(여러줄을 한줄로) / 지금 소개하는 것 이외에도 엄청 다양함

Sugar = Operator

 **[Operator의 종류](http://reactivex.io/documentation/operators.html) (각 설명 페이지에 존재하는 마블 그림에서 "화살표"는 Observable, "화살표의 색상"은 쓰레드, "|"는 onCompleted)**

> 그림을 이해하면 좀 더 쉽게 해당  Operator를 이해할 수 있음



###  `just` : 데이터를 하나만 전달하면 될 때 / [설명](http://reactivex.io/documentation/operators/just.html)

```swift
func downloadJson(_ url: String) -> Observable<String?> {
      return Observable.just("Hello World")
      // 아래의 것을 간소화 한 것
      //        return Observable.create { emitter in
      //            emitter.onNext("Hello World")
      //            emitter.onCompleted()
      //            return Disposables.create()
      //        }

      // onNext()에서는
      // Optional("Hello World")
}

// or 

func downloadJson(_ url: String) -> Observable<Array?> {
      return Observable.just(["Hello", "World"])
      // onNext()에서는
      // Optional(["Hello","World"])
}
```



### `from`: 데이터를 나눠서 보낼 때 / [설명](http://reactivex.io/documentation/operators/from.html)

```swift
func downloadJson(_ url: String) -> Observable<String?> {
      return Observable.just(["Hello", "World"])

      // onNext()에서는
      // Optional("Hello")
      // Optional("World")
}
```



### `Subscribe 간소화`

```swift
// 위에서 사용한 subscribe 간소화
_ = downloadJson(MEMBER_LIST_URL).subscribe(onNext: { print($0) },
                                            onError: { err in print(err) },
                                            onCompleted: { print("Com") })
```



### 쓰레드 분기 `observeOn, subscribeOn` / [설명](http://reactivex.io/documentation/operators/observeon.html)

> observeOn 이외에도 map, filter등도 사용된다.

UI처리를 Main Thread해야하니까 써야하는 main 큐 간소화

```swift
case .next(let json) :
    DispatchQueue.main.async {
        self.editView.text = json
        self.setVisibleWithAnimation(self.activityIndicator, false)
    }

// 위에서 사용한 subscribe 간소화
_ = downloadJson(MEMBER_LIST_URL)
	// observeOn: UI처리를 Main Thread해야하니까 써야하는 main 큐 간소화
	.observeOn(MainScheduler.instance)
	// subscribeOn: observeOn을 제외한 나머지 동작들을 어느 쓰레드에서 할것인지 정함: Operator
	.subscribeOn(ConcurrentDispatchQueueScheduler(qos: .default))
	.subscribe(
		onNext: { print($0) },
		onError: { err in print(err) },
		onCompleted: { print("Com") }
	)
```



### Stream의 분리 및 병합 

* [`merge`](http://reactivex.io/documentation/operators/merge.html) : 그림처럼 Observable들이 나오는 족족 하나로 합쳐 주는 역할을 한다. 

  * **그렇기 때문에 데이터들의 타입이 서로 같아야 한다!**

  <img width=40% alt="image" src="https://user-images.githubusercontent.com/42789819/132990951-05e479b4-d6ca-42c8-b07a-f9ca3b6a9463.png">

  

* [`zip`](http://reactivex.io/documentation/operators/zip.html) : Observable들이 짝을 이루어서 내려온다. 

  * **그렇기 때문에 그림에서 5처럼 짝이 없는 경우 내려오지 않는다!**

  * **짝만 있다면 데이터 타입은 서로 달라도 무방하다.**

    <img width=40% alt="image" src="https://user-images.githubusercontent.com/42789819/132991133-dbd3c4e6-f0ba-4743-bfb6-10ec6f4119c4.png">

* [`combineLatest`](http://reactivex.io/documentation/operators/combinelatest.html)

  * `zip`이랑 비슷하지만 `zip`은 짝이 있어야 내려오는 반면 `combineLatest`는 해당 Observable이 나온 시점과 가장 가까운 시점에 나온 Observable하고 짝을 이루어 내려온다.
  * `1`은  `A`랑 가장 가까우니 `1A`
  * `B`,`C`,`D`가 나온 시점에서는 아직 `3`이 나오기 전 시점이니까 `2`랑 가까우니 `2B`, `2C`,`2D`

  <img width=40% alt="image" src="https://user-images.githubusercontent.com/42789819/132991385-db49bd1d-323e-4e58-aa3b-157768fc0068.png">

  * `zip` 사용 예시

    ```swift
    @IBAction func onLoad() {
        editView.text = ""
        setVisibleWithAnimation(activityIndicator, true)
    
        let jsonObservable = downloadJson(MEMBER_LIST_URL)
        let helloObservable = Observable.just("Hello World")
      
        // zip 활용해서 데이터를 짝을 이루어서 처리
        Observable.zip(jsonObservable, helloObservable) { $1 + "\n" + $0 }
            .observeOn(MainScheduler.instance)
            .subscribeOn(ConcurrentDispatchQueueScheduler(qos: .default)) 
            .subscribe(onNext: { json in
                self.editView.text = json
                self.setVisibleWithAnimation(self.activityIndicator, false)
                
            })
    }
    ```
---

## 여기까지 배운거 총 정리 1:30:00~
