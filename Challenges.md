# Challenges
> 고민하고 경험하고 기록합니다.

<br/>

[Main](#Main~)  

 💡 Ticker REST API 디코딩 이슈

 💡 목록, 관심 테이블 리로드 이슈

[Graph](#graph-)   

  💡 그래프가 일직선이 되는 이슈

  💡 cpu 사용량 100%

  💡 터치시 금액 표시

  💡 날짜, 가격 텍스트가 잘리는 이슈

  💡 그래프 데이터 정책

[Transaction](#transaction-)   

  💡 테이블뷰 업데이트

[Orderbook](#orderbook-)

  💡 Socket 통신으로 인한 데이터 업데이트

  💡 테이블뷰 업데이트

[Dependency Injection](dependency-)

  💡 Pure DI 사용

<br/>

## Main
> 코인 목록을 구현하며 발생한 이슈와 고민
### 💡 Ticker REST API 디코딩 이슈

```
 "data": {
        "BTC": {
            "opening_price": "46471000",
            ..
        },
        "ETH": {
            "opening_price": "3219000",
             ..
        },
        "LTC": {
            "opening_price": "130000",
            ..
```

REST API Ticker Json data Key가 코인명으로 되어있어 Codable을 사용하기 어려웠습니다.
Codable이 아닌 JSONSeriailization을 활용해 데이터를 변환 하여 진행을 했었습니다

```swift
guard let serializeData = try? JSONSerialization.jsonObject(with: data, options: []) as? [String: Any],
              let bithumbData = serializeData["data"] as? [String: Any] else {
            return .failure(.failureDecode)
 }

let symbols = bithumbData.keys.filter { $0 != "date" }        
for symbol in symbols {
	guard let data = try? JSONSerialization.data(withJSONObject: bithumbData[symbol] ?? [], options: []) else {
            return .failure(.failureDecode)
        }
	let result: Result<Market, HTTPError> = decode(data: data)
    ....
```

직렬화를 통해 [String: Any] 타입으로 변경 후 String 키를 활용해 Any 타입의 값을 Decoding 방식으로 코인 목록에 대한 데이터 처리를 해결했습니다

<br/>

### 💡 목록, 관심 테이블 리로드 이슈
<img width="1000" alt="스크린샷 2022-03-13 오후 4 31 32" src="https://user-images.githubusercontent.com/33626693/158049938-0b5a25ad-4b49-44a7-b2c1-68e99ae13990.png">

관심과 목록 클릭시 ViewModel isFilter 프로퍼티가 값이 변경이 되면서 테이블뷰가 리로드되며 필터Items으로 테이블 셀을 변경합니다.

문제는 관심 -> 목록 또는 목록 -> 관심  탭 클릭시   테이블뷰 리로드가 완료되기 전에 소켓데이터 들어온 Index가 reloadRows를 호출하게 됨으로 아래가 같은 에러를 발생 시키는 이슈가 있었습니다.

```
invalid update: invalid number of rows in section 0. The number of rows contained in an existing section after the update (192) must be equal to the number of rows contained in that section before the update
```

reloadData 과정중에 reloadRows 호출 되어 TableView의 상태가 이전 데이터 수와 맞지 않아 에러를 발생시키게 되었습니다.

실시간 변경되는 UI에 reloadRows는 에러를 쉽게 발생시킨다는 것을 알게되었고 

reloadData, reloadRows 대신에 DiffableDataSoure 사용해 UI 상태를 간단하고 효율적인 방식으로 관리 되도록 처리하도록 변경하여 문제를 해결 할 수 있었습니다.

--- 
## Graph
> 그래프를 그릴 때 발생한 이슈와 고민

### 💡 그래프가 일직선이 되는 이슈 

<img width="200" alt="image" src="https://user-images.githubusercontent.com/39071796/158024524-795e9812-622c-41f3-9041-24672ae5c80c.png">
 
<br/>

대략 5000개 정도 되는 전체 데이터의 고가, 저가를 기준으로 그래프를 그려주었을때    
데이터가 너무 많고 최저가, 최고가의 폭이 커서 시세가 변하더라도 변동폭이 작아 그래프가 일직선이 되는 이슈가 발생했습니다.
<br/>

먼저 스크롤뷰에 그래프의 크기를 키워서 그려주었는데, 그래도 여전히 데이터가 많아 변동 폭이 현저히 작았습니다.   
그럼 지금 보이는 화면에 있는 데이터를 기준으로 최고가와 최저가를 가져와서 스케일을 조정해보면 어떨지 고민해보았습니다.

```swift
// 예시
let boundMinX = self.scrollView.bounds.minX
let boundMaxX = self.scrollView.bounds.maxX
```

먼저 뷰의 `bounds.minX` `bounds.maxX` 로 현재 보고있는 화면의 시작과 끝의 x값을 가져왔습니다.


```swift
// 예시
let offsetX = frame.width / dataList.Count 
let start = boundMinX / offsetX
let end = boundMaxX / offsetX
        
let maxprice = closePrice[start...end].max()
let minprice = closePrice[start...end].min()
```
가져온 x값에 해당하는 Index를 구해 화면에 보이는 가격들 중의 최저, 최고가를 구했습니다.

```swift
// 예시
let scale = (maxprice - minprice) / frame.height
let currentY = dataList.map{(maxprice - $0) / scale}
```
앞서 구했던 최저, 최고가로 스케일을 조정하고 스케일에 따른 각 데이터의 높이를 조정했고 이를 기준으로 그래프를 다시 그려주었습니다.   
이와 같은 방법으로 `scrollViewDidScroll()`로 스크롤 이벤트를 받아 `minX`값이 변하면 `setNeedsDisplay()`를 호출해 `draw()`를 해주어서 해당 이슈를 해결할 수 있었습니다. 


<br/>

### 💡 스크롤시 그래프를 스케일에 따라 다시 그려줄 때 CPU 사용량이 100%가 되는 이슈

그래프의 데이터가 대략 5000개이고 그에 따른 `subLayer`가 대략 10000개 정도로 스크롤 시에 그래프를 다시 그려줄때      
10000개의 레이어를 다시 그려줌으로써 CPU 사용량이 100%가 되고 버벅이는 이슈가 발생했습니다.   

이 부분도 위와 동일하게 전체 데이터를 계속 다시 그려주지 말고 지금 보고있는 데이터만 그려주자고 생각하게 되었습니다.    

```swift
// 예시
let start = boundMinX / offsetX
let end = boundMaxX / offsetX
  
for i in start...end {
         ...
         self.layer.addSublayer(layer)
      }
```
앞서 구했던 `start`, `end` 값에 해당하는 부분만 서브레이어에 추가해줌으로써 해당 이슈를 해결할 수 있었고,   
`10000개`에 해당하는 서브레이어를 `100개`정도까지 줄이고 `CPU 최대 사용량을 26%`까지 낮출 수 있었습니다.

<br/>

### 💡 Touch 이벤트를 받았을 때 날짜와 금액 표시하기

Touch 이벤트를 받았을 때 기존에 보이던 최고, 최저가를 없애고 touch 한 x값에 따른 정보를 표시하고    
터치를 끝냈을 때 다시 최저, 최고가를 보여줘야 하는 방법에 대해 고민했습니다.

text를 그리는 방법도 UITextLabel과 CATextLayer로 고민했는데, 로직과 성능면에서 CATextLayer로 subLayer를 추가하고 제거해주는게 좋을거라고 판단했습니다.    

```swift
// 예시 
    private func show(touches: Set<UITouch>) {
        if let touch = touches.first {
            let position = touch.location(in: self)
            let x = position.x
            let index = x / offsetX
            drawDate(x: x, date: date[index])
            drawPrice(x: x, price: closePrice[index])
            drawStick(x: x, y: frame.minY)
        }
    }
```
먼저 touch이벤트를 받을 때 touch한 x 값을 받아와서 그에 해당하는 데이터를 표시하게 했습니다.    
각 draw메서드는 각 sublayer를 추가하고 있습니다.   

그리고 touch를 끝냈을 때 위에서 추가한 sublayer를 제거해주기 위한 메서드를 생성했습니다.

```swift
// 예시
    private func remove() {
        if let count = layer.sublayers?.count {
            for _ in layerCount..<count {
                layer.sublayers?.remove(at: layerCount)
            }
        }
    }
```
그래프를 다 그렸을 때 `layerCount`를 `draw()`에서 저장하고 클릭 시 추가된 레이어 수 만큼 `sublayer`를 제거합니다.   

그리고 이제 touch이벤트에 따라 위의 메서드들을 호출해주었습니다. 
```swift
// 예시
    override func touchesBegan(_ touches: Set<UITouch>, with event: UIEvent?) {
        remove()
        show(touch)
    }
    
    override func touchesMoved(_ touches: Set<UITouch>, with event: UIEvent?) {
        remove()
        show(touch)
    }
    
    override func touchesEnded(_ touches: Set<UITouch>, with event: UIEvent?) {
        remove()
        showMinMaxText()
    }
```
touch를 시작했을때 `remove()`를 해 기존 상태로 먼저 돌린 다음에 `show()`로 touch x값에 해당하는 정보를 표시해주었고,   
움직일때 `remove()`와 `show()`를 계속 호출해주었습니다. 그리고 손을 떼면 다시 `remove()`로 sublayer를 삭제해주고  
마지막으로 `shwMinMaxText()`를 호출해 최저, 최고를 다시 그려주었습니다.

<br/> 

### 💡 정보를 표시하는 TextLayer가 화면 밖으로 잘리는 이슈 

touch 시 x 값을 받아와 x, y의 위치에 TextLayer를 그려주는데 정보가 화면 밖으로 나가는 이슈가 발생했습니다.
그래서 x값이 특정 값보다 작거나 크면 고정된 x값을 돌려주는것을 고민했습니다. 

```swift
   private func checkX(x: CGFloat) -> CGFloat {
        switch x {
        case (boundMaxX - 55)...:
            return boundMaxX - 55
        case ..<(boundMinX + 55):
            return boundMinX + 55
        default:
            return x
        }
    }
```
x 값이 화면 왼쪽의 + 55보다 작거나, 화면 오른쪽의 - 55 보다 크면 각 해당하는 x값을 돌려주도록 checkX 메서드를 생성했습니다.

```swift
// 예시
    private func drawStick(...) {
        let x = checkStick(x: x) // x값 체크 
        let path = UIBezierPath()
        let layers = CAShapeLayer()
        path.move(...)
        path.addLine(...)
        layers.strokeColor = color
        layers.lineWidth = 1
        layers.path = path.cgPath
        self.layer.addSublayer(layers)
    }
```
이 checkX()를 text나 stick을 그려줄 때 항상 호출하여 x값을 확인하고 올바른 위치를 돌려줄 수 있게 처리하였습니다.   
만약 x 값이 0일 경우 Text는 55의 위치에 그려집니다.

<br/>

### 💡 그래프 데이터 관리 정책

그래프 데이터 관리에 대해 고민을 했습니다. 상세 화면에 들어갔을때 각 시간을 모두 저장하고 모두 불러오는 방법과, 선택한 시간의 데이터만 저장하고 해당 시간의 데이터만 불러오는 방법 중 

후자의 방법을 선택하여 메모리와 성능을 효율적 처리 할 수 있도록 그래프 데이터 정책을 정하게 되었습니다.

<img width="1000" alt="스크린샷 2022-03-13 오후 4 38 11" src="https://user-images.githubusercontent.com/33626693/158050139-9df71185-5caf-42cf-ab84-dcfcec475cd4.png">

해당 심볼과 해당 시간의 데이터 없는 경우

- API 요청 및 데이터 저장 후 그래프 데이터 전달

해당 심볼과 해당 시간의 데이터가 존재하며 현재시간보다 저장된 시간 + 선택한 시간이 더 큰 경우

- 그래프 데이터 전달

해당 심볼과 해당 시간의 데이터가 존재하며 현재시간보다 저장된 시간 + 선택한 시간이 작은 경우

- 그래프 데이터 삭제 후 API 요청 및 데이터 저장 후 그래프 데이터 전달

시간 처리 예시

현재시간 3:00, 저장된 시간 2:55  선택한 시간 10분

현재시간: 3:00, 저장된 시간 + 선택한 시간: 3:05분이므로 아직 10분의 시간을 넘기지 않아 데이터를 전달합니다.

현재시간 3:10, 저장된 시간 2:55  선택한 시간 10분

현재시간: 3:10, 저장된 시간 + 선택한 시간: 3:05분이므로 현재시간이 더 큰 경우 데이터를 최신화합니다.

불러오기 전 그래프 데이터의 시간 초과 여부를 확인하여 사용자들에게 최신 데이터의 그래프가 보여질 수 있도록 구현을 하였습니다.

--- 
<br/>

## Transaction
> 체결내역창의 테이블 업데이트에 대한 고민

### 💡 테이블뷰 업데이트

RestAPI로 20개의 데이터(시간순)를 받아와서 테이블뷰에 표시한 후   
소켓연결로 데이터를 하나씩 0번째 index에 추가하는 과정에서의 고민입니다. (최신 데이터가 위로 업데이트 되어야 하는 과정)   

처음에는 RestAPI로 받아온 데이터를 `reverse()`시켜서 제일 최근 시간의 데이터를 제일 앞으로 갈 수 있게 처리했습니다.      
그리고 소켓 연결을 해서 받아온 데이터를 `insert(at: 0)`으로 0번째에 업데이트 시켜주고 테이블뷰를 `Reload()` 했습니다.    

하지만 이 과정에서 `reverse()`와 `insert(at: 0)`를 매번 호출해 0번째 index에 data를 넣는것과    
계속해서 테이블뷰를 전체 `Reload()`를 하는것은 비효율적이고 많은 오버헤드를 일으킬것이라 생각했습니다.

그래서 `테이블뷰가 리스트를 뒤에서부터 읽고 보여주면 어떨까` 라고 생각하게 되었습니다.   

```swift
// 예시
    func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
        guard let cell = tableView.dequeueReusableCell(...) else { return}
        cell.configure(transaction: items[items.count - indexPath.row - 1])
        return cell
    }
```
이 과정으로인해 기존에 RestAPI로 받아온 데이터에 `reverse()`를 하지 않게 되었고      
소켓으로 받아온 최신 데이터를 `insert(at: 0)`이 아닌 `append()`를 하게 되었습니다.   
그리고 테이블 뷰에 ` self?.tableView.insertRows(at: [IndexPath(row: 0, section: 0)], with: .none)`로   
0번째 Index에 마지막 데이터를 추가해주어서 테이블뷰 전체 Reload()도 하지 않게 되었습니다.    

<br/>

## Orderbook

### 💡 Socket 통신으로 인한 데이터 업데이트

실시간으로 받는 호가 데이터를 기존 데이터와 비교하여 새로운 가격일 경우 추가하고 같은 가격의 경우 데이터를 삭제하고 잔량이 0이 아니면 데이터를 추가하는 방법으로 로직을 구현해야한다고 생각하였습니다.
swift에서 기본으로 제공하는 `.firstIndex(where:)`, `.contains()` 함수를 같은 전체 탐색 관련 함수로 작성하였는데, 사실상 좋은 효율성의 메소드는 아니라고 생각이 들기도 하는 반면, 만약 조금 더 효율성을 올리고자 하여 메소드를 작성한다면 가독성 측면에서 포기해야했기에, 고민을 하게 되었습니다.


**swift에서 기본으로 제공하는 .firstIndex(where:), .contains() 사용:**
> 60개 가량의 데이터를 다루는데 있어서 알고리즘이 많이 중요할까 라는 의문이 들었습니다. 팀프로젝트에 있어서 이정도 수의 데이터를 다루는 데 있어서는 알고리즘 보다 가독성을 조금 더 중시하는게 좋을 것이라 판단하여 전체 탐색을 통한 호가 정보 데이터를 업데이트하는 방향으로 메소드를 작성했습니다.

<br/>

### 💡 테이블뷰 업데이트
실시간으로 호가 정보가 업데이트 할 경우마다 table view를 reload할 경우 비효율적일 수도 있다 생각하여, 더 좋은 방법이 있을까 고려해봤습니다. Diffable Datasource와 변경된 cell마다 업데이트하는 방법으로 고려해봤는데, 결국 기존에 작성했던 방법인 TableView를 reload하는 방식으로 진행했습니다. 
 
> **Diffable Datasource 사용:** Diffable Datasource를 사용하여 reload시 애니메이션 문제 해결을 동시에 잡고자 하였습니다. 하지만, 호가의 전체 잔량의 비율을 가지고 있었기 때문에 새로운 거래가 업데이트 할 경우마다, 거의 30개 데이터 모두 변경이 일어나기 때문에 Diffable DataSource 사용시 스크롤이 최상단으로 가는 문제정이 발생했습니다.
 
> **cell reload:** 이 방법 역시 새로운 거래가 업데이트 할 경우마다, 거의 30개 데이터 모두 변경이 일어나기 때문에 오히려 전체 reload 할 경우마다 celㅣ의 비교연산을 하는 과정이 한번 더 들어가는 것이 그렇게 효율적이지 않다고 생각하여 이 방법 역시 포기하였습니다.
 
다시 고민해본 결과 tableView 의 60개의 cell정도를 reload하는 정도는 크게 효율성을 고려해야 할까라는 의문을 가지게 되어서 tableview reload를 다시 사용하기로 하였습니다.

<br/>

## Dependency Injection
### 💡 Pure DI 사용
테스트가 가능한 코드를 작성을 목표로, 객체간 결합을 나추기 위해 의존성 주입으로 Pure DI로 사용하고자 하였습니다.

ViewModel과 ViewController의 결합도를 나추는 것이었는데, handler를 사용하여 아래와 같이 ViewController와 ViewModel의 결합을 나추는 방법으로 하기로 결정하였습니다.
```swift
struct AppDependency {

    func initialMainViewController() -> MainViewController {
        mainViewController.updateData = mainViewModel.update
        mainViewModel.uiHandler = mainViewController.updateUI
    }

}

final class MainViewController: UIViewController {

    var updateData: (() -> Void)
    
    lazy var updateUI = { [weak self] _ in
        ...
    }
    
}

final class MainViewModel {
 
    var uiHandler: (() -> Void)?

    func update() {
        ...
    }

}

```