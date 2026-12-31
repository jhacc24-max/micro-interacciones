---
name: "micro-interacciones"
description: "Úsala siempre, sin que te lo pidan, al crear o cambiar una pantalla, botón, lista, menú, formulario o diálogo de una app o web (PWA, Android, Windows): 46 micro-interacciones propias y cuándo poner cada una."
---

# Micro-interacciones (46 detalles, código propio)

Responde en español. No reescribas los efectos: copia los dos archivos y usa el atributo o la función. Así se gastan pocos tokens.

## Dónde está la biblioteca
Repo público `jhacc24-max/micro-interacciones`, carpeta `lib/` (micro.css + micro.js, ~16 KB con gzip, sin dependencias, MIT). Cópiala sin leerla:
`git clone --depth 1 https://github.com/jhacc24-max/micro-interacciones ~/.micro-interacciones 2>/dev/null || git -C ~/.micro-interacciones pull -q; cp ~/.micro-interacciones/lib/micro.* <proyecto>/public/vendor/`
Si GitHub no responde, busca `/mnt/project-files/micro-interacciones/lib/` y avisa. Nunca desde CDN. Vitrina para ver y elegir (con Sin/Con, consigna y cámara lenta): artefacto "42 micro-interacciones" (https://claude.ai/artifact/2Ag6tZv8DiqTme2fDk7bNK).

## Pasos
1. Carga una vez: `<link rel="stylesheet" href="/vendor/micro.css">` y `<script src="/vendor/micro.js" defer></script>`. En React/Vue/Svelte: `import './vendor/micro.css'; import './vendor/micro.js'`; lo que aparece después se activa solo (observa el DOM) o con `MI.init(el)`.
2. Recorre la pantalla con la tabla: aplica las de "sola" donde calcen y **pregunta en una línea** las de "pregunta" antes de ponerlas.
3. Si el proyecto tiene `motion.tokens.css` y la paleta (`--color-primary`, `--color-error`…), la biblioteca los usa sola. No pongas duraciones ni colores sueltos.
4. Android nativo (Compose) o Windows nativo (WinUI): lee `~/.micro-interacciones/skill/referencia/nativo.md` del repo. En PWA, Capacitor, Tauri o Electron sirve la biblioteca tal cual.
5. Antes de entregar, prueba cada efecto en un navegador real (Sin y Con): si no se nota, no sirve.

## Tabla (n · nombre · cómo · va aquí / no va aquí)
**Sola** (se aplican sin preguntar):
- 01 Triángulo de seguridad · `data-mi="safe"` en el `role=menu` con submenús anidados · menús con submenú lateral / menú de un nivel. Ver también comportamientos-menu.
- 03 Esquinas concéntricas · `.mi-concentric` con `--mi-r` y `--mi-pad` · caja redonda dentro de otra / cajas sin radio.
- 04 Números tabulares · `.mi-num` · precios, totales, contadores, relojes / texto corrido.
- 05 Menús con origen · `popover` + `data-mi="origin"` (o `MI.origin(menu,boton)`) · desplegables que nacen de un botón / diálogos centrados.
- 06 Pulso de confirmación · `MI.pulse(insignia)` · carrito, insignias, favoritos al sumar / números que cambian solos.
- 08 Cambio de ícono con desenfoque · `.mi-swap` con 2 íconos + `MI.swap(el,1600)` · copiar→check, play↔pausa, sol↔luna.
- 09 Desplazamiento elástico · `data-mi="elastic"` en la caja con scroll (rueda, dedo y arrastre con mouse) · listas con scroll propio / la página entera.
- 10 Preparar el foco · `<dialog class="mi-focus">` + `MI.focus(dialogo, fondo)` (oscurece y encoge el fondo) · diálogos / avisos que no bloquean.
- 11 Modo oscuro desde el botón · `MI.theme(boton)` · el botón claro/oscuro (obligatorio).
- 14 Elevación al arrastrar · `data-mi="sort"` (+ `data-mi-handle` en táctil; Alt+flechas) · solo si la lista ya se ordena.
- 15 Despliegue de avatares · `.mi-avatars` + `data-name` · fotos superpuestas.
- 16 Pila de notificaciones · `MI.toast(texto,{tono:'ok'|'err', en:contenedor})` · avisos de guardado, subida, pago / errores que exigen acción, cambios que ya se ven en pantalla (un interruptor, un check): ahí no sale aviso.
- 18 Dibujo de la marca · `MI.check(el,'loading')` y luego `'done'` · pagos, envíos que tardan.
- 19 Profundidad del carrusel · `data-mi="depth"` · carruseles con scroll-snap.
- 20 Colapso al eliminar · `MI.remove(fila)` · quitar filas o tarjetas / tablas de cientos de filas.
- 21 Pestañas deslizantes · `data-mi="tabs"` (evento `mi:tab`; el resaltado se estira) · pestañas, segmentos, filtros / menú principal (usa comportamientos-menu 20).
- 22 Entrada escalonada · `data-mi="stagger"` (0,2 s, tope 6; en listas `--mi-paso:70ms`) · solo la portada y lo que llega nuevo / cada vez que se abre una pantalla, formularios largos (reglas-pantalla s9).
- 24 Sacudida de error · `MI.shake(campo)` + `aria-invalid` + texto · dato rechazado.
- 25 Información emergente · `data-mi-tip="texto"` · íconos sin texto en escritorio.
- 26 Botón que se hunde · `.mi-press` · todo botón.
- 27 Estado dentro del botón · `MI.estado(boton, promesa, {cargando,listo,error})` · guardar, enviar, pagar.
- 29 Errores pacientes · `data-mi="paciente"` en el form (usa la validación nativa; `data-mi-msg`) · todo formulario.
- 30 Atracción magnética · `data-mi="iman"` + destinos `[data-mi-destino]` (evento `mi:iman`) · solo si ya hay arrastrar y soltar.
- 32 Adelante y atrás · `.mi-pasos` + `MI.paso(cont, i)` · asistentes, pagos en pasos, inicio guiado.
- 35 De borroso a nítido · `.mi-nitido` con `data-mi-mini` (miniatura) o `MI.nitido(caja,src)`; reserva el espacio con `aspect-ratio` · fotos de productos, portadas.
- 36 Alineación óptica · `.mi-optico` (`--mi-optico-x`, 8 % por defecto) · play, flechas, triángulos en círculos.
- 37 Titular equilibrado · ya viene en h1–h4 (`text-wrap:balance`) y párrafos (`pretty`); `.mi-balance` para otros.
- 38 Sombras suaves · `.mi-suave` en lugar de bordes · tarjetas / tablas densas (ahí sí borde fino).
- 39 Desvanecer el borde · `data-mi="borde"` en la caja con scroll · listas o carruseles con más contenido.
- 40 Agrupar con espacio · `.mi-grupo` (etiqueta pegada, 22 px entre grupos) · todo formulario.
- 41 Números largos en grupos · `data-mi="grupos"` (`data-mi-grupo="4"`) o `MI.grupos(t,4)` · tarjetas, cuentas, códigos largos.
- 42 Aceptar cualquier formato · `data-mi="limpio"` (`data-mi-formato="### ### ###"`, `data-mi-min`) o `MI.limpiar(t,formato)` · teléfonos, DNI, RUC, montos.
- 43 El filtro tiñe la lista · `data-mi="tinte"` en el grupo de tarjetas de estado, cada una con `data-mi-color`, y `data-mi-target="#lista"`; en la lista, `.mi-tinte-acento` (barras, puntos) o `.mi-tinte-texto` (evento `mi:tinte`, la app filtra) · tarjetas que filtran una tabla o lista (pedidos, alumnos, stock) / tarjetas que solo informan.
- 44 Recuadro que se dibuja · `data-mi="rodear"` en el botón, con `data-mi-target="#lote,#vence"`, o `const quitar = MI.rodear(els,{ms:4000})` · señalar una zona, de una en una: lo que falta llenar, un cambio, un paso de la guía de inicio / errores de un campo (usa 24 y 29).
- 45 Tarjetas que se reacomodan · `MI.reacomodar(caja, () => { ordenar, filtrar con hidden o cambiar clases })`; mueve las mismas tarjetas, no las vuelvas a crear · ordenar, filtrar o cambiar de vista, hasta unas 30 tarjetas (pedidos, stock, catálogos) / tablas de cientos de filas; para arrastrar usa 14.
- 46 Filas que se abren y se recogen · `data-mi="recoger" data-mi-ver="3"` en la lista; pone solo el botón "Mostrar 9 más" y "Mostrar menos" (textos en `data-mi-mas` y `data-mi-menos`, botón propio con `data-mi-boton="#id"`, evento `mi:recoger`) · listas con resumen arriba (reglas-pantalla c4) / listas de 4 filas o menos.

**Pregunta primero** (cambian el flujo o el diseño):
- 02 Mantener pulsado para eliminar · `data-mi="hold"` (2 s llena, 0,2 s vacía; `mi:hold`) · borrar algo grande sin "¿seguro?".
- 07 Expandir el elemento · `data-mi="expand" data-mi-target="#detalle"` (con `data-mi-dentro` crece dentro del panel), `[data-mi-close]` cierra · tarjeta que abre su detalle.
- 17 Acciones al deslizar · `data-mi="swipe"` con `.mi-actions` + `.mi-row` (dedo o mouse; hasta el fondo lanza `mi:swipe-full`) · bandejas, pedidos.
- 23 Me gusta optimista · `MI.optimista(boton, valor=>guardar(valor))`, contador en `[data-mi-count]` · me gusta, favoritos / pagos, stock.
- 28 Deshacer en vez de "¿seguro?" · `MI.remove(fila)` + `MI.deshacer(texto, fnDeshacer, {en})` · borrados que se pueden revertir / borrados definitivos (usa 02).
- 33 Sacudir para encontrar el cursor · `MI.sacudir(zona)` · paneles en pantallas grandes, solo escritorio.
- 34 Esquinas mágicas · `.mi-esquina` (botón fijo que toca el borde) · acción principal en escritorio / celular (ahí no hay cursor).

**En otra base** (no lo repitas): 12 Números rodantes = `odometer` y 13 Descifrado = `decode` de la skill animacion-texto; 31 Empieza rápido, termina despacio = curvas `--a-petalo` y `--a-luz` de motion.tokens.css (la biblioteca ya las usa).

## Reglas
- Por pantalla: todas las "sola" que calcen, pero máximo 2 o 3 con movimiento fuerte a la vez.
- Táctil y mouse: todo funciona con ambos; la vibración (`MI.haptic`) solo suena en táctil de Android; `MI.haptics=false` la apaga.
- Respeta "reducir movimiento" del sistema (ya viene hecho: no lo quites). Modo claro y oscuro: `[data-theme]` o el modo del sistema.
- Accesibilidad: roles y `aria-*` ya incluidos (tabs, menús, check, avisos con `aria-live`, errores con `aria-describedby`). Zonas táctiles de 44 px las pone el proyecto.
- Seguridad: avisos, ayudas y deshacer usan `textContent` (nunca pases HTML); sin red, sin `eval`, sin CDN. En 41 nunca guardes ni registres el número de tarjeta.
- Al terminar, di en una línea cuáles quedaron por número y nombre, y cuáles preguntaste. Si existe `mapa.md` del proyecto, márcalas.