# Always-on local service: bearer-auth proxy + launchd + watchdog

The whisper server from [`whisper-coreml.md`](whisper-coreml.md) binds to
loopback and has no auth. To call it from other machines on a private network,
and to keep it running across reboots and crashes, three small pieces:

1. a **reverse proxy** that checks a bearer token and binds to the private-network
   interface,
2. **launchd** agents so the server and proxy start at login and restart on
   crash, and
3. a **watchdog** for the one failure mode launchd cannot catch (HTTP 500 with a
   live process).

Everything below is user-level (`~/Library/LaunchAgents/`), no `sudo`.

## Why a proxy instead of binding the server to the network

The whisper server itself has no authentication. Rather than exposing it
directly, keep it on `127.0.0.1` and put a proxy in front that:

- terminates on the private-network interface only (e.g. a Tailscale/WireGuard
  address), and
- rejects anything without a valid `Authorization: Bearer` header.

Over an already-encrypted private network (WireGuard) you can run the proxy as
plain HTTP; the tunnel provides transport security.

## 1. Caddy as the auth proxy

```bash
brew install caddy
```

`Caddyfile` (substitute your private-network IP, port and token):

```caddyfile
http://<PRIVATE_IP>:19091 {
    bind <PRIVATE_IP>

    @noauth not header Authorization "Bearer <WHISPER_TOKEN>"
    respond @noauth "Unauthorized" 401

    reverse_proxy 127.0.0.1:19090
}
```

Keep the `Caddyfile` at `chmod 600` since the token is in it.

### Optional: proxy a local LLM on the same box, safely

If you also run a local LLM (e.g. Ollama) on the machine for the role/summary
steps, you can expose it through the same Caddy with a **separate token** and,
importantly, a **path allowlist** so only inference endpoints are reachable and
model-management endpoints are not:

```caddyfile
http://<PRIVATE_IP>:19093 {
    bind <PRIVATE_IP>

    @noauth not header Authorization "Bearer <LLM_TOKEN>"
    respond @noauth "Unauthorized" 401

    # allow only inference; everything else (pull/delete/copy) gets 403
    @blocked not path /api/chat /api/generate /api/embeddings /api/tags
    respond @blocked "Forbidden" 403

    reverse_proxy 127.0.0.1:11434
}
```

The allowlist matters if the LLM runtime is shared with someone else: it prevents
a client from pulling, deleting or overwriting models through your proxy.

## 2. launchd agents

One plist per process. Example for the whisper server
(`~/Library/LaunchAgents/local.whisper.plist`):

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
  "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>Label</key>
  <string>local.whisper</string>

  <key>ProgramArguments</key>
  <array>
    <string>/path/to/whisper.cpp/build/bin/whisper-server</string>
    <string>--model</string>    <string>/path/to/models/ggml-large-v3.bin</string>
    <string>--vad</string>
    <string>--vad-model</string><string>/path/to/models/ggml-silero-v5.1.2.bin</string>
    <string>--language</string> <string>ru</string>
    <string>--host</string>     <string>127.0.0.1</string>
    <string>--port</string>     <string>19090</string>
    <string>--threads</string>  <string>8</string>
  </array>

  <key>RunAtLoad</key><true/>
  <key>KeepAlive</key>
  <dict>
    <key>SuccessfulExit</key><false/>
    <key>Crashed</key><true/>
  </dict>
  <key>ThrottleInterval</key><integer>10</integer>

  <key>StandardOutPath</key><string>/path/to/logs/whisper-server.log</string>
  <key>StandardErrorPath</key><string>/path/to/logs/whisper-server.log</string>
</dict>
</plist>
```

> Note: the whisper server reads its real arguments from the plist
> `ProgramArguments`, not from any `.env` file. Put the actual flags here. A
> separate `server.env` is at best documentation, not configuration.

Make a second, near-identical plist for Caddy (`local.whisper-proxy.plist`) whose
`ProgramArguments` runs `caddy run --config /path/to/Caddyfile`.

Load them:

```bash
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/local.whisper.plist
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/local.whisper-proxy.plist
```

Restart one after editing:

```bash
launchctl kickstart -k gui/$(id -u)/local.whisper
```

Unload:

```bash
launchctl bootout gui/$(id -u) ~/Library/LaunchAgents/local.whisper.plist
```

## 3. Watchdog for the HTTP-500 lockup

`KeepAlive` only restarts a process that **exited**. The Metal OOM lockup
(described in [`whisper-coreml.md`](whisper-coreml.md)) leaves the process alive
but serving 500s forever, so launchd never acts. A tiny watchdog closes that gap:
ping the server with a real inference on a timer, and `kickstart` it on a bad
response.

`whisper-watchdog.sh`:

```bash
#!/bin/bash
# Health-check via a real (loopback) inference; restart whisper on HTTP 500.
code=$(curl -s -o /dev/null -w '%{http_code}' \
  http://127.0.0.1:19090/inference \
  -F file=@/path/to/models/silence-1s.wav \
  -F response_format=json)

if [ "$code" = "500" ]; then
  echo "$(date) whisper returned 500, kickstarting" >> /path/to/logs/watchdog.log
  launchctl kickstart -k gui/$(id -u)/local.whisper
fi
```

Drive it from a third launchd agent on a timer (`local.whisper-watchdog.plist`):

```xml
  <key>StartInterval</key><integer>120</integer>
```

Have the script log **only on failure**, so an empty `watchdog.log` is a quick
"all healthy" signal.

## Network exposure summary

| Process | Binds to | Auth |
|---|---|---|
| whisper-server | `127.0.0.1:19090` | none (loopback only) |
| Caddy (whisper) | `<PRIVATE_IP>:19091` | bearer token |
| Caddy (LLM, opt) | `<PRIVATE_IP>:19093` | bearer token + path allowlist |

Clients talk to the proxy port with `Authorization: Bearer <token>`. The model
ports never face the public internet.
