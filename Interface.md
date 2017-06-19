# TypeScript 핸드북 3 - 인터페이스(interface)

## 1. 소개
TypeScript의 핵심 원리 중 하나는 type-checking이 값의 형태(shape)에 초점을 맞춘다는 것입니다. 

## 2. 첫번째 인터페이스
```typescript
function printLabel(labelledObj: { label: string }) {
    console.log(labelledObj.label);
}

let myObj = {size: 10, label: "Size 10 Object"};
printLabel(myObj);  
```
```typescript
interface LabelledValue {
    label: string;
}

function printLabel(labelledObj: LabelledValue) {
    console.log(labelledObj.label);
}

let myObj = {size: 10, label: "Size 10 Object"};
printLabel(myObj);
```
## 3. Optional Properties(선택적 프로퍼티)
인터페이스의 모든 프로퍼티는 필수일 필요는 없습니다.
```typescript
interface SquareConfig {
    color?: string;
    width?: number;
}

function createSquare(config: SquareConfig): {color: string; area: number} {
    let newSquare = {color: "white", area: 100};
    if (config.color) {
        newSquare.color = config.color;
    }
    if (config.width) {
        newSquare.area = config.width * config.width;
    }
    return newSquare;
}

let mySquare = createSquare({color: "black"});
```
선택적 프로퍼티의 장점은 인터페이스의 일부가 아닌 프로퍼티의 사용을 방지하고 사용 가능한 프로퍼티를 열거할 수 있다는 것입니다.
 * SquareConfig 에서 color 프로퍼티를 잘못 입력했을 경우
```typescript
interface SquareConfig {
    color?: string;
    width?: number;
}

function createSquare(config: SquareConfig): { color: string; area: number } {
    let newSquare = {color: "white", area: 100};
    if (config.color) {
        // Error: Property 'clor' does not exist on type 'SquareConfig'
        newSquare.color = config.clor;
    }
    if (config.width) {
        newSquare.area = config.width * config.width;
    }
    return newSquare;
}

let mySquare = createSquare({color: "black"});
```
## 4. 읽기전용 프로퍼티 
일부 프로퍼티는 객체를 처음 만들때만 수정할 수 있어야 합니다. 
```typescript
interface Point {
    readonly x: number;
    readonly y: number;
}

let p1: Point = { x: 10, y: 20 };
p1.x = 5; // error!
```
TypeScript에는 `Array<T>`와 동일하지만 모든 수정가능한 메서드가 제거 된 `ReadonlyArray<T>` 타입이 있으므로 배열 생성 후 배열을 변경하지 않도록 할 수 있습니다.
```typescript
let a: number[] = [1, 2, 3, 4];
let ro: ReadonlyArray<number> = a;
ro[0] = 12; // error!
ro.push(5); // error!
ro.length = 100; // error!
a = ro; // error!

a = ro as number[];
```
**readonly vs const**<br>
readonly와 const 선언은 값에 읽기 전용 참조를 생성하지만 재할당이 되지 않는 공통점이 있지만,<br>
readonly는 프로퍼티 선언시, const는 변수를 선언할때 사용합니다.
## 5. 프로퍼티 접근 체크
위의 선택적 프로퍼티의 연장
SquareConfig에서 사용되지 않는 프로퍼티를 사용할 경우
```typescript
let mySquare = createSquare({ colour: "red", width: 100 });
```
type assertion을 이용하거나
```typescript
let mySquare = createSquare({ width: 100, opacity: 0.5 } as SquareConfig);
```
SquareConfig를 재정의 한다
```typescript
interface SquareConfig {
    color?: string;
    width?: number;
    [propName: string]: any;
}
```
## 6. Function type
```typescript
interface SearchFunc {
    (source: string, subString: string): boolean;
}
```
함수 파라미터는 한번에 하나씩, 서로 대응하는 각 해당 파라미터의 위치와 타입이 _check_ 됩니다.
타입을 전혀 지정하지 않은 경우 typeScript의 Contextual typing이 함수 `SearchFunc`타입의 파라미터에 직접 지정되므루 파라미터 타입을 유추 할 수 있습니다. 또한 함수 표현식의 리턴 아팁은 반환하는 값(여기에는 `false`밑 `true`)에 의해 암묵적으로 유추됩니다.
그리고 함수 타입이 올바른지 확인하기 위해 파라미터의 이름이 같을 필요는 없습니다.
```typescript
let mySearch: SearchFunc;
mySearch = function(source: string, subString: string) {
    let result = source.search(subString);
    return result > -1;
}
/////////////////////////////////////////////////////////
let mySearch: SearchFunc;
mySearch = function(src: string, sub: string): boolean {
    let result = src.search(sub);
    return result > -1;
}
/////////////////////////////////////////////////////////
let mySearch: SearchFunc;
mySearch = function(src, sub) {
    let result = src.search(sub);
    return result > -1;
}
```
## 7. Indexable type
```typescript
interface StringArray {
    [index: number]: string;
}
let myArray: StringArray;
myArray = ["Bob", "Fred"];
let myStr: string = myArray[0];
///////////////////////////////
let myStr: string = myArray['0'];
```
`StringArray` 인터페이스에서 `number`로 인덱스 될때 `string`값을 리턴한다는 것을 나타냅니다.  
지원되는 _Index signature_ 에는 문자열과 숫자 2가지 타입이 존재합니다. 두가지 타입의 인덱서를 모두 지원하는 경우에는 숫자열 인덱서에서 반환 된 형태는 문자열 인덱서에서 반환 된 형태의 하위 형태이어야 합니다. 이는 number를 사용하여 색인을 생성 할 때 JavaScript가 객체로 색인하기 전에 실제로 JavaScript를 문자열로 변환하기 때문입니다. 즉, 100 (number)로 인덱싱하는 것은 "100" (string)으로 인덱싱하는 것과 동일하므로 두 가지가 일관성이 있어야합니다.
```typescript
class Animal {
    name: string;
}
class Dog extends Animal {
    breed: string;
}
// Error: "문자열"로 색인을 생성하면 가끔 "Dog"가 생깁니다.
interface NotOkay {
    [x: number]: Animal;
    [x: string]: Dog;
}
```
``` typescript
interface NumberDictionary {
    [index: string]: number;
    length: number;    // ok, length is a number
    name: string;      // error, 'name'의 타입은 인덱서의 하위 타입이 아닙니다.
}
```
```typescript
interface ReadonlyStringArray {
    readonly [index: number]: string;
}
let myArray: ReadonlyStringArray = ["Alice", "Bob"];
myArray[2] = "Mallory"; // error!
```
## 8. Class type
### interface 구현
C# 및 Java와 같은 언어로 인터페이스를 사용하는 가장 일반적인 방법 중 하나는 클래스가 특정 계약을 준수하도록 명시적으로 적용하는 것입니다. TypeScript에서도 가능합니다.
```typescript
interface ClockInterface {
    currentTime: Date;
}
class Clock implements ClockInterface {
    currentTime: Date;
    constructor(h: number, m: number) { }
}
```
아래 예제에서 setTime과 마찬가지로 클래스에 구현된 인터페이스의 메소드를 설명 할 수도 있습니다.
```typescript
interface ClockInterface {
    currentTime: Date;
    setTime(d: Date);
}
class Clock implements ClockInterface {
    currentTime: Date;
    setTime(d: Date) {
        this.currentTime = d;
    }
    constructor(h: number, m: number) { }
}
```
인터페이스는 클래스의 `public`과 `private`이 아니라 `public`만을 기술할 수 있습니다. 그렇기 때문에 클래스를 사용하여 클래스 인스턴스의 `private`에 특정 타입이 있는지 확인할 수 없습니다.

### 클래스의 Static과 Instance의 차이점 ###
클래스와 인터페이스로 작업 할 때 클래스에는 Static 측면의 타입과 Instance 측면의 타입이라는 두 가지 유형이 있음을 명심하세요. Construct signature를 사용하여 인터페이스를 만들고 이 인터페이스를 _Implements_ 하는 클래스를 만들려고 하면 오류가 발생할 수 있습니다.
```typescript
interface ClockConstructor {
    new (hour: number, minute: number);
}
class Clock implements ClockConstructor {
    currentTime: Date;
    constructor(h: number, m: number) { }
}
```
이는 클래스가 인터페이스를 _Implements_ 할 때 클래스의 Instance 적인 면만 검사하기 때문입니다. 생성자는 Static 측면에 있으므로 이 Check에 포함되지 않습니다.

대신 클래스의 Static인 측면에서 직접 작업해야 합니다. 아래 예제에서 우리는 생성자를 위한 `ClockConstructor`와 인스턴스 메서드를 위한`ClockInterface`라는 두 개의 인터페이스를 정의합니다. 편의상 우리는 전달 된 타입의 인스턴스를 생성하는 생성자 함수 `createClock`도 같이 정의합니다.
```typescript
interface ClockConstructor {
    new (hour: number, minute: number): ClockInterface;
}
interface ClockInterface {
    tick();
}
function createClock(ctor:ClockConstructor, hour:number, minute:number): ClockInterface {
    return new ctor(hour, minute);
}
class DigitalClock implements ClockInterface {
    constructor(h: number, m: number) { }
    tick() {
        console.log("beep beep");
    }
}
class AnalogClock implements ClockInterface {
    constructor(h: number, m: number) { }
    tick() {
        console.log("tick tock");
    }
}
let digital = createClock(DigitalClock, 12, 17);
let analog = createClock(AnalogClock, 7, 32);
```
`createClock`의 첫번째 파라미터는 `ClockClonstructor` 타입이고 `createClock(AnalogClock, 7, 32)`에 `AnalogClock`이 올바른 Construct signature를 가지고 있는지를 검사합니다.
## 9. 인터페이스 확장
클래스와 마찬가지로 인터페이스는 서로를 확장 할 수 있습니다. 이렇게 하면 한 인터페이스의 구성원을 다른 인터페이스로 복사 할 수 있으므로 인터페이스를 재사용 가능한 구성 요소로 분리하는 방법을 보다 유연하게 사용 할 수 있습니다.
```typescript
interface Shape {
    color: string;
}
interface Square extends Shape {
    sideLength: number;
}
let square = <Square>{};
square.color = "blue";
square.sideLength = 10;
```
인터페이스는 한개뿐만 아니라 동시에 여러개의 인터페이스를 확장할 수 있습니다.
```typescript
interface Shape {
    color: string;
}
interface PenStroke {
    penWidth: number;
}
interface Square extends Shape, PenStroke {
    sideLength: number;
}
let square = <Square>{};
square.color = "blue";
square.sideLength = 10;
square.penWidth = 5.0;
```
## 10. 결합(Hybrid) 타입
인터페이스는 실제 JavaScript에서 제공되는 풍부한 타입을 나타낼 수 있습니다. JavaScript의 역동적이고 유연한 특성으로 인해 위에 설명 된 일부 타입의 조합으로 작동하는 객체가 종종 발생할 수 있습니다.
하이브리드 타입은 함수이기도 하면서 객체이기도 한 인터페이스다.
```typescript
interface Counter {
    (start: number): string;
    interval: number;
    reset(): void;
}
function getCounter(): Counter {
    let counter = <Counter>function (start: number) { };
    counter.interval = 123;
    counter.reset = function () { };
    return counter;
}
let c = getCounter();
c(10);
c.reset();
c.interval = 5.0;
```
## 11. 클래스 확장 인터페이스
인터페이스 유형이 클래스 타입을 확장 할 때 클래스 타입을 상속하지만 _Implements_ 된 내용은 상속되지 않습니다. 마치 인터페이스가 _implements_ 를 제공하지 않고 클래스의 모든 멤버를 선언 한 것과 같습니다. 인터페이스는 기본 클래스의 private 및 protected 멤버도 상속합니다. 즉, private 또는 protected 멤버가 있는 클래스를 확장하는 인터페이스를 만들면 해당 인터페이스 유형은 해당 클래스 또는 해당 클래스의 하위 클래스에서만 _implements_ 할 수 있습니다.
```typescript
class Control {
    private state: any;
}
interface SelectableControl extends Control {
    select(): void;
}
class Button extends Control {
    select() { }
}
class TextBox extends Control {
    select() { }
}
class Image {
    select() { }
}
class Location {
    select() { }
}
```
위의 예제에서, `SelectableControl`은 private `state` 속성을 포함하여 `Control`의 모든 멤버를 포함합니다. `state`는 private 멤버이기 때문에 `Control`의 자손만 `SelectableControl`을 구현할 수 있습니다. 왜냐하면 `Control`의 자손들만이 같은 선언에서 유래 된
private `state` 멤버를 가질 것이기 때문입니다. 이는 private 멤버들이 호환 가능해야 한다는 요구 사항입니다.

`Control` 클래스 안에서 `SelectableControl` 인스턴스를 통해 private `state` 멤버에 접근 할 수 있습니다. 효율적으로 `SelectableControl`은 `select` 메소드를 가진 것으로 알려진 `Control`과 같은 역할을 합니다. `Button`과 `TextBox` 클래스는`SelectableControl`의 하위 타입입니다. (왜냐하면 둘 다 `Control`을 상속 받았고 `select` 메소드를 가졌기 때문입니다), 하지만 `Image` 클래스와 `Location` 클래스는 그렇지 않습니다.