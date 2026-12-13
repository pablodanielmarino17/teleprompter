# Teleprompter

App de Android que Pablo usa para grabar sus reels de @PabloM.Coach con la cámara frontal de su Samsung S25. Dibuja el guion con fondo transparente encima de la cámara de Samsung, lo más arriba posible para que parezca que mira a cámara. Graba video o solo audio y renombra las tomas según el nombre del guion y el tramo.

## Cómo está armado

- App nativa: todo el código Android está dentro de `android/gen.sh`, que escribe el proyecto completo en `android/proj/`. Para cambiar la app se edita `gen.sh`.
- `index.html`, `sw.js`, `manifest.json` e `icon.svg` son la primera versión web (GitHub Pages). Quedó reemplazada por la app nativa; no tocarla salvo que Pablo lo pida.
- GitHub Actions (`.github/workflows/android.yml`) compila con cada cambio en `android/gen.sh` y deja en `android/dist/` el `teleprompter.apk`, `STATUS.txt`, `ERRORS.txt` y `LOG_TAIL.txt`.
- El guion se carga en .md o PDF por tramos (Tramo 1, 2, 3...) y muestra solo lo que tiene que decir.

## Cómo verificar antes de entregar

1. Esperar el commit "Resultado de la compilacion" y traerlo.
2. `android/dist/STATUS.txt` tiene que decir OK y `ERRORS.txt` vacío. Si falla, leer los errores, corregir y recompilar sin pedirle nada a Pablo.
3. Repasar el pedido punto por punto contra lo que hace el código nuevo.

## Decisiones firmes

- Etapa 1 funciona perfecto: velocidad manual de 0,5x a 3x en saltos chicos, pausa tocando la pantalla, colores básicos de letra (blanco, amarillo, verde, negro, rojo), texto sin fondo, tomas guardadas en el celular sin subir a Drive.
- Botones con ícono de cámara y de grabadora de voz; se renombran tanto videos como audios.
- Etapa 2 (pendiente): seguimiento por voz y control desde el reloj (Galaxy Watch 6 Classic). No le interesan informes ni transcripciones con tiempos.
- Firma: Pablo prefiere desinstalar la app antes de cada actualización en vez de subir una llave de firma fija a este repo público. Avisarle siempre que tiene que desinstalar.

## Errores aprendidos

- (Todavía ninguno anotado. Sumar acá cada error que aparezca.)

## Cómo trabajar en este repo

Pablo no es programador y suele escuchar las respuestas en voz alta: hablarle simple, sin jerga.

1. Plan primero: antes de tocar código, contarle en pocas líneas qué se va a cambiar y acordarlo; después hacerlo de una sola vez.
2. Autoverificar con los pasos de arriba antes de entregar.
3. Memoria viva: cuando algo sale mal o Pablo corrige un error, sumar la lección en "Errores aprendidos" en el mismo commit.
4. Rigor: si una solución sale mediocre o se van acumulando parches, proponer rehacer esa parte de cero.
