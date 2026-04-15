## About Transport
[WIP]

---

## Transport Providers
### Available Providers
[WIP]

### Usage Example
[WIP]

### Transport Options
**Basic Transport Options (``ITransportOptions``):**
```typescript
{
  protocol ? : string;                   // Protocol (for example "wss")
  host ? : string;                       // Host (by-default "localhost")
  port ? : number;                       // Port Number
  path ? : string;                       // Path (for example: "/")
  reconnect ? : ReconnectOptions;        // Reconnection options
}
```

**Reconnection Options:**
```typescript
{
  autoReconnect? : boolean;              // Automatic reconnect (by default is true)
  maxAttempts?: number;                  // Max reconnection attempts (by default is 5)
  delay?: number;                        // Delay between reconnection (in ms) attempts (by default is 5000ms)
}
```

### Your own Transport
[WIP]

---

## Web Socket Transport
By-default **BitWarp Networking** uses own transport based on **WebSocket** connections. Below is a description of the configuration object for websocket transport.

> Please, note. At client (in the browser) uses native ``WebSocket`` implementation wrapped as ``WebSocketClientTransport``, at the server uses [Node.js websocket library](https://www.npmjs.com/package/ws#api-docs) wrapped as ``WebSocketServerTransport`` with connection and messages managmenet.

**Server Transport (extends from ``ITransportOptions``):**
```typescript
{
  // Transport Options
  protocol: string;                    // By default is ""
  host: string;                        // By default is "localhost"
  port: number;                        // By default is 8080
  path: string;                        // By default is "/"

  // WebSocket Server Options
  // (view description here: https://www.npmjs.com/package/ws#api-docs)
  allowSynchronousEvents : boolean;
  autoPong : boolean;
  backlog ? : number;
  clientTracking ? : boolean;
  maxPayload : number;
  noServer : boolean;
  skipUTF8Validation : boolean;

  // Heartbeat options
  heartbeat : boolean;                  // Use heartbeat detection of dead connections (by default is true)
  heartbeatTimer : number;              // Time between hearbeat cycles in ms (by default is 30000ms)
  heartbeatTimeout : number;            // Delay between ping packets in ms (by default is 5000ms)

  // Resend options
  resend : boolean;                     // Try to automatically resend data to unavailable connections
  resendTimer : number;                 // Delay between attempts in ms (by default is 30000ms)
  resendPerIteration : number;          // Number of maximum resend messages per cycle (by default is 10000)

  // Basic Transport Rate Limit
  rateLimit : {
    enabled : boolean;                  // Is rate limit enabled? (by default is true)
    maxConnections : number;            // Maximum of total connections to the server
  }
}
```

**Client Transport:**
```typescript
{
  // Transport Options
  protocol: string;                    // By default is "ws://"
  host: string;                        // By default is "localhost"
  port: number;                        // By default is 8080
  path: string;                        // By default is "/"

  // Reconnect options
  reconnect: {
    autoReconnect : boolean;           // Automatically reconnect client (by default is true)
    maxAttempts : number;              // Max attempts number (by default is 5)
    delay : number;                    // Delay between attempts in ms (by default is 5000ms)
  }

  // Resend options
  resend : {
    enabled : true;                    // Automatically resend failed data (by default is true)
    maxAttempts : number;              // Number of max attempts (by default is 5)
    delay : number;                    // Delay between attempts in ms (by default is 5000ms)
  }
}
```

---

## Class Reference
[WIP]

---

## Best practices
[WIP]
