> - https://github.com/zurmokeeper/officecrypto-tool/blob/main/index.js#L111
> - https://github.com/zurmokeeper/officecrypto-tool/blob/main/src/crypto/ecma376_standard.js

- officecrypto-tool은 Buffer API를 사용해서 브라우저에서 동작하지 않음.
- 브라우저에서 동작하는 코드로 변환하는 작업.

## 사전 지식
- [Endian](Endian)
- [Crypto 101](https://www.crypto101.io/)

## Buffer
Node.js의 Buffer를 브라우저에서 동작하는 ArrayBuffer로 변환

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
function str2ab(str) {
  const buf = new ArrayBuffer(str.length * 2) // 2 bytes for each char
  const bufView = new Uint16Array(buf)

  for (let i = 0, strLen = str.length; i < strLen; i++) {
    bufView[i] = str.charCodeAt(i);
  }

  return buf;
}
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
  .writeUint32LE(value, 0) // writeUint32LE(value, offset)

// Browser
const arrBuf = new ArrayBuffer(4);
const view = new DataView(arrBuf);
view.setUint32(0, value, true); // setUint32(offset, value, littleEndian)
```

```js
// Node.js
Buffer.alloc(64, 0x36)

// Browser
const arrBuf = new ArrayBuffer(64);
const uint8 = new Uint8Array(arrBuf);
uint8.fill(0x36);
```

```js
// Node.js
Buffer.alloc(64).slice(0, 20)

// Browser
const arrBuf = new ArrayBuffer(10);
const slicedArrBuf = arrBuf.slice(0, 5);
```

```js
// Node.js
const buf1 = Buffer.alloc(1);
const buf2 = Buffer.alloc(1);
const concatedBuf = Buffer.concat([buf1, buf2]);

// Browser
const arrBuf1 = new ArrayBuffer(1);
const arrBuf2 = new ArrayBuffer(1);
const concatedArrBuf = new Uint8Array([arrBuf1, arrBuf2]);
```

```js
const cfb = require("cfb");

// Node.js
const buf = Buffer.alloc(2);

cfb.utils.prep_blob(buf, 0);
buf.write_shift(2, 0x0004);

// Browser
const arrBuf = new ArrayBuffer(2);
const view = new Uint8Array(arrBuf);

cfb.utils.prep_blob(view, 0);
view.write_shift(2, 0x0004);
```

```js
const cfb = require("cfb");

// Node.js
const buf = Buffer.alloc(6);

cfb.utils.prep_blob(buf, 0);
buf.write_shift(6, "abc", "utf16le");

// Browser
const arrBuf = new ArrayBuffer(6);
const view = new Uint8Array(arrBuf);

cfb.utils.prep_blob(view, 0);
view.write_shift(6, "abc", "utf16le");
```

## Crypto
Node.js에서만 제공하는 Crypto API를 Browser에서 제공하는 Crypto API로 변환

```js
// Node.js
crypto.randomBytes(2)

// Browser
const arrBuf = new ArrayBuffer(2);
const view = new Uint8Array(arrBuf);
crypto.getRandomValues(view);
```

```js
// Node.js
crypto.createHash('sha1')
  .update('password')
  .digest()

// Browser
async function digestMessage(message) {
  const encoder = new TextEncoder();
  const data = encoder.encode(message);
  const hash = await window.crypto.subtle.digest("SHA-1", data);
  return hash;
}
```

```js
// Node.js
crypto
  .createCipheriv('aes-128-ecb', key, Buffer.alloc(0))
  .setAutoPadding(false)
  .update()
  .final()
```