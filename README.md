# Tor-Socks
Dockerfile to build a Tor Socks5 proxy.

## Introduction
The Tor network is designed to provide anonymity to users, hiding their IP address and encrypting their network traffic. By using the SOCKS5 protocol, users can securely and anonymously connect to the Tor network, allowing them to access content that may be blocked in their region or that may be censored. Additionally, using the Tor network via SOCKS5 can also help protect users from hacker attacks and other security threats.

## Supported Architectures
- `linux/amd64`
- `linux/arm64`

## Usage
Run the container exposing port `9150`:

```bash
docker run -d --name tor-socks -p 9150:9150 jhonesto/tor-socks:latest
```

## Testing the Proxy
Verify that traffic is being routed through Tor using the official Tor Project check endpoint:

```bash
curl --socks5-hostname localhost:9150 https://check.torproject.org/api/ip
```

Expected response:

```json
{"IsTor":true,"IP":"x.x.x.x"}
```

> **Note:** Use `--socks5-hostname` (or `-x socks5h://localhost:9150`) instead of `--socks5` so that DNS queries are also resolved through Tor (preventing DNS leaks and enabling `.onion` addresses).

