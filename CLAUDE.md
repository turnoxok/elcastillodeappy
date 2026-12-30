# El Castillo de Appy — web del cliente (tuweeb)

Dominio: **appy.tuweeb.com** · repo `turnoxok/elcastillodeappy` · cliente `elcastillodeappy` en la fábrica.
Salón de fiestas infantiles en Neuquén (Gral. Manuel Belgrano 375). WhatsApp 299 401 0367. Pasó de demo a cliente el 29/12/2026.

## Qué tiene
- Web 3D con su logo y sus colores (amarillo #feca1f, celeste #02a7db, rosa #eba0d3, verde #6ce304), copia del molde de demo al 29/12.
- Combos, reservas online, panel del dueño, galería, invitación (con invitaciones IA si se le cargan créditos) y mapa.
- Venta: plan «Tu logo animado» $149.000 con promo fin de año 20% OFF = **$120.000**. Seña $60.000 (pagada el 29/12), saldo $60.000 contra entrega. Dominio .com incluido el primer año (lo elige en su panel → Mi web); desde el 2.º año USD 49 por año.

## Cómo se trabaja acá
- Este repo es **solo de este cliente**. Se trabaja solo lo que el cliente (o Ronaldo para él) pidió. Nada de pruebas ni ideas nuevas acá: eso va al chat máster y al repo `turnoxok/pruebas`.
- Hablarle a Ronaldo simple, corto y con voseo. Nada técnico.
- Antes de hacer algo, decir en una línea qué se entendió y qué no se va a tocar. Si algo no está claro, una sola pregunta. Nunca suponer.
- Si se habla de "lo de otro chat" u "otro repo", preguntar cuál.
- Decir que no cuando algo es riesgoso. Lo que anda no se toca.
- Palabras fijas: **apagar** = no se ve pero queda guardado; **sacar/borrar** = se elimina; **probar** = aparte, sin publicar; **publicar** = en vivo.
- Al terminar algo, actualizar esta hoja (sección "Estado") y avisarle a Ronaldo en una línea.

## Dónde vive cada cosa (para Claude)
- Se publica con GitHub Pages desde `main`, con el dominio del archivo `CNAME`. Todo lo que se sube a `main` queda en vivo para el cliente.
- `index.html` lo genera el editor: Ronaldo publica el 3D desde el admin de tuweeb → ficha del salón → editor → «Publicar en su web». **Eso reemplaza `index.html` entero.** Lo que tenga que quedar en la web va en el proyecto del editor o en archivos aparte (`tema.js`, páginas, `panel/`, `reservar/`), nunca solo a mano en `index.html`.
- **Armado automático** (`.github/workflows/armar-web.yml`): cuando el editor sube un `index.html` sin armar, GitHub lo arma solo en unos minutos con las herramientas de `turnoxok/demo` (`app.js` + piezas `bk-*`), desde cero y siempre con el paquete liviano. Si falla no sube nada y la web queda como estaba.
- El editor del cliente es `editor.html` de este repo; su 3D guardado va adentro (`embedded-project-b64`).
- Reservas y panel: usan la fábrica de tuweeb (`reservar/config.json` y `panel/config.json`, con `"cliente": "elcastillodeappy"`). Pagos, vencimientos y suspensión se manejan desde el admin de tuweeb (demo.tuweeb.com/admin).
- `tema-datos.json` y `planes-datos.json`: copias de su marca y sus combos para abrir al instante; las actualiza sola la fábrica (copias rápidas).
- Colores del 3D: en la ficha del admin («Demo original» → «Sitio web») la casilla «El 3D toma solo los colores de la marca». Prendida: el 3D se pinta solo con su marca. Apagada: se ve con los colores del editor.
- Ícono, imagen para compartir (`assets/marca/og.jpg`), títulos de las páginas, `robots.txt`, `sitemap.xml`, `llms.txt`, datos para Google en `planes.html` y el panel instalable los arma la fábrica. Para rehacerlos (por ejemplo si cambia el logo): ficha → «Sitio web» → «Rehacer ícono e imagen para compartir». Si se tocan a mano, esa opción los pisa.

## Estado
Revisado el 2026-12-29.

**Anda**
- 2026-12-29 · Sitio creado con «Pasar a cliente» (molde nuevo: sin datos de Planeta Niños, editor con «Guardar en la ficha» y «Publicar en su web»), en appy.tuweeb.com, con títulos, imagen para compartir, ícono, robots, sitemap, llms y panel instalable.
- 2026-12-29 · Pisos y alfombras del 3D sin sombra cuadrada (`tema.js` v=68 y el 3D guardado en `editor.html`).
- 2026-12-29 · Mi web: presupuesto «Tu web 3D» ($120.000), monto acordado cargado, seña de $60.000 confirmada, buscador de dominio y letra chica (`panel/app.js?v=20261229a`).

**A medias**
- Dominio propio: lo elige el salón en Mi web (el .com del primer año va incluido).
- Combos, horarios y fotos: son los del molde; hay que cargar los reales en el panel.
- Google Search Console y Bing: sin verificar todavía.
