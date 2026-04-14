# 反模式记录

## 编码反模式

### 1. 万能 try-catch
```javascript
// ❌ 吞掉所有错误，调试噩梦
try { doEverything() } catch(e) { console.log(e) }

// ✅ 精确捕获，明确处理
try {
  const data = await fetchApi()
} catch(e) {
  if (e instanceof NetworkError) return fallbackData
  throw e  // 未知错误继续抛出
}
```

### 2. 回调地狱 / Promise 嵌套
```javascript
// ❌
getUser().then(user => getOrders(user.id).then(orders => ...))

// ✅
const user = await getUser()
const orders = await getOrders(user.id)
```

### 3. 过早优化
在没有性能数据支撑时做的"优化"，通常只是增加了复杂度。先让它工作，再测量，最后优化。

### 4. 硬编码配置
```javascript
// ❌
const API_URL = 'https://api.example.com'

// ✅
const API_URL = process.env.API_URL ?? 'http://localhost:3000'
```

## 架构反模式

### 1. God Object
一个类/模块承担过多职责 → 拆分为多个单一职责的模块

### 2. 复制粘贴编程
同样的逻辑出现 3 次以上 → 提取公共函数

### 3. 过度抽象
只有一个实现的接口/抽象类 → 等到真正需要多态时再抽象（YAGNI）

---

> 持续更新：每次踩坑后记录到这里，避免重复犯错
