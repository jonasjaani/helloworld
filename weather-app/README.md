# Linköping Weather (7" kiosk display)

A single-file weather dashboard tuned for small kiosk panels (1024×600 and
800×480 7" screens, landscape). Shows current conditions and a 6-day
forecast for Linköping, Sweden, using the free [Open-Meteo](https://open-meteo.com/)
API — no API key required.

## Run it

Just open `index.html` in a browser, or serve the folder:

```bash
cd weather-app
python3 -m http.server 8000
```

Then point your 7" screen's browser (e.g. a kiosk-mode Chromium on a
Raspberry Pi) at `http://<host>:8000/`.

Data refreshes automatically every 15 minutes; the clock updates every
second.
