# Knowledge Base · Informe de implementación de la etapa 1

**17 de diciembre de 2026 · Rama `feat/kb-etapa-1` · Base `1b32a66` con cambios locales previos.**

**Etapa 1 aprobada por el autor en la vista previa local.** La referencia para futuras revisiones es la [composición aprobada de Knowledge Base](../VILLA-ECOSYSTEM/planning/DESIGN-SYSTEM.md#knowledge-base). El alcance incluye K1–K4 y deja pendientes de una decisión independiente la publicación y la etapa 2.

[Vista previa local](http://127.0.0.1:4321/) · [Ciberseguridad](http://127.0.0.1:4321/ciberseguridad) · [PKI](http://127.0.0.1:4321/ciberseguridad/criptografia/pki) · [Malware local](http://127.0.0.1:4321/ciberseguridad/fundamentos/Malware)

La revisión cubre K1–K4 de `D:\Workspace\VILLA-ECOSYSTEM\planning`. Se consultaron los cuatro documentos compartidos y los ADR. No había un `DECISIONS.md` separado. Se mantiene la independencia de Knowledge Base. Sin sincronización con Notion, despliegue, cambios en los demás repositorios, versiones de dependencias, bibliotecas compartidas, API o pilotos opcionales.

## Resultado funcional

| Prioridad | Cambio | Cómo revisarlo |
|---|---|---|
| K1 | Se conservaron los seis códigos históricos de certificación, sus estados, porcentajes y temas. Las fichas de compatibilidad indican «Sin lecciones disponibles» y llevan `noindex`. Las rutas de estudio muestran el progreso sin enviar a otra pantalla vacía. | Abrir «Rutas de estudio» y [SY0-701](http://127.0.0.1:4321/cert/SY0-701). Comparar los datos, incluido el 75 % de Security+. |
| K2 | Cabecera adaptable con logotipo VA, navegación secundaria en «Sitios», acceso directo al contenido y buscador con nombre y estado. Se unificó la búsqueda por relevancia en portada, categorías y lectura. Se toleran temas sin etiquetas, incluido MITRE. | Usar Ctrl o Cmd + K, escribir PKI, recorrer resultados con flechas y pulsar Enter. Escape o «Limpiar» borran la consulta y devuelven el foco al campo. Probar una búsqueda sin coincidencias. |
| K2 | Se mantuvieron las dos vistas mediante el mismo DOM, con una activa y una preferencia local. El cuestionario conserva preguntas y respuestas durante el cambio de vista. La corrección informa de la respuesta en texto y gestiona el foco. | Contestar en Modo estudio, abrir Documentación y volver. Probar Atrás, Siguiente, Ver resultados e Intentar de nuevo. |
| K3 | «Documentación» y «Modo estudio» son los nombres elegidos por el autor. Mantienen `markdown`, `enriched` y `kb-view-mode`. «Selección de temas» evita atribuir fechas al orden del índice. | Recargar en ambas vistas. Los temas sin vista enriquecida indican su disponibilidad. |
| K4 | Fondo azul profundo, cian para selección y foco, acento por materia, Outfit y JetBrains Mono. Se redujeron tramas, sombras, cápsulas, iconos ornamentales y marcos. Búsqueda, filtro nativo de etiquetas y listas ocupan el espacio principal. | Comparar portada y temas a 320 px y en escritorio. Los diagramas anchos se desplazan dentro de su área. |

### Iconografía y lectura

La cabecera permanece visible al desplazarse. El navegador reserva su altura real y 0,75 rem adicionales al saltar a un destino. Los SVG de trazo uniforme acompañan la búsqueda, los enlaces a otros sitios, los desplegables, los accesos móviles a categorías y el selector de vista. Se mantienen las etiquetas de texto.

Cada materia tiene un icono SVG y un acento que se repiten en portada y en su índice. Las categorías y las rutas de estudio usan paneles azul oscuro. La selección de temas mantiene filas sencillas. Los encabezados de lección y las citas recuperan el color de la materia, con el fondo de lectura despejado.

La interfaz prescinde de emojis ornamentales. «Documentación» conserva los símbolos y el texto de Notion, incluidos los indicadores de la tabla de PKI. La jerarquía de lectura sitúa los títulos de nivel 1 importados bajo el título de la página sin cambiar su texto ni sus identificadores. No se modificaron los documentos de origen.

### Tratamiento de enlaces

- Se verificaron `/ciberseguridad/criptografia/criptografia` y `/ciberseguridad/criptografia/pki` como destinos de los accesos de Criptografía y PKI.
- Los enlaces de Redes y Ciberseguridad llevan a sus índices con esos nombres. No se presenta el índice general como una lección de WiFi o de la tríada CIA.
- Laboratorio interactivo, NIST y Plantilla carecían de equivalentes verificables. Se retiraron del pie los accesos que enviaban a un 404. No se crearon redirecciones engañosas. Las siete URL antiguas del pie que ya fallaban no se han restaurado como páginas. Se mantienen los destinos externos, incluido el enlace existente de HomeLab.
- Las seis rutas `/cert/{código}` son accesos directos informativos. No se agregaron al sitemap de lecciones. No se dedujo relación alguna entre certificados y temas a partir de coincidencias de texto.

## Comparación local

La referencia se obtuvo antes de editar el código, con el contenido local de Malware ya presente. Se repitió sobre `dist` en Chrome 159.0.8154.60 sin interfaz, sin acceso a recursos HTTPS externos y con movimiento reducido. Los 16 casos comunes incluyen portada, cinco categorías y diez temas. Las cifras no se comparan con el HTML de producción del informe global, que tenía nueve temas.

| Medida | Antes | Después |
|---|---:|---:|
| Destinos internos distintos sin archivo entre los enlaces de las 16 páginas | 13 | 0 |
| Documentos con ancho superior a 320 px en la carga inicial | 9/16 | 0/16 |
| Ancho de portada a 320 px | 350 px | 320 px |
| Títulos h1 visibles en portada | 0 | 1 |
| Resultados de PKI en portada | 0, excepción por etiquetas ausentes | 4, PKI primero |
| Nodos con contraste señalado por axe en PKI, vista de estudio a 320 px | 29 | 0 |
| Nodos con contraste señalado por axe en Malware, misma vista | 38 | 0 |
| Solicitudes iniciales del índice global en portada y categoría, por página | 2 | 0 |
| HTML de las 16 rutas comparables | 545 484 B | 497 123 B (−8,9 %) |
| Errores / advertencias / sugerencias de Astro | 81 / 0 / 11 | 0 / 0 / 8 |
| URL declaradas y validadas en sitemap | 16 | 16 |

Los listados usan el mismo índice local al generar el HTML. El buscador carga el JSON cuando recibe una consulta de al menos dos caracteres. Las seis fichas de compatibilidad añaden 78 427 B de HTML en total, separados de las 16 páginas de referencia.

| Muestra | HTML antes → después | HTML y recursos iniciales antes → después |
|---|---:|---:|
| Portada | 28 070 → 31 247 B | 114 529 → 58 919 B |
| Ciberseguridad | 15 903 → 13 921 B | 82 023 → 41 593 B |
| PKI | 46 852 → 43 316 B | 104 247 → 82 170 B |
| Malware | 51 529 → 48 038 B | 104 891 → 82 859 B |

Se sumaron los bytes del HTML generado y el tamaño decodificado de los recursos locales CSS, JS y JSON registrados al inicio, incluidas solicitudes repetidas y sin contar dos veces el código en línea. Quedan fuera imágenes y fuentes. No equivale a transferencia comprimida, facturación o Core Web Vitals. Con el índice cargado, 30 entradas alternando PKI, redes, RDP, mitre y una consulta vacía de resultados dieron mediana de 8,3 ms y p95 de 11,2 ms hasta el segundo `requestAnimationFrame`. Es una aproximación local al refresco visual. La excepción previa impedía comparar tiempos de búsquedas correctas.

## Pruebas y protección del contenido

- `npm run build`, `npm run validate-sitemap`, `npm run astro -- check` y `git diff --check` pasaron. El análisis final cubrió 37 archivos y mantiene ocho sugerencias. Se evitó `npm run update` porque regeneraría los índices.
- Se compararon por SHA-256 los 67 archivos previos de `public/`, `src/data/`, metadatos y página de Malware. Ninguna diferencia. Se conservaron el `AGENTS.md` local y los índices sin regenerarlos. En `WikiLayout.astro` se sustituyó la etiqueta provisional «✦ AI» tras la confirmación del autor.
- Las nueve URL y títulos del índice de `HEAD` siguen presentes en el conjunto local de diez temas y tienen salida HTML. La décima entrada solo se ha revisado en local.
- Playwright Core 1.58.0 y axe-core 4.11.1 se usaron temporalmente desde la caché local de npm sin incorporarlos al proyecto. Se comprobaron 128 combinaciones de las 22 rutas, las dos vistas de cada tema y los tamaños 320 × 480, 390 × 844, 768 × 1024 y 1440 × 900. En cada caso se verificó ancho del documento, un main y un encabezado accesible de nivel 1.
- Se inspeccionaron 216 apariciones de enlaces internos en las 22 páginas. Todos sus destinos estaban en el inventario. Se comprobaron los 32 estados de páginas y modos, más búsqueda abierta, rutas de estudio y respuesta de cuestionario, con las reglas de axe etiquetadas `wcag2a`, `wcag2aa`, `wcag21aa` y `wcag22aa`. Cero infracciones detectadas en esas 35 comprobaciones finales.
- Pasaron menú móvil y Escape, etiquetas y restablecimiento, búsqueda por teclado, ausencia de coincidencias, error de red con reintento, almacenamiento bloqueado, persistencia de vista, cuestionario completo y repetición, pasos CSR, filtro de Malware, demostración de rieles, segmentación de red y nodo SD-WAN. Sin JavaScript se verificaron los enlaces de categoría y la documentación de PKI. También se probó el servidor de desarrollo navegando desde el buscador hasta PKI.
- Se compararon las diez vistas de «Documentación» con el HTML que genera Marked desde cada fuente local de Notion. Coincidieron el texto con espacios normalizados, los títulos y sus identificadores, las celdas, el código, los enlaces y las referencias a imágenes. A 320 px se probaron Tab y Enter en «Limpiar», la activación del detalle en MITRE y la selección y deselección con Espacio y Enter de los ocho nodos de SD-WAN. Antes, los cuatro destinos del diagrama solo admitían clic.
- En 320 × 480, 390 × 844, 667 × 320, 768 × 1024 y 1440 × 900 se comprobaron la posición de la cabecera al final del documento, los enlaces directos a Criptografía y al ejemplo CSR de PKI, el salto al cuestionario y al contenido, el foco y la búsqueda tras desplazarse. A 320 px la barra midió 111 px y el destino de CSR quedó a 12 px de la barra y el título de Criptografía a 29 px. Se probó también Criptografía sin JavaScript.

## Archivos de implementación

| Archivos relativos a `knowledge` | Responsabilidad |
|---|---|
| `src/layouts/SiteLayout.astro` (nuevo), `src/layouts/WikiLayout.astro` | Estructura local, metadatos, migas, modos y jerarquía de lectura |
| `src/components/Navbar.astro`, `src/components/Footer.astro`, `src/components/Icon.astro` (nuevo) | Búsqueda, navegación persistente, destinos e iconografía SVG local |
| `src/pages/index.astro`, `src/pages/[category].astro`, `src/components/hub-categorias.astro` | Portada, filtros y listados accesibles sin esperar otra descarga |
| `src/components/hub-certificaciones.astro`, `src/components/studyPaths.ts` (nuevo), `src/pages/cert/[code].astro` (nuevo) | Una sola definición de los seis progresos existentes y su presentación |
| `src/components/Quiz.astro`, `src/styles/global.css` | Cuestionario, paleta, foco, contraste, lectura y adaptación móvil |
| `src/pages/ciberseguridad/criptografia/pki.astro`, `src/pages/redes/fundamentos/Segmentaciondered.astro` | Etiquetas de actores, nodos del diagrama y estado accesible |
| `src/pages/cloud/security/sdwan.astro`, `src/pages/ciberseguridad/frameworks/mitre-att&ck.astro` | Botones de destino accesibles, estado de selección y resultado del diagrama fuera del área desplazable. Selección comunicada en MITRE y eliminación del desplazamiento animado forzado |
| `src/pages/ciberseguridad/criptografia/TipoDeCifrado.astro` | Etiqueta del control de rieles y tipos del ejemplo existente |
| `src/components/CategorySearch.astro`, `src/components/tech-stats.astro` | Tipos y comprobaciones de elementos del DOM en componentes anteriores. No se activaron en páginas nuevas |

## Decisiones aprobadas y seguimiento

Se aprueban la distribución en dos columnas que se apilan en móvil, los paneles diferenciados por materia, la lista de temas, la densidad de lectura y las fichas de certificación sin lecciones. Se mantienen la cabecera persistente y las vistas «Documentación» y «Modo estudio». La eliminación de adornos se limita a la interfaz y respeta los símbolos del Markdown original.

### Criterios reutilizables

Son reutilizables los SVG de materias y acciones, los roles CSS `--va-*`, las reglas de foco, el patrón de dos vistas con estado preservado, la agrupación móvil de enlaces, la presentación del estado vacío y las pruebas de navegación. Recomiendo distinguir siempre la etiqueta editorial de la clave persistida y exigir que una consulta funcione con metadatos opcionales ausentes. La extracción a una biblioteca y las decisiones de publicación siguen fuera de esta entrega.

### Límites de la verificación

Las descripciones y títulos del índice se mantienen como están en la fuente, incluidas diferencias de capitalización y ortografía. No se verificaron lector de pantalla, Safari/iOS físico, métricas de campo ni entrega a través de Cloudflare. El análisis automático no certifica conformidad completa. El adaptador sigue avisando sobre Sharp en ejecución y la posible necesidad de un binding SESSION. No se tocó la configuración del proveedor.

Para volver a abrir la vista previa si finaliza el proceso local, ejecutar `npm run dev -- --host 127.0.0.1 --port 4321` desde `D:\Workspace\knowledge`. Los cambios aprobados permanecen en el árbol de trabajo local, sin commit ni publicación.
