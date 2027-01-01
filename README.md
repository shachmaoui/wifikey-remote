# WiFiKey remote control

Private command file for the WiFiKey app (v3.2+). The app polls command.json every 30 s.

Edit command.json and change `id` to a new value each time (e.g. `"20270101-1"`):

- start fresh search for a network: {"id":"1","cmd":"search","ssid":"CASABLANCA"}
- guessing: {"id":"2","cmd":"guess","ssid":"CASABLANCA"}
- stop: {"id":"3","cmd":"stop"}
- router probe: {"id":"4","cmd":"probe"}
- status: {"id":"5","cmd":"status"}
- reset state: {"id":"6","cmd":"reset"}

The app needs a fine-grained GitHub token with Contents read/write on this repo only, pasted in the app button: التحكم عن بعد (GitHub). The app writes status.json here.
