WiFiKey remote control — public command file

This repo holds only command.json (commands, no secrets). The WiFiKey app (v3.3+) reads it every 30 s with no token and no setup:

https://raw.githubusercontent.com/shachmaoui/wifikey-remote/main/command.json

Edit command.json and change `id` to a new value each time (e.g. "20270101-1").

- start a fresh search: {"id":"1","cmd":"search","ssid":"CASABLANCA"}
- same with the network name base64-encoded (ssid64): {"id":"1","cmd":"search","ssid64":"Q0FTQUJMQU5DQQ=="}
- guessing: {"id":"2","cmd":"guess","ssid":"CASABLANCA"}
- stop: {"id":"3","cmd":"stop"}
- router probe: {"id":"4","cmd":"probe"}
- status: {"id":"5","cmd":"status"}
- reset state: {"id":"6","cmd":"reset"}

No token is needed to read. A GitHub token is only optional (to also write status.json from the app).
