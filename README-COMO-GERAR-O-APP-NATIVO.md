# Speed Run — App NATIVO (Android)

Seu `index.html` atual vira um app de loja de verdade, com GPS nativo em
primeiro plano. O Android NÃO congela o serviço `GpsForegroundService` —
o GPS continua lendo com a tela bloqueada e o celular no bolso.

## O que já está pronto aqui
- `package.json` + `capacitor.config.ts` — projeto Capacitor
- `android/.../AndroidManifest.xml` — permissões: GPS preciso, GPS em 2º plano,
  serviço em 1º plano, notificações, acelerômetro
- `android/.../MainActivity.java` — abre o app
- `android/.../GpsForegroundService.java` — SERVIÇO NATIVO: lê o GPS a cada
  1 segundo com alta precisão e entrega cada ponto para o app
- `www/native-gps-bridge.js` — ponte JS (no PWA não faz nada; no app nativo
  recebe os pontos do serviço)

## Passo 1 — colocar seu app dentro do projeto
Copie para a pasta `www/`:
- `index.html` (a versão das 19:13, já corrigida)
- `manifest.json`, `sw.js`, `login-hero.jpg`, `icon-*.png`, `notif-*.png`

E dentro do `index.html`, logo antes de `</body>`, adicione:
```html
<script src="native-gps-bridge.js"></script>
```

## Passo 2 — gerar o projeto Android (no computador)
Precisa de Node.js + Android Studio instalados. Na pasta do projeto:
```
npm install
npx cap add android
npx cap sync android
npx cap open android
```

## Passo 3 — gerar o APK no Android Studio
Android Studio > Build > Build APK(s) > Build APK(s)
O APK sai em `android/app/build/outputs/apk/debug/app-debug.apk`
Instale no celular e teste. Para publicar na Play Store, use
Build > Generate Signed App Bundle (AAB).

## Como funciona o GPS nativo
1. Você aperta INICIAR no app.
2. O app pede: "Permitir o tempo todo" (localização em 2º plano) — aceite.
3. O `GpsForegroundService` sobe com notificação fixa "Speed Run — GPS ativo".
4. Cada ponto de GPS vai para o app via `window.__nativeGps(...)` —
   mesmo com a tela bloqueada, mesmo com o app minimizado.
5. Ao concluir/cancelar, o serviço para e a notificação some.

## Diferença para o PWA
| | PWA (hoje) | App nativo (este projeto) |
|---|---|---|
| GPS com tela bloqueada | navegador congela | serviço em 1º plano continua |
| Precisão | depende do Chrome | GPS direto do sistema |
| Acelerômetro em 2º plano | congela | continua |
| Publicar na Play Store | não | sim (AAB) |

## Atenção
Na primeira corrida no app nativo, o Android vai perguntar a permissão de
localização 2 vezes: primeiro "Durante o uso do app", depois "Permitir o
tempo todo". É a segunda que deixa o GPS vivo com a tela bloqueada —
aceite as duas.
