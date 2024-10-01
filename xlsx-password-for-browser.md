- officecrypto-tool은 Buffer API를 사용해서 브라우저에서 동작하지 않음.
- 브라우저에서 동작하는 코드로 변환하는 작업.

## 필요한 Buffer API 수집
> - https://github.com/zurmokeeper/officecrypto-tool/blob/main/index.js#L111
> - https://github.com/zurmokeeper/officecrypto-tool/blob/main/src/crypto/ecma376_standard.js

- Buffer.isBuffer
- Buffer.from(password, 'utf16le')
  - 용도: UTF-16 Little Endian 인코딩으로 바이트 배열로 반환
  - https://www.npmjs.com/package/utf16le-encoding 활용
- Buffer.alloc(4)
  - 용도: size 만큼 빈 값을 채워서 신규 Buffer를 만듬
  - new ArrayBuffer(4)
- Buffer.alloc(4).writeUint32LE(i, 0)
  - 32비트 부호 없는 정수를 little-endian 방식으로 저장
  - Uint8Array를 변경
- Buffer.alloc(64, 0x36).slice()
  - ArrayBuffer.slice
- Buffer.concat()
- Buffer.alloc(224).write_shift(2, 0x0004, 'uft16le')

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