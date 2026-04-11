## About Encryption
[WIP]

> Detailed [API Reference can be found here](https://github.com/DevsDaddy/bitwarp/wiki/API-Reference)

---

## Crypto Providers
### Available Providers
[WIP]

### Usage Example
[WIP]

### Create a new Crypto Provider
[WIP]

---

## Hash Providers
**BitWarp Networking** has own hash providers for developers. You can use one of Hash provider for any operations.

### Available Providers
| Provider | Description |
| -------- | ----------- |
| ``MD5``  | Classic MD5 Hash. Works only with strings and returns HEX string with MD5 Hash |
| ``SHA256`` | Sha-256 Hash. Works with any ``Uint8Array`` buffers and returns hashed ``Uint8Array`` buffer or HEX string |
| ``SHA512`` | Sha-512 Hash. Works with any ``Uint8Array`` buffers and returns hashed ``Uint8Array`` buffer or HEX string |
| ``SHAKE256`` | Shale-256 Hash (Keccak function based). Works with ``Uint8Array`` buffers and returns hashed ``Uint8Array`` buffer |

### Usage example
**Basic Usage:**
```typescript
import { SHA256 } from '../../src/shared/crypto';

const input = new Uint8Array([0x00, 0x01, 0x02, 0x03]);
const output = SHA256.hash(input);
console.log(output);
```

---

## Best practices
[WIP]