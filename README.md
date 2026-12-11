# Linux Docker Node.js starter: Vehicle Keyless Entry Authentication

> Unlock a shared or fleet vehicle with a face check.

**Engine:** Liveness service, port 8093  
**Deployment:** On-premise Linux or Docker  
**Language:** JavaScript  
**SDK repo:** [Face-Liveness-Detection-SDK-Linux](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Linux)

## How it works

```
Browser  ->  Backend (JavaScript, :8000)  ->  FaceOnLive service (:8093)  ->  decision
```

The SDK does the biometric work on-premise. This project only moves data between the screen and the SDK and turns the result into a decision.

## Run it

1. Run `npm install`.
2. Start the liveness service on port 8093 and activate it.
3. Run `node server.js`, or `FACE_SDK_URL=http://127.0.0.1:8093 node server.js`.

## Configuration

| Setting | Default | Purpose |
|---|---|---|
| `FACE_SDK_URL` | `http://127.0.0.1:8093` | Address of the on-premise service |
| `PORT` | `8000` | Port for this backend |

## Troubleshooting

- **Error -19, image not suitable.** Send a clear, decodable JPEG with one face.
- **No authentication on the service.** Keep it on 127.0.0.1 or behind a gateway before exposing it.

## Files

- `server.js`
- `package.json`
- `Dockerfile`

## About the use case

Fleet operators need to know who drives. Log each unlock and expire access when a booking ends.

Personal test project for the FaceOnLive SDK. The SDK itself is documented in [Face-Liveness-Detection-SDK-Linux](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Linux).
