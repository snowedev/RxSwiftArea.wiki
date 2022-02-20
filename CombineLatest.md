# RxSwift - Operators

## [CombineLatest](https://reactivex.io/documentation/operators/combinelatest.html)

_(직역) 두개의 Observable에 의해 아이템(값)이 방출되면, 지정된 함수를 통해 각 Observable에서 최근에 방출된 값을 결합하고 이 함수의 결과에 따라 결합된 값들을 방출(return)합니다. CombineLatest 연산자(operator)는 `Zip` 과 유사한 방식으로 동작합니다. `Zip`과의 차이점은, Zip은 새롭게 추가된 쌍에 대해서만 이벤트를 발생시킨다는 점 입니다._    

***

<img width="568" align="right" alt="Screen Shot 2022-02-20 at 8 41 43 PM" src="https://user-images.githubusercontent.com/42789819/154842452-ef28e48d-e9df-4f8b-9edf-6389160585e9.png">


좀 더 쉽게 알아볼게요. 그림에서 `1`, `A`가 결합되어 `1A`가 되고 새롭게 `B`라는 값이 방출되었을 때, Zip은 이미 결합이 되었던 `1`,`A`는 무시하고 새롭게 추가될 값을 기다립니다. 그림에서는 `2`가 추가되면서 `2B`가 방출되겠죠?

하지만 CombineLatest는 그림에서 볼 수 있듯 최초의 값이 방출된 이후부터는 지속적으로 값의 결합이 이루어집니다. 무조건 지금 방출된 값 기준으로 가장 최근에 방출된 값과 결합되죠. **즉, CombineLastest는 각 스트림에서 이벤트가 발생하면 바로바로 새로운 이벤트가 내려옵니다.**

그래서 숫자 스트림에서 `1`, 알파벳 스트림에서 `A`가 방출되어 `1A`로 결합 되고, 이후에도 어떤 스트림에서든지 이벤트가 발생한다면 바로바로 결합된 이벤트가 내려옵니다.

그림에서 보면 `B`, `2,` `C`순으로 방출이 이루어졌는데. `B`기준에서는 아직 `2`가 방출되기 전이기 때문에 `1`과 결합이 이루어져 `1B`가되고 `2`기준에서는 `B`가 가장 최근 값이므로 `2B`, `C`는 `2C`로 결합이 이루어집니다.

***

```swift
class ViewController: UIViewController {
	let left = PublishSubject<String>()
	let right = PublishSubject<String>()
	let disposeBag = DisposeBag()
	
	override func viewDidLoad() {
		super.viewDidLoad()
		testCombineLatest_Setup()
		testCombineLatest_Implement()
	}
	
	
	//MARK: CombineLatest
	
	func testCombineLatest_Setup() {
		Observable
			.combineLatest(left, right, resultSelector: { (lastLeft, lastRight) in
				"\(lastLeft) \(lastRight)"
			})
			.subscribe(onNext: { str in print(str) })
			.disposed(by: disposeBag)
	}
	
	func testCombineLatest_Implement() {
		print("> Sending a value to Left")
		left.onNext("Hello,")
		print("> Sending a value to Right")
		right.onNext("world")
		print("> Sending another value to Right")
		right.onNext("RxSwift")
		print("> Sending another value to Left")
		left.onNext("Have a good day,")
		
		/**
		 `Result`
		 > Sending a value to Left
		 > Sending a value to Right
		 Hello, world
		 > Sending another value to Right
		 Hello, RxSwift
		 > Sending another value to Left
		 Have a good day, RxSwift
		 */
	}
}
```