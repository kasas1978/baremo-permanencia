# Baremo permanencia (baremo.appsfas.com)

PWA estática sin dependencias: `index.html` (toda la app), `leyes.json` + `normas.js` (texto literal de las normas y visor), `img/` (dibujos de las pruebas físicas), `sw.js`.

## Reglas comunes (iguales en todos los repositorios; 25/12/2026)

### Cómo trabajar
- Responde en español, directo y sin tecnicismos. Sin preámbulos, sin contar los pasos y sin resumen final: solo el resultado y las dudas.
- Lee antes de escribir y no releas lo que no ha cambiado.
- Edita solo lo que cambia; no reescribas archivos enteros ni repitas código sin cambios.
- No decidas por tu cuenta: pregunta antes y da todas las opciones de una vez, con pros y contras.
- Si ves un error, un riesgo o una idea excesiva, dilo claramente.
- Prueba antes de dar algo por terminado. Si no puedes probarlo, dilo.

### Publicar
- `main` es lo publicado: GitHub Pages lo sube solo. No borres ni cambies `CNAME`.
- No subas ni fusiones nada en `main` sin confirmación expresa del propietario. Antes di repositorio y rama.
- En cada cambio de la app sube la versión y la caché (abajo se dice dónde); si no, no sale el aviso «Actualizar».
- Nunca guardes contraseñas ni tokens en el repositorio.
- El repositorio es público: en `CLAUDE.md`, `NOTAS.md` y los commits, ni datos personales ni nada de documentos internos.

### Botón atrás
- Desde cualquier menú, ventana o subpantalla vuelve a la pantalla anterior; nunca cierra la app.
- Solo se sale desde la pantalla de inicio y con un aviso. En web: `history.pushState` + `popstate`.

### Contenido
- No inventes nada. No resumas quitando cosas: explicación punto por punto, texto literal aparte y avisar de lo que no se incluya.
- Si cambia una norma, actualiza el texto literal y la explicación.

## Versión
- En cada cambio sube `APP_VER` y «Versión N» en `index.html`, `baremo-vN` en `sw.js` (los tres con el mismo número) y, si hay novedades, `NOV.id` y `NOV.items`.

## Datos (cotejados el 23/12/2026)
- Baremo: Orden DEF/1341/2017, anexo II (BOE-A-2018-585, con la corrección BOE-A-2018-2627), y apéndice 4 de la convocatoria de 2026 (Resolución 452/08724/26, BOD 116 de 17/06/2026).
- Físicas: Orden DEF/15/2026, anexo III, quinto. Máximo 15 aunque las cuatro pruebas suman 20.
- Examen: `penal:1/3`, porque la fórmula es P = A − E/(n−1) con 4 respuestas. Hasta la v15 restaba 0,3 por error.
- Notas con tres decimales (`r3`). Meses y número de méritos, enteros.
- `cortes`: notas de corte estimadas, sin fuente oficial. Las plazas sí son las de la convocatoria.
- Diferencias entre normas, avisadas en la app: soldado de primera (solo en la orden), «valor reconocido» (solo en el impreso de 2026) y orden de desempate.
- La calculadora es solo para tropa y marinería. El baremo de complemento (anexo I) está explicado, sin calculadora.
- Con cada convocatoria nueva: revisar plazas, fechas, apéndice 4, letra de actuación y fecha tope de los cambios de temario, y cambiar la norma `conv` de `leyes.json`.
- `data-ley="conv/b9"` abre ese apartado; `data-ir="bar"` cambia de apartado (`calc`, `bar`, `pro`, `ley`).
- Falta: listas de unidades preferentes, tiempos mínimos en destinos, órganos de selección y apéndice 3 de la convocatoria.
