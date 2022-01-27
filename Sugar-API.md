## 정의

* 기본 사용법을 좀 더 간소화 시켜주는 API를 지칭(여러줄을 한줄로) / 지금 소개하는 것 이외에도 엄청 다양함

* Sugar = Operator

*  **[Operator의 종류](http://reactivex.io/documentation/operators.html) (각 설명 페이지에 존재하는 마블 그림에서 "화살표"는 Observable, "화살표의 색상"은 쓰레드, "|"는 onCompleted)**
   > 그림을 이해하면 좀 더 쉽게 해당  Operator를 이해할 수 있음


## 대표적인 것들

#### `just` : 데이터를 하나만 전달하면 될 때 / [설명](http://reactivex.io/documentation/operators/just.html)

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



#### `from`: 데이터를 나눠서 보낼 때 / [설명](http://reactivex.io/documentation/operators/from.html)

```swift
func downloadJson(_ url: String) -> Observable<String?> {
      return Observable.just(["Hello", "World"])

      // onNext()에서는
      // Optional("Hello")
      // Optional("World")
}
```



#### Subscribe 간소화

```swift
// 위에서 사용한 subscribe 간소화
_ = downloadJson(MEMBER_LIST_URL).subscribe(onNext: { print($0) },
                                            onError: { err in print(err) },
                                            onCompleted: { print("Com") })
```



#### `observeOn, subscribeOn(쓰레드 분기)` / [설명](http://reactivex.io/documentation/operators/observeon.html)

> observeOn 이외에도 map, filter등도 사용된다.  
> observeOn: DownStream(밑에 있는 쓰레드에 영향), subscribeOn: UpStream(맨 위쪽 쓰레드부터 영향)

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
        // MainQueue, ConcurrentQueue를 Wrappin한 Scheduler를 사용한다
	.observeOn(MainScheduler.instance)
	// subscribeOn: observeOn을 제외한 나머지 동작들을 어느 쓰레드에서 할것인지 정함: Operator
	.subscribeOn(ConcurrentDispatchQueueScheduler(qos: .default))
	.subscribe(
		onNext: { print($0) },
		onError: { err in print(err) },
		onCompleted: { print("Com") }
	)
```



#### Stream의 분리 및 병합 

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
        
        private var disposeBag = DisposeBag()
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
            // disposeBag이 현재 ViewController의 멤버변수이다.
            // 따라서 ViewController가 deinit될 때 DisposeBag에 담긴 애들 참조 해제가 되도록 만들어준 것
            .disposed(by: disposeBag)

    }
    ```


#### 클로져 & 메모리 참조해제
* 기존 diposeBag은 현재 DisposeBag이 멤버 변수로 존재하는 클래스가 참조 해제가 되어야 발동이 된다. 그래서 weak self를 함께 써주곤 한다
* [weak self]로 순환 참조를 예방할 수 있는 방법이 있지만 Rx의 경우 강제적으로 dispose를 시켜주는 방법도 존재한다.
* 이 방법을 사용하면 weak self를 쓰지 않고도 순환 참조를 예방할 수 있다 

```swift
override func didMove(toParentViewController parent: UIViewController?) {
    super.didMove(toParentViewController: parent)
    if parent == nil { disposeBag = DisposeBag() }
}
```
* ViewController가 사라지는 시점을 잡아서 dispose를 강제시키면 메모리를 통제할 수 있다(예방의 방법 중 하나일 뿐 너무 믿지는 말자)

