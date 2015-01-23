Question list
------
- [Q: How to running Web Socket API service?](Q&A#q-how-to-running-web-socket-api-service)
- [Q: How to enable Web Socket API connection?](Q&A#q-how-to-enable-web-socket-api-connection)

---

#### Q: How to running Web Socket API service?

For running Web Socket API service, you need configure and start websocket_api daemon.

Configurations are stored at `application.yml` under `WebSocket Streaming API settings` section.

```conf
# WebSocket Streaming API settings
# --------------------------------------------------------------
WEBSOCKET_HOST: 0.0.0.0
WEBSOCKET_PORT: 8080
# Uncomment below to enable secure WebSocket (wss)
#WEBSOCKET_SSL_KEY: 'your_server.key'
#WEBSOCKET_SSL_CERT: 'your_server.crt'
```

##### start it
```bash
bundle exec daemon:websocket_api:start
```

##### stop it
```bash
bundle exec daemon:websocket_api:stop
```

#### Q: How to enable Web Socket API connection?

Use stream api client, peatio-client-ruby for example:
https://github.com/peatio/peatio-client-ruby#streaming-api-client