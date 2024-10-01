- officecrypto-tool은 Buffer API를 사용해서 브라우저에서 동작하지 않음.
- 브라우저에서 동작하는 코드로 변환하는 작업.

## 사전 지식
### Endian
> https://developer.mozilla.org/ko/docs/Glossary/Endianness

- 숫자를 구성하는 바이트를 컴퓨터가 정렬하는 방법
- 메모리의 저장 공간은 인덱스 또는 주소를 가지고 있음
  - 각각의 바이트는 8비트 숫자(`0x00`이상 `0xff` 이하)를 저장할 수 있음
  - 그보다 큰 숫자에 대해서는 두 개 이상의 바이트가 필요함

#### little endian
- 모든 Intel 프로세서가 사용하는 방법
- 지금까지 가장 많이 쓰이는 방법
- 리틀 엔디언은 작은 단위부터 정렬하는 방식으로, 가장 작은 단위의 바이트가 맨 앞 혹은 앞쪽 주소를 차지함
- 이 방식은 유럽식 날짜 표기(31-12-2050)에 대입할 수 있음

#### big endian  

## Buffer
> - https://github.com/zurmokeeper/officecrypto-tool/blob/main/index.js#L111
> - https://github.com/zurmokeeper/officecrypto-tool/blob/main/src/crypto/ecma376_standard.js

```js
// 용도: Buffer API 지원 여부를 판단함

// Node.js
Buffer.isBuffer

// Browser
ArrayBuffer.isView()
```

```js
// 용도: UTF-16 Little Endian 인코딩으로 바이트 배열로 반환

// Node.js
Buffer.from(password, 'utf16le')

// Browser
// https://www.npmjs.com/package/utf16le-encoding 활용
```

```js
// 용도: size 만큼 빈 값을 채워서 신규 Buffer를 만듬
// Node.js
Buffer.alloc(4)

// Browser
new ArrayBuffer(4)
```

```js
// 32비트 부호 없는 정수를 little-endian 방식으로 저장
// Node.js
Buffer.alloc(4)
  .writeUint32LE(i, 0)

// Browser
// Uint8Array를 변경
```

```js
// Node.js
Buffer.alloc(64, 0x36).slice()

// Browser
ArrayBuffer.slice
```

```js
// Node.js
Buffer.concat()
```

```js
// Node.js
Buffer.alloc(224)
  .write_shift(2, 0x0004, 'uft16le')
```

## Crypto
```js
// Node.js
crypto.randomBytes()

// Browser
Crypto.getRandomValues()
```

```js
// Node.js
crypto.createHash('sha1')
  .update(salt)
  .update(passwordBuf)
  .digest()
```

```js
// Node.js
crypto
  .createCipheriv('aes-128-ecb', key, Buffer.alloc(0))
  .setAutoPadding(false)
  .update()
  .final()
```