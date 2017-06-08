# TypeScript 핸드북 3 - 인터페이스(interface)

## 1. 소개
TypeScript의 핵심 원리 중 하나는 type-checking이 값의 형태(shape)에 초점을 맞춘다는 것입니다. 

## 2. 첫번째 인터페이스

<pre><code>function printLabel(labelledObj: { label: string }) {
    console.log(labelledObj.label);
}
let myObj = {size: 10, label: "Size 10 Object"};
printLabel(myObj);</code></pre>
<pre><code>interface LabelledValue {
    label: string;
}
function printLabel(labelledObj: LabelledValue) {
    console.log(labelledObj.label);
}
let myObj = {size: 10, label: "Size 10 Object"};
printLabel(myObj);</pre></code>
## 3. Optional Properties(선택적 프로퍼티)