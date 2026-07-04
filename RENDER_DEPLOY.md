# Render deploy

Исправлено под Render:
- Node.js зафиксирован на 20.20.2 (`.node-version`, `.nvmrc`, `package.json -> engines`).
- Удалены `node_modules` и старый `package-lock.json`.
- Build Command: `npm install`.
- Start Command: `npm start`.

После загрузки в GitHub на Render нажми: **Manual Deploy -> Clear build cache & deploy**.

В переменных окружения должен быть `JWT_SECRET`. Если используешь `render.yaml`, Render может сгенерировать его сам.
