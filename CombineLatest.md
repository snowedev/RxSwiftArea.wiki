# RxSwift - Operators

[CombineLatest](https://reactivex.io/documentation/operators/combinelatest.html)

<img width="768" alt="Screen Shot 2022-02-20 at 8 41 43 PM" src="https://user-images.githubusercontent.com/42789819/154842452-ef28e48d-e9df-4f8b-9edf-6389160585e9.png">
<img width="762" alt="Screen Shot 2022-02-20 at 9 27 45 PM" src="https://user-images.githubusercontent.com/42789819/154842466-4f975d5a-e30e-44d0-8945-5b916cd10b3d.png">

공식문서를 직역해보자면,

두개의 Observable에 의해 아이템(값)이 방출되면, 지정된 함수를 통해 각 Observable에서 최근에 방출된 값을 결합하고 이 함수의 결과에 따라 결합된 값들을 방출(return)합니다.

CombineLatest 연산자(operator)는 `Zip` 과 유사한 방식으로 동작합니다. 차이점이라 할 것은, Zip은 이미 Zip연산이 이루어진 애들이 아니라 새롭게 추가된 값에 대해서만 zip 연산을 수행한다는 점 입니다. 

그림에서 1, A가 결합되어 1A가 되고 새롭게 B라는 값이 방출되었을 때, Zip은 이미 결합이 되었던 1,A는 무시하고 새롭게 추가될 값을 기다립니다. 그림에서는 2가 추가되면서 2B가 방출되겠죠?

하지만 CombineLatest는 그림에서 볼 수 있듯 최초의 값이 방출된 이후부터는 지속적으로 값의 결합이 이루어집니다. 무조건 지금 방출된 값 기준으로 가장 최근에 방출된 값과 결합되죠. 

그래서 1A가 결합이되고나서 B, 2, C순으로 방출이 이루어졌는데. B기준에서는 아직 2가 방출되기 전이기 때문에 1과 결합이 이루어져 1B가되고 2기준에서는 B가 가장 최근 값이기에 2B, C는 2C로 결합이 이루어집니다.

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



```swift
//
//  main.swift
//  Zip
//
//  Created by 이원석 on 2022/02/20.
//

import Foundation
import RxSwift


let left = PublishSubject<String>()
let right = PublishSubject<String>()
let disposeBag = DisposeBag()

//MARK: CombineLatest

func testZip_Setup() {
	Observable
		.zip(left, right, resultSelector: { (lastLeft, lastRight) in
			"\(lastLeft) \(lastRight)"
		})
		.subscribe(onNext: { str in print(str) })
		.disposed(by: disposeBag)
}

func testZip_Implement() {
	print("> Sending a value to Left")
	left.onNext("Hello,")
	print("> Sending a value to Right")
	right.onNext("world")
	print("> Sending another value to Right")
	right.onNext("RxSwift")
	print("> Sending another value to Left")
	left.onNext("Have a good day,")
}

testZip_Setup()
testZip_Implement()

/**
 `Result`
 > Sending a value to Left
 > Sending a value to Right
 Hello, world
 > Sending another value to Right
 > Sending another value to Left
 Have a good day, RxSwift
 */
```
