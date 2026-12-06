# Tor-Socks

## Description
The Tor network is designed to provide anonymity to users, hiding their IP address and encrypting their network traffic. By using the SOCKS5 protocol, users can securely and anonymously connect to the Tor network, allowing them to access content that may be blocked in their region or that may be censored. Additionally, using the Tor network via SOCKS5 can also help protect users from hacker attacks and other security threats.

## Supported Architectures
- `linux/amd64`
- `linux/arm64`

## Run
```bash
docker run -p 9150:9150 --name tor -d jhonesto/tor-socks
```

- `-p` parameter is required; it binds the container port to the host machine as `-p [host]:[container]`. You can change the host port if `9150` is already in use (e.g. `-p 8088:9150`).
- `-d` parameter is optional; it runs the container in the background.
- `--name` parameter is optional; it identifies the container name on your host.

## Test
To test your IP on your internet provider (`"IsTor": false`):

```bash
curl https://check.torproject.org/api/ip
```

To test your IP through the Tor network (`"IsTor": true`):

```bash
curl --socks5-hostname localhost:9150 https://check.torproject.org/api/ip
```

> **Note:** Always use `--socks5-hostname` (or `socks5h://`) instead of `--socks5` so that DNS queries are also resolved through Tor, preventing DNS leaks and enabling `.onion` addresses.

Enjoy your life in privacy!
