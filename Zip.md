## Zip

_(직역) 특정 함수를 통해 여러 Observable들의 방출값들을 결합하여 하나의 값을 방출해준다._  

***

<img width="562" align="right" alt="Screen Shot 2022-02-20 at 9 27 45 PM" src="https://user-images.githubusercontent.com/42789819/154842466-4f975d5a-e30e-44d0-8945-5b916cd10b3d.png">  


CombineLatest를 설명할 때 언급했듯이, Zip은 한번 결합이 이루어진 값에 대해서는 대응하지 않습니다. 따라서 모든 값은 자신의 유일한 짝이 있어야하고 그렇기 때문에 **모든 스트림에 같은 횟수의 이벤트가 들어올 때 실행됩니다.**

그림으로 설명하면, 숫자 스트림에서 1과 알파벳 스트림에서 A가 결합되어 1A가 만들어집니다. 이후에 2라는 이벤트가 발생했지만 아직 자신의 짝이 없기에 결합이벤트는 이루어지지 않고 B가 발생한 순간 2와 결합되어 2B가 내려오게 됩니다. 마찬가지로 3C, 4D도 내려오지만 5의 경우 짝이 없기에 내려오지 않습니다.


***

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