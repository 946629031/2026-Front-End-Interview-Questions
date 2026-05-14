1. 事件循环 / 异步
易记版（口诀）
同步先执行，
微任务插队，
宏任务最后排队。

执行顺序：

同步代码
↓
微任务（Promise.then）
↓
宏任务（setTimeout）

比喻：

同步任务 = 正在办业务的人
微任务 = VIP插队
宏任务 = 普通排队
正式版答案

JavaScript 是单线程语言，为了实现异步操作，浏览器提供了 Event Loop（事件循环）机制。

执行流程：

同步代码
→ 微任务队列
→ 宏任务队列
→ 下一轮循环

常见微任务：

Promise.then
queueMicrotask
MutationObserver

常见宏任务：

setTimeout
setInterval
DOM事件
Ajax回调

微任务优先级高于宏任务。

完整深入版答案

JavaScript 主线程只有一个。

当代码执行时：

同步任务进入调用栈
异步任务交给浏览器线程处理
异步完成后进入任务队列
主线程空闲后再执行

示例：

console.log('1')

setTimeout(() => {
  console.log('2')
}, 0)

Promise.resolve().then(() => {
  console.log('3')
})

console.log('4')

输出：

1
4
3
2

执行过程：

1. console.log(1) 同步执行
2. setTimeout 放入宏任务队列
3. Promise.then 放入微任务队列
4. console.log(4) 同步执行
5. 清空微任务 → 输出3
6. 执行宏任务 → 输出2

面试高级说法：

Event Loop 的核心是：每执行完一个宏任务，都会立即清空当前所有微任务，然后再进入下一轮宏任务执行。

2. Vue / React 响应式原理
易记版（口诀）

Vue2：

defineProperty 劫持属性

Vue3：

Proxy 代理整个对象

React：

状态变化 → 组件重新执行

比喻：

Vue = 自动感应灯
React = 手动按开关刷新
正式版答案

Vue 的响应式本质是：

数据变化 → 自动通知视图更新

Vue2 使用：

Object.defineProperty

Vue3 使用：

Proxy

React 本质是：

状态驱动视图

通过：

setState/useState

触发组件重新执行。

完整深入版答案

Vue2 示例：

const obj = {
  name: '张三'
}

Object.defineProperty(obj, 'name', {
  get() {
    console.log('读取')
    return '张三'
  },
  set(value) {
    console.log('修改:', value)
  }
})

obj.name
obj.name = '李四'

Vue2 缺点：

1. 无法监听新增属性
2. 无法监听删除属性
3. 数组监听不完整

Vue3 使用 Proxy：

const state = new Proxy(
  { name: '张三' },
  {
    get(target, key) {
      console.log('读取')
      return target[key]
    },
    set(target, key, value) {
      console.log('修改')
      target[key] = value
      return true
    }
  }
)

React 示例：

function App() {
  const [count, setCount] = useState(0)

  return (
    <button onClick={() => setCount(count + 1)}>
      {count}
    </button>
  )
}

React 执行流程：

setState
↓
组件重新执行
↓
生成新 Virtual DOM
↓
diff 对比
↓
更新真实 DOM

面试高级说法：

Vue 更偏向细粒度依赖收集，谁依赖数据就更新谁；React 更偏向组件级重新执行，再通过 diff 减少 DOM 更新。

3. 闭包
易记版（口诀）
函数套函数，
内部拿外部，
变量不会销毁。

比喻：

函数背了一个小书包，
里面保存外部变量。
正式版答案

闭包是指：

内部函数访问外部函数变量

即使外部函数已经执行完，变量依然不会被销毁。

本质：

函数 + 词法作用域
完整深入版答案

示例：

function outer() {
  let count = 0

  return function () {
    count++
    console.log(count)
  }
}

const fn = outer()

fn()
fn()
fn()

输出：

1
2
3

原因：

内部函数一直引用 count，
导致 count 无法释放。

应用场景：

1. 数据私有化
2. 缓存数据
3. 防抖节流
4. 柯里化

数据私有化：

function createUser() {
  let name = '张三'

  return {
    getName() {
      return name
    }
  }
}

面试高级说法：

闭包本质是函数在创建时形成的词法作用域链。内部函数持有对外部变量的引用，所以变量生命周期被延长。

4. Promise
易记版（口诀）
pending 等待中，
fulfilled 成功，
rejected 失败。

then：

then 返回新 Promise，
所以能链式调用。
正式版答案

Promise 是 JavaScript 的异步解决方案，用于解决回调地狱问题。

状态：

pending
fulfilled
rejected

状态一旦改变不可逆。

完整深入版答案

示例：

const p = new Promise((resolve, reject) => {
  setTimeout(() => {
    resolve('成功')
  }, 1000)
})

p.then(res => {
  console.log(res)
})

链式调用：

Promise.resolve(1)
  .then(res => {
    return res + 1
  })
  .then(res => {
    console.log(res)
  })

错误捕获：

Promise.resolve()
  .then(() => {
    throw new Error('出错')
  })
  .catch(err => {
    console.log(err)
  })

async/await：

async function getData() {
  const res = await fetch('/api/user')
  const data = await res.json()

  console.log(data)
}

面试高级说法：

Promise 本质是一个异步状态机。then 会返回新的 Promise，从而实现链式调用和错误冒泡。

5. SSE / WebSocket
易记版（口诀）

SSE：

服务器单向广播

WebSocket：

客户端服务端实时聊天
正式版答案

SSE：

服务端单向推送

WebSocket：

双向实时通信

WebSocket 更适合聊天室、游戏等实时交互。

完整深入版答案

SSE：

const eventSource = new EventSource('/api/message')

eventSource.onmessage = e => {
  console.log(e.data)
}

WebSocket：

const ws = new WebSocket('ws://localhost:3000')

ws.onopen = () => {
  ws.send('hello')
}

ws.onmessage = e => {
  console.log(e.data)
}

区别：

SSE	WebSocket
单向	双向
HTTP协议	ws协议
更简单	更灵活

AI 打字机：

适合 SSE

聊天室：

适合 WebSocket

面试高级说法：

WebSocket 建立连接后不会重复 HTTP 握手，因此实时通信性能更高。

6. 虚拟列表
易记版（口诀）
只渲染可视区域，
看不见的不渲染。
正式版答案

虚拟列表是一种长列表优化方案。

核心：

减少 DOM 数量

只渲染：

可视区域 + 缓冲区
完整深入版答案

问题：

10000个 DOM 会导致卡顿

虚拟列表：

屏幕只显示20条
那就只创建20个DOM

核心逻辑：

const startIndex = Math.floor(scrollTop / itemHeight)

React 示例：

const visibleList = list.slice(startIndex, endIndex)

整体高度撑开：

height = list.length * itemHeight

面试高级说法：

虚拟列表本质是空间换时间，通过复用少量 DOM 来降低渲染成本。

7. 性能优化
易记版（口诀）
少请求，
少体积，
少渲染。
正式版答案

性能优化主要分：

网络优化
代码优化
渲染优化
完整深入版答案

网络：

CDN
gzip
HTTP/2
缓存

代码：

Tree Shaking
懒加载
按需加载

Vue 懒加载：

component: () => import('./User.vue')

React：

const User = React.lazy(() => import('./User'))

渲染：

虚拟列表
防抖节流
减少重排重绘

面试高级说法：

性能优化不能只背方案，要能定位瓶颈来源，比如网络慢、CPU高、DOM多、JS执行时间长等。

8. 缓存策略
易记版（口诀）
强缓存看 cache-control，
协商缓存看 etag。
正式版答案

缓存分：

强缓存
协商缓存

强缓存：

不请求服务器

协商缓存：

请求服务器确认资源是否变化
完整深入版答案

强缓存：

Cache-Control: max-age=3600

协商缓存：

ETag
If-None-Match

流程：

先看强缓存
强缓存失效
再走协商缓存

304：

资源没变

面试高级说法：

一般静态资源带 hash 后会设置长期强缓存，HTML 文件使用协商缓存保证页面更新。

9. TypeScript
易记版（口诀）
TS = JS + 类型系统
正式版答案

TypeScript 可以：

编译阶段发现错误
提高可维护性
增强 IDE 提示
完整深入版答案

定义类型：

let name: string = '张三'

接口：

interface User {
  name: string
  age: number
}

泛型：

function fn<T>(value: T): T {
  return value
}

面试高级说法：

TypeScript 最大价值是在大型项目和多人协作中约束数据结构，降低运行时错误。

10. 防抖 / 节流
易记版（口诀）

防抖：

最后一次才执行

节流：

固定时间执行一次
正式版答案

防抖：

连续触发只执行最后一次

节流：

固定时间内只执行一次
完整深入版答案

防抖：

function debounce(fn, delay) {
  let timer

  return function () {
    clearTimeout(timer)

    timer = setTimeout(() => {
      fn()
    }, delay)
  }
}

节流：

function throttle(fn, delay) {
  let last = 0

  return function () {
    const now = Date.now()

    if (now - last > delay) {
      fn()
      last = now
    }
  }
}

面试高级说法：

防抖适合输入类场景，节流适合高频事件场景，比如滚动监听。








11. HTTP / HTTPS 协议
易记版（口诀）
HTTP 明文跑，
HTTPS 加把锁。

HTTPS 核心：

证书验身份，
非对称换钥匙，
对称传数据。
正式版答案

HTTP 是超文本传输协议，主要用于客户端和服务器之间传输数据。

HTTPS 是在 HTTP 基础上增加了 SSL/TLS 加密层，解决了 HTTP 明文传输不安全的问题。

HTTPS 主要解决三个问题：

1. 防窃听
2. 防篡改
3. 身份认证
完整深入版答案

HTTP 请求示例：

GET /api/user HTTP/1.1
Host: example.com

HTTP 的问题：

数据是明文的
中间人可以看到内容
数据可能被篡改
无法确认服务器身份

HTTPS 流程：

1. 客户端请求服务器
2. 服务器返回 SSL 证书
3. 客户端验证证书是否合法
4. 双方协商生成会话密钥
5. 后续数据用对称加密传输

为什么不用非对称加密传所有数据？

因为非对称加密慢，
所以只用它交换密钥，
真正传输数据用对称加密。

面试高级说法：

HTTPS 本质是 HTTP + TLS。它不是替代 HTTP，而是在 HTTP 传输前增加安全层，通过证书验证身份，通过加密保证数据传输安全。

12. 跨域 / CORS
易记版（口诀）
协议、域名、端口，
有一个不同就是跨域。

CORS：

服务器点头，
浏览器才放行。
正式版答案

跨域是浏览器同源策略导致的限制。

同源要求：

协议相同
域名相同
端口相同

只要有一个不同，就是跨域。

CORS 是解决跨域的常见方式，需要服务端设置响应头：

Access-Control-Allow-Origin
完整深入版答案

例如：

http://a.com:80
https://a.com:80

协议不同，跨域。

http://a.com
http://b.com

域名不同，跨域。

http://a.com:3000
http://a.com:8080

端口不同，跨域。

服务端设置 CORS：

app.use((req, res, next) => {
  res.setHeader('Access-Control-Allow-Origin', 'http://localhost:3000')
  res.setHeader('Access-Control-Allow-Methods', 'GET,POST,PUT,DELETE')
  res.setHeader('Access-Control-Allow-Headers', 'Content-Type')
  next()
})

前端请求：

fetch('http://localhost:8080/api/user')

如果需要携带 cookie：

fetch('http://localhost:8080/api/user', {
  credentials: 'include'
})

服务端还要配置：

Access-Control-Allow-Credentials: true
Access-Control-Allow-Origin: http://localhost:3000

注意：

携带 cookie 时，Access-Control-Allow-Origin 不能是 *

面试高级说法：

跨域不是服务器不能访问，而是浏览器基于安全策略拦截了响应。CORS 的本质是服务器通过响应头告诉浏览器：这个来源可以访问我的资源。

13. Web Worker
易记版（口诀）
主线程管页面，
Worker 干重活。

注意：

Worker 能计算，
不能操作 DOM。
正式版答案

Web Worker 是浏览器提供的多线程能力，可以把耗时任务放到子线程中执行，避免阻塞主线程，提升页面流畅度。

适合场景：

大量计算
图片压缩
文件解析
大数据处理

限制：

不能直接操作 DOM
只能通过 postMessage 通信
完整深入版答案

主线程代码：

const worker = new Worker('./worker.js')

worker.postMessage({
  count: 100000000
})

worker.onmessage = function (event) {
  console.log('计算结果:', event.data)
}

worker.js：

self.onmessage = function (event) {
  const { count } = event.data

  let sum = 0

  for (let i = 0; i < count; i++) {
    sum += i
  }

  self.postMessage(sum)
}

为什么需要 Web Worker？

如果在主线程执行：

let sum = 0

for (let i = 0; i < 100000000; i++) {
  sum += i
}

页面可能会卡死，因为 JS 主线程被占满，用户点击、滚动、渲染都无法及时响应。

使用 Worker 后：

主线程继续负责 UI
Worker 负责计算
计算完成后通知主线程

面试高级说法：

Web Worker 适合 CPU 密集型任务。它不能操作 DOM，因为 DOM 属于主线程环境，所以 Worker 和主线程之间只能通过消息机制通信。

14. 数据类型判断
易记版（口诀）
typeof 看基础，
instanceof 看原型，
toString 最准确。
正式版答案

JavaScript 中常见的数据类型判断方式有：

typeof
instanceof
Array.isArray
Object.prototype.toString.call()

typeof 适合判断基础类型。

instanceof 适合判断对象是否属于某个构造函数。

Object.prototype.toString.call() 最通用。

完整深入版答案

typeof 示例：

typeof 'hello' // string
typeof 123 // number
typeof true // boolean
typeof undefined // undefined
typeof function () {} // function

但是：

typeof null // object
typeof [] // object
typeof {} // object

所以 typeof 判断对象不够准确。

判断数组：

Array.isArray([]) // true

instanceof：

[] instanceof Array // true
{} instanceof Object // true

最准确方式：

Object.prototype.toString.call([])

输出：

'[object Array]'

封装工具函数：

function getType(value) {
  return Object.prototype.toString
    .call(value)
    .slice(8, -1)
    .toLowerCase()
}

console.log(getType([])) // array
console.log(getType({})) // object
console.log(getType(null)) // null
console.log(getType(new Date())) // date
console.log(getType(/abc/)) // regexp

面试高级说法：

typeof 对基础类型比较方便，但 null 和对象都会返回 object。实际项目中，如果要准确判断复杂类型，推荐使用 Object.prototype.toString.call。

15. Git 操作
易记版（口诀）
工作区改代码，
add 到暂存区，
commit 到本地仓库，
push 到远程仓库。
正式版答案

Git 是分布式版本控制工具。

常见区域：

工作区
暂存区
本地仓库
远程仓库

常见命令：

git status
git add .
git commit -m "message"
git pull
git push
git branch
git checkout
git merge
完整深入版答案

查看状态：

git status

提交代码：

git add .
git commit -m "feat: add login page"
git push origin main

创建分支：

git checkout -b feature/login

切换分支：

git checkout main

合并分支：

git merge feature/login

拉取远程代码：

git pull origin main

撤销工作区修改：

git checkout -- file.js

撤销暂存区：

git reset HEAD file.js

查看提交记录：

git log --oneline

面试中可以讲工作流程：

1. 从 main/master 拉最新代码
2. 新建 feature 分支开发
3. 提交 commit
4. push 到远程
5. 提 PR
6. Code Review
7. 合并到主分支

面试高级说法：

Git 的核心是管理代码版本和协作流程。实际团队开发中，不建议直接在主分支开发，一般通过功能分支 + PR + Code Review 的方式保证代码质量。

16. 设计模式
易记版（口诀）
单例保唯一，
工厂负责造，
观察者负责通知，
策略消灭 if else。
正式版答案

设计模式是对常见代码设计问题的经验总结，用来提升代码的可维护性、扩展性和复用性。

前端常见设计模式：

单例模式
工厂模式
观察者模式
发布订阅模式
策略模式
代理模式
完整深入版答案
1. 单例模式

保证一个类只有一个实例。

class Store {
  constructor() {
    if (Store.instance) {
      return Store.instance
    }

    Store.instance = this
  }
}

const s1 = new Store()
const s2 = new Store()

console.log(s1 === s2) // true

常见场景：

全局状态管理
弹窗实例
全局配置
2. 工厂模式

把创建对象的逻辑封装起来。

function createUser(role) {
  if (role === 'admin') {
    return {
      role: 'admin',
      permissions: ['add', 'delete', 'edit']
    }
  }

  return {
    role: 'user',
    permissions: ['view']
  }
}

const admin = createUser('admin')
3. 观察者模式

一个对象变化，通知多个观察者。

class Subject {
  constructor() {
    this.observers = []
  }

  add(observer) {
    this.observers.push(observer)
  }

  notify(data) {
    this.observers.forEach(observer => observer.update(data))
  }
}

class Observer {
  update(data) {
    console.log('收到通知:', data)
  }
}

const subject = new Subject()
const observer = new Observer()

subject.add(observer)
subject.notify('数据变化了')
4. 策略模式

用对象映射替代大量 if else。

const strategies = {
  vip(price) {
    return price * 0.8
  },
  normal(price) {
    return price
  },
  newUser(price) {
    return price * 0.5
  }
}

function getPrice(type, price) {
  return strategies[type](price)
}

console.log(getPrice('vip', 100)) // 80

面试高级说法：

设计模式不是为了套概念，而是为了解决代码扩展问题。比如策略模式可以减少 if else，观察者模式适合状态变化通知，单例模式适合全局唯一实例。

17. 排序算法
易记版（口诀）
冒泡两两比，
选择找最小，
插入像打牌，
快排分左右，
归并先拆再合。
正式版答案

前端面试常见排序算法包括：

冒泡排序
选择排序
插入排序
快速排序
归并排序

重点掌握：

时间复杂度
空间复杂度
排序思想
代码实现
完整深入版答案
1. 冒泡排序

思想：

相邻两个元素比较，大的往后冒泡

代码：

function bubbleSort(arr) {
  const list = [...arr]

  for (let i = 0; i < list.length - 1; i++) {
    for (let j = 0; j < list.length - 1 - i; j++) {
      if (list[j] > list[j + 1]) {
        ;[list[j], list[j + 1]] = [list[j + 1], list[j]]
      }
    }
  }

  return list
}

console.log(bubbleSort([5, 3, 1, 4, 2]))

复杂度：

时间复杂度：O(n²)
空间复杂度：O(1)
2. 快速排序

思想：

选一个基准值
比它小的放左边
比它大的放右边
递归排序左右两边

代码：

function quickSort(arr) {
  if (arr.length <= 1) return arr

  const pivot = arr[0]
  const left = []
  const right = []

  for (let i = 1; i < arr.length; i++) {
    if (arr[i] < pivot) {
      left.push(arr[i])
    } else {
      right.push(arr[i])
    }
  }

  return [...quickSort(left), pivot, ...quickSort(right)]
}

console.log(quickSort([5, 3, 1, 4, 2]))

复杂度：

平均时间复杂度：O(nlogn)
最坏时间复杂度：O(n²)
空间复杂度：O(logn) 到 O(n)
3. 插入排序

思想：

像打扑克牌一样，
把当前元素插入到前面已排序区域的正确位置。

代码：

function insertSort(arr) {
  const list = [...arr]

  for (let i = 1; i < list.length; i++) {
    const current = list[i]
    let j = i - 1

    while (j >= 0 && list[j] > current) {
      list[j + 1] = list[j]
      j--
    }

    list[j + 1] = current
  }

  return list
}

console.log(insertSort([5, 3, 1, 4, 2]))

面试高级说法：

排序算法面试重点不只是会写代码，还要能说明算法思想和复杂度。前端最常考的是快排，因为它能体现递归、分治和复杂度分析能力。