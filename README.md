# micro-interacciones

46 detalles de interfaz que hacen que una app se sienta viva, en dos archivos sin dependencias (`lib/micro.css` + `lib/micro.js`, ~19 KB con gzip, MIT). Funcionan con toque, mouse y teclado, en modo claro y oscuro, y respetan "reducir movimiento". Sirven en web, PWA, Capacitor (Android), Tauri o Electron (Windows); para Compose y WinUI nativos hay equivalencias en `skill/referencia/nativo.md`.

- Vitrina: `index.html` (consigna, Sin / Con y cámara lenta en cada tarjeta). Con GitHub Pages: https://jhacc24-max.github.io/micro-interacciones/
- Skill para Claude: `skill/SKILL.md` (cuándo poner cada una y cuáles preguntar antes).
- 12 Números rodantes y 13 Descifrado de texto vienen de `animacion-texto` (repo fuentes-herramientas, MIT), copiados en `vendor/` solo para la vitrina. 31 usa las curvas de `motion.tokens.css`.

## Uso
```html
<link rel="stylesheet" href="/vendor/micro.css">
<script src="/vendor/micro.js" defer></script>
<button data-mi="hold">Mantén para eliminar</button>
<div class="tabs" data-mi="tabs"><button aria-selected="true">Día</button><button>Semana</button></div>
<script>MI.toast('Guardado', {tono: 'ok'})</script>
```

Atributos: `data-mi="safe|hold|origin|expand|elastic|sort|swipe|depth|tabs|stagger|paciente|iman|nitido|borde|grupos|limpio|tinte|rodear|recoger"`, `data-mi-color`, `data-mi-target`, `data-mi-ver`, `data-mi-mas`, `data-mi-menos`, `data-mi-boton`, `data-mi-tip`, clases `.mi-num`, `.mi-tinte-acento`, `.mi-tinte-texto`, `.mi-concentric`, `.mi-swap`, `.mi-avatars`, `.mi-check`, `dialog.mi-focus`.
Funciones: `MI.estado`, `MI.deshacer`, `MI.focus`, `MI.paso`, `MI.sacudir`, `MI.nitido`, `MI.grupos`, `MI.limpiar`, `MI.pulse`, `MI.swap`, `MI.theme`, `MI.toast`, `MI.check`, `MI.remove`, `MI.shake`, `MI.optimista`, `MI.origin`, `MI.expand`, `MI.collapse`, `MI.replay`, `MI.rodear`, `MI.reacomodar`, `MI.recoger`, `MI.haptic`, `MI.init`.
Eventos: `mi:hold`, `mi:hold-cancel`, `mi:sort`, `mi:tab`, `mi:sync`, `mi:sync-error`, `mi:tri`, `mi:tinte`, `mi:recoger`.

Si el proyecto tiene `motion.tokens.css` (`--v-base`, `--a-resorte`…) y la paleta (`--color-primary`, `--color-error`…), la biblioteca los usa sola.

## Prueba
`npm i jsdom@26 && node pruebas/smoke.js "$PWD"` (prueba simulada). 43 a 46 se probaron además en Chromium, a 360 px; las demás siguen sin revisión en un navegador real, y el código nativo de `nativo.md` (Compose y WinUI) no se ha compilado.

## Seguridad
Sin red, sin `eval`, sin CDN. Avisos y ayudas se escriben con `textContent`: no les pases HTML.
