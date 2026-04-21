## Available Helpers
**BitWarp Networking** includes auxiliary classes that can simplify working with various types of data and commands. You can study them in more detail in this section.

> This section includes a class reference from **v.1.0.0** of **BitWarp Networking** library.

**The presented helper classes:**
| Class | Description |
| ----- | ----------- |
| ``ParseUtils`` | Parsing helpers |
| ``FormatUtils`` | Formatting helpers |
| ``BinaryConverter`` | Binary data conversion helpers |
| ``URIConverter`` | URI conversion helpers |

---

### ``ParseUtils`` Class Reference
| Method / Field | Args | Returns | Description |
| -------------- | ---- | ------- | ----------- |
| ``bool()``     | bool {``string`` ``number``} | ``boolean`` | Convert number / string to boolean |
| ``bigInt()``   | input {``number`` ``bigint`` ``string`` ``boolean`` | ``bigint`` | Parse BigInt from number / string / boolean / bigint |
| ``number()``   | input {``any``} | ``number`` | Convert any value to number |

**Usage examples:**
```typescript
let isCompete = "true";
if(ParseUtils.bool(isComplete)) {
  // Will destinated
}
```

### ``FormatUtils`` Class Referenece
| Method / Field | Args | Returns | Description |
| -------------- | ---- | ------- | ----------- |
| ``range()``    | value {``number``} <br/> from ? {``number``} <br/> to ? {``number``} | ``number`` | Returns ranged value. For example from 0 to 10 |
| ``formatDate()`` | dateInput {``Date`` ``string`` ``number``} <br/> mask {``string``} <br/> options {``FormatDateOptions``} | ``string`` | Returns formatted date using mask (for example: "{{dd}}.{{mm}}.{{YYYY}} {{HH}}:{{ii}}:{{ss}}") |

**Usage examples:**
```typescript
// Range usage example
let unranged = 50;
let ranged = FormatUtils.range(unranged, 0, 25); // Returns 24

// Format date example
let myDate = new Date();
let formatted = FormatUtils.formatDate(myDate, "{{dd}}.{{mm}}.{{YYYY}}");
console.log(formatted); // 22.02.2026
```

### ``BinaryConverter`` Class Reference
| Method / Field | Args | Returns | Description |
| -------------- | ---- | ------- | ----------- |
| ``toUint8Array()`` | input {``string`` ``ArrayBuffer`` ``Uint8Array`` ``Buffer`` ``Buffer[]``} <br/> copy {``boolean``} | ``Uint8Array`` | Convert data to ``Uint8Array`` and returns view or copy |
| ``toString()`` | input {``Uint8Array``} | ``string`` | Convert ``Uint8Array`` to regular utf-8 string |
| ``toArrayBuffer()`` | input {``Uint8Array``} <br/> copy {``boolean``} | ``ArrayBuffer`` | Convert ``Uint8Array`` to ``ArrayBuffer`` |
| ``toBuffer()`` | input {``Uint8Array``} | ``Buffer`` | Convert ``Uint8Array`` to ``Buffer`` |
| ``toBufferArray()`` | input {``Uint8Array``} <br/> chunkSize {``number``} | ``Buffer[]`` | Convert ``Uint8Array`` to ``Buffer[]`` with chunks |
| ``toHex()`` | input {``Uint8Array``} <br/> separator {``string``} | ``string`` | Convert ``Uint8Array`` to HEX string |
| ``fromHex()`` | hex {``string``} | ``Uint8Array`` | Convert HEX string to ``Uint8Array`` |

**Usage examples:**
```typescript
let myString = "Hello world";
let arr = BinaryConverter.toUint8Array(myString);
let restored = BinaryConverter.toString(arr);
console.log(restored);
```

### ``URIConverter`` Class Reference
| Method / Field | Args | Returns | Description |
| -------------- | ---- | ------- | ----------- |
| ``toURIParams()`` | obj {``any``} | ``string`` | Convert any object to URI Params |
| ``toObject<T>()`` | urlParams {``string``} | ``T`` | Convert URI Params string to object of type |
| ``toMap()`` | urlParams {``string``} | ``Map<string,string>`` | Convert URI Params string to Map |

**Usage examples:**
```typescript
let myParams = { hello: "world" };
let url = `https://example.com/?${URIConverter.toURIParams(myParams)}`; // Adds hello=world
let params = URIConverter.toMap(url); // Returns a map with hello=world
```
