_Sức mạnh của NodeJS cũng chính là vấn đề của các bạn mới học NodeJS. Đó chính là non-blocking IO single thread._

_Nó chạy đơn luồng. Bạn phải làm như thế nào đó để dùng chính luồng này để xử lý toàn bộ sự kiện của website cho tất cả mọi người._

**Nên việc hiểu được Event Loop là hết sức quan trọng đối với người mới trong việc kiểm soát, xử lý dữ liệu đơn luồng và hơn thế nữa làm thế nào để code của bạn chạy với hiệu suốt tốt nhất. Tránh bị Blocking**


# Blocking the event loop

Không biết bạn đã từng trãi qua chưa, nhưng mình đã từng viết React. Nó xuất hiện tình trạng website như load xong rồi. Tuy nhiên bạn không thể nào cuộn chuột, click vào các menu hoặc nói thẳng ra là chẵng làm được cái gì hết trong khi web đang load. 

Hãy nhìn lên thanh trạng thái... nó đã xong rồi. Tuy nhiên là chẵng làm được gì cả. Thật sự là chẵng làm gì được cả.

Do đó, người ta sẽ không sử dụng Promise và async/ await nhiều thay vì dùng **callback**

# The call stack

Chúng ta có đoạn code nhu sau:

`const bar = () => console.log('bar')`

`const baz = () => console.log('baz')`

`const foo = () => {`
  `console.log('foo')`
  `bar()`
  `baz()`
`}`

`foo()`

[xem ví dụ](https://glitch.com/~nodejs-dev-0029-01)

Nó sẽ chạy như hình: ![callback image](https://nodejs.dev/static/be55515b9343074d00b43de88c495331/177ab/call-stack-second-example.png)

Hãy nghiền ngẫm hình nếu như bạn chưa hiểu ý nó nói gì. Nó chạy hết các hàng đợi rồi dừng lại _ảnh cuối_. Bạn có thể xem màn hình in ra như sau:

![print screen](https://nodejs.dev/static/ca404c319c6fc595497d5dc097d469ff/101aa/execution-order-first-example.png)

**Mọi thứ thật bình thường như các ngôn ngữ lập trình khác. Chẵng có gì để nói ở đây cả. Tuy nhiên, ta hãy đi đến ví dụ tiếp theo**

`const bar = () => console.log('bar')`

`const baz = () => console.log('baz')`

`const foo = () => {`
  `console.log('foo')`
  `setTimeout(bar, 0)`
  `baz()`
`}`

`foo()`

[Xem ví dụ](https://glitch.com/~nodejs-dev-0029-02)

Và kết quả sẽ là :
> foo

> baz

> bar

Khi mã này chạy, đầu tiên foo () được gọi. Bên trong foo () trước tiên nó chạy qua setTimeout, chuyển qua bar, sau đó chạy qua baz ().

Tại thời điểm này, ngăn xếp cuộc gọi trông như thế này:
![](https://nodejs.dev/static/be55515b9343074d00b43de88c495331/177ab/call-stack-second-example.png)

và tuần tự như sau:

![](https://nodejs.dev/static/585ff3207d814911a7e44d55fbde483b/1ee5b/execution-order-second-example.png)

Tại sao chuyện này đang xảy ra?

# The Message Queue

khi bạn gọi hàm `setTimeout`, thật sự trình duyệt chẵng biết bạn set cho nó bao nhiêu. Nó sẽ xếp độ ưu tiên của hàm này sau các hàm không có `setTimeout` mặc dù bạn để thời gian đợi là `0`. 

Việc setTimeout cũng như một function khi bạn `onClick` vào một cái nút để gọi sự kiện cũng có thể các sự kiện DOM như `onLoad`.

Nó là chậm nhất. Tại sao chậm nhất? Bạn hãy xem tiếp 1 ví dụ so sánh với `Promise` phía dưới đây:

# ES6 Job Queue

`const bar = () => console.log('bar')`

`const baz = () => console.log('baz')`

`const foo = () => {`
  `console.log('foo')`
  `setTimeout(bar, 0)`
  `new Promise((resolve, reject) =>`
    `resolve('should be right after baz, before bar')`
  `).then(resolve => console.log(resolve))`
  `baz()`
`}`

`foo()`

[Demo tại đây](https://glitch.com/~nodejs-dev-0029-03)

Kết quả sẽ là:

> foo

> baz

> should be right after baz, before bar

> bar

Đó là một sự khác biệt lớn giữa Promise (và Async / await, được xây dựng dựa trên Promise). 

# Tói Lại

Chức năng sẽ thực hiện Function thông thường trước, sau đó đến Promise, và cuối cùng là setTimeout.

