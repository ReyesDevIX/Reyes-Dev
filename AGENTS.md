# Reyes Dev · Guía de continuidad para agentes y desarrolladores

**Actualizado el 16 de diciembre de 2026** · [Base de código ee2c77a](https://github.com/ReyesDevIX/Reyes-Dev/commit/ee2c77aa8d3c273581e7c7f1cc9f202ae4eb997d) · `origin/main` tras la PR #19. Rama de redacción `codex/documentacion-agentes`. Al iniciar la revisión estaba activa `codex/captura-parchis` (087ffc8), con idéntico árbol. Comprueba siempre la rama y el SHA actuales. Esta referencia identifica el código analizado, no certifica el despliegue activo.

[Repositorio](https://github.com/ReyesDevIX/Reyes-Dev) · [Producción](https://reyes-dev.vercel.app/) · [README](README.md) · [Forma de trabajo](COMO-TRABAJO.md)

## Índice

[Reglas](#reglas) · [Arranque](#arranque) · [Stack](#stack) · [Arquitectura](#arquitectura) · [Diseño](#diseño) · [Contenido](#contenido) · [Movimiento](#movimiento) · [Contacto](#contacto) · [Skills](#skills) · [Calidad](#calidad) · [Entrega](#entrega) · [Historial](#historial) · [Continuidad](#continuidad)

## Reglas

Reyes Dev presenta a Ismael Reyes Pérez como diseñador de interfaces y desarrollador frontend. Reclutadores, equipos y potenciales clientes deben poder entender qué hizo, probar o consultar proyectos reales, descargar el CV y contactarle. La propia web demuestra criterio visual, programación e interacción. El propietario prefiere composición editorial experimental, azul, tipografía expresiva, máscaras, movimiento cinematográfico breve y respuestas sutiles al puntero. La lectura, el teclado y el rendimiento tienen prioridad.

1. Lee este archivo antes de modificar código. Revisa `git status -sb`, diferencias locales, rama base y archivos implicados. Conserva el trabajo ajeno. Acota lecturas y explicaciones a la tarea para ahorrar contexto.
2. Trabaja en rama independiente. Respeta la arquitectura, reutiliza componentes y consulta las skills pertinentes. Evita reinstalaciones y dependencias redundantes. No modifiques áreas ajenas ni retires funciones sin autorización.
3. Preserva ambos temas, móvil, foco, movimiento reducido, imágenes personales, enlaces y animaciones que funcionan. Evita adornos sin propósito, secuencias genéricas repetidas y el regreso a paisajes, montañas o terrenos 3D.
4. No inventes clientes, puestos, fechas, capacidades ni resultados. Distingue lo implementado de lo previsto. Contrasta los cambios profesionales con el propietario y las fuentes de cada proyecto.
5. No expongas secretos ni desactives protecciones para sortear fallos. Solicita permiso para acciones destructivas. No hagas merge ni publiques en producción sin autorización explícita.
6. Verifica los cambios funcionales en navegador real y ejecuta el build antes de entregar. Crea una PR. Para tareas exclusivamente documentales respeta el alcance pedido y valida rutas, referencias y diff. Actualiza esta guía cuando cambien contratos, diseño, dependencias importantes, skills o funciones.

## Arranque

[README](README.md) pide Node.js 22.12+ y npm. Entorno observado en Windows con PowerShell, Node 24.16.0 y npm 11.15.0. No hay `engines` en la raíz. Vite instalado admite `^18 || ^20 || >=22` y React Router DOM exige >=20. Usa la pauta del README, con Git y Chrome disponibles. [Node](https://nodejs.org/en/download) · [npm ci](https://docs.npmjs.com/cli/v11/commands/npm-ci) · [Git](https://git-scm.com/docs)

```sh
git clone https://github.com/ReyesDevIX/Reyes-Dev.git
cd Reyes-Dev
git status -sb
node --version
npm --version
npm ci
npm run dev
```

`npm ci` reconstruye node_modules desde el lock. Úsalo en un clon limpio o al necesitar restaurar dependencias. El arranque local no exige archivo de entorno. Para pruebas privadas se puede limitar el host con `npm run dev -- --host 127.0.0.1`. Los scripts de desarrollo y preview declaran 0.0.0.0. Consulta la URL impresa por Vite (habitualmente puertos 5173 y 4173).

```sh
npm run
npm ls --depth=0
npm run typecheck
npm run build
npm run preview -- --host 127.0.0.1
```

`typecheck` ejecuta `tsc -b`. `build` ejecuta `tsc -b && vite build` y genera `dist/`. Preview sirve esa salida, no aplica automáticamente las cabeceras de Vercel. **No existen scripts lint ni test**. No documentes `npm run lint` o `npm test` como controles disponibles.

## Stack

Paquete privado ESM `reyes-dev` 1.0.0. Versiones exactas cotejadas entre node_modules y [package-lock.json](package-lock.json). Los rangos viven en [package.json](package.json). Las primeras seis son dependencias de ejecución. Las cinco restantes son de desarrollo.

|Paquete · documentación|Versión|Función y relación|
|---|---|---|
|[react](https://react.dev/)|19.3.1|Componentes TSX, estado, efectos y refs. StrictMode en main.tsx.|
|[react-dom](https://react.dev/reference/react-dom)|19.3.1|createRoot en main.tsx y portal al body en CodeIntro. Emparejar con React.|
|[react-router-dom](https://reactrouter.com/)|7.18.5|BrowserRouter y rutas en App, Link en cabecera, hero, proyectos y retorno.|
|[gsap](https://gsap.com/docs/v3/)|3.15.0|Timelines, matchMedia, quickTo, ScrollTrigger y SplitText importados del mismo paquete.|
|[@gsap/react](https://github.com/greensock/react)|2.1.2|useGSAP integra alcance y limpieza con React en MotionEnhancer, About, Experience y ProjectPage.|
|[lucide-react](https://lucide.dev/guide/packages/lucide-react)|0.468.0|SVG de acciones, tema, menú, competencias, diplomas y carga.|
|[typescript](https://www.typescriptlang.org/docs/)|5.7.3|Tipos, JSX automático, proyectos referenciados, control estricto y sin emisión de JS por tsc.|
|[vite](https://vite.dev/guide/)|6.4.6|Servidor, HMR, módulos, CSS y producción estática.|
|[@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react)|4.7.0|Plugin react() en vite.config.ts, integración JSX y refresco durante desarrollo.|
|[@types/react](https://www.npmjs.com/package/@types/react)|19.3.0|Tipos de JSX, refs y eventos.|
|[@types/react-dom](https://www.npmjs.com/package/@types/react-dom)|19.3.0|Tipos del montaje y portales DOM.|

[HTML](https://developer.mozilla.org/en-US/docs/Web/HTML) y [CSS](https://developer.mozilla.org/en-US/docs/Web/CSS) nativos, [SVG](https://developer.mozilla.org/en-US/docs/Web/SVG) en línea y archivos, JavaScript en theme.js y TypeScript/TSX en src. [tsconfig.json](tsconfig.json) referencia [app](tsconfig.app.json) y [node](tsconfig.node.json). Ambos usan ES2022, módulos ESNext y resolución Bundler. App incluye DOM, JSON, allowJs, isolatedModules y controles de código sin uso. [Vite](vite.config.ts) solo registra React. Sin servidor de aplicación, gestor global de estado, Tailwind ni runtime de Motion o Lottie en las dependencias directas.

## Arquitectura

```text
.
├── AGENTS.md · README.md · COMO-TRABAJO.md
├── index.html · package.json · package-lock.json · vite.config.ts
├── tsconfig.json · tsconfig.app.json · tsconfig.node.json · vercel.json
├── skills-lock.json · .agents/skills/ · .taste-skill/
├── public/
│   ├── theme.js · favicon.svg · CV-Ismael-Reyes.pdf
│   ├── hanken-latin.woff2 · hanken-license.txt · rare-ui-license.txt
│   ├── perfil.jpg · perfil.webp · perfil-mobile.webp · ismael-ilustracion.webp
│   └── careermanager.webp · parchis-acceso.webp · playwright.svg
└── src/
    ├── main.tsx · App.tsx · vite-env.d.ts · styles/global.css
    ├── pages/ HomePage.tsx · ProjectPage.tsx · Parchis.css
    ├── sections/ Hero.tsx · Projects.tsx · About.tsx · About.css · Studio.css · Experience.tsx
    ├── data/ cv.ts · technologyPaths.json · DEVICON-LICENSE.txt · SIMPLE-ICONS-LICENSE.md
    └── components/
        ├── Header.tsx · SectionHeading.tsx · MotionEnhancer.tsx · Signal.tsx
        ├── CodeIntro.tsx · CodeIntro.css · Board.tsx · ProfileImage.tsx
        ├── TechnologyIcon.tsx · GravityLetters.tsx
        └── ContactEmail.tsx · ContactForm.tsx · ContactForm.css
```

```mermaid
flowchart TD
  HTML[index.html y theme.js] --> React[main.tsx / StrictMode]
  React --> Layout[App / BrowserRouter / Layout]
  Layout --> Home[HomePage]
  Layout --> Detail[ProjectPage o MissingPage]
  Layout --> Shared[Header, main y footer]
  Layout --> Motion[MotionEnhancer por pathname]
  Home --> Sections[Hero, Projects, About, Experience, contacto]
  Data[cv.ts] --> Sections
  Data --> Detail
  Sections --> Form[ContactForm]
  Form --> Provider[FormSubmit AJAX]
  Sections --> UI[Board y TechnologyList]
  Detail --> UI
```

- [index.html](index.html) declara lang es, metadatos, favicon, script de tema, CSS y un fallback con nombre, Parchís, CV y correo. [main.tsx](src/main.tsx) reemplaza el fallback al montar React. No hay SSR. Con JS deshabilitado solo está disponible esa portada mínima.
- [App.tsx](src/App.tsx) conserva Header, enlace de salto a `#contenido`, main enfocable y pie con año dinámico y retorno. `/` y `/index.html` montan [HomePage](src/pages/HomePage.tsx). `/proyectos/:slug` busca en projects. Slug inexistente y comodín muestran MissingPage, un 404 visual que puede tener HTTP 200 por el rewrite.
- Layout usa useLayoutEffect con pathname, hash, key y tipo de navegación. Desplaza al id, añade tabindex -1 si hace falta y enfoca sin repetir el desplazamiento. Sin hash, considera POP y cambio de ruta. Home y ficha ajustan document.title. No hay transición global de salida entre rutas.
- [cv.ts](src/data/cv.ts) exporta constantes tipadas. Props y map alimentan la vista. CareerManager, descripciones de competencias y varios textos de contacto están en JSX. Editar cv.ts no actualiza automáticamente el PDF, index.html ni esos textos. No hay carpetas propias de servicios, hooks o tests de aplicación. `useFallingGlyphs` es interno de GravityLetters.
- Reutiliza SectionHeading para título con punto, TechnologyList para logos, Board para la ilustración del tablero, ContactEmail para mailto y ProfileImage para foto y fallback. Signal.tsx permanece como pieza histórica. Antes de borrar comprueba importaciones, rutas públicas y documentación. Encapsula nuevas escenas en su sección con ref, clases específicas y CSS local importado. Las hojas importadas siguen siendo globales.

## Diseño

[Tokens y layout](src/styles/global.css). La cascada importa, especialmente las redefiniciones al final del archivo.

|Variable|Oscuro por defecto|Claro|Uso|
|---|---|---|---|
|--bg|#090d18|#f8fafc|Lienzo|
|--ink|#f8fafc|#0f172a|Texto principal|
|--muted|#b7c5db|#475569|Texto secundario|
|--line|#42506a|#9caec5|Separadores|
|--accent|#60a5fa|#1d4ed8|Enlaces, cursivas, foco y circuitos|
|--accent-ink|#081529|#fff|Texto sobre acento|
|--surface|#111827|#e8eff9|Paneles|
|--dark|#101b30|#eef3fb|Superficie de contraste|
|--art|#3b82f6|#2563eb|Azul del marco y contacto|
|--art-ink|#091426|#fff|Texto sobre arte|

[theme.js](public/theme.js) se ejecuta en head antes del CSS para reducir destellos. Solo `reyes-theme=light` en localStorage activa claro. En ausencia o fallo usa dark. [Header](src/components/Header.tsx) inicia desde dataset.theme, conmuta data-theme en html y persiste si puede. El meta theme-color sigue oscuro. Usa variables por pares, comprueba controles, hover y foco en ambos temas. No presupongas que el usuario sigue el sistema operativo.

**Paletas locales.** [Intro](src/components/CodeIntro.css) usa #080d1c, #3380ff, #70aaff, #718aad y #e7efff. [Perfil](src/sections/About.css) combina #143f84, #327fff, #8bcfff, #477ffd, #dbfaff y #2d70ef en el borde cónico, con dos anillos de sombra y radios de 14 px. Paneles con esquinas 3/20/3/3 px y color-mix. Tablero marfil #f7eedc, nidos #fff3dd, patios #d06a56, #729fb8, #e4b85c y #80aa89. Cuadrícula #dedfe8 y #53557138, contornos #554f43, #554f4355, #554f4370, #716854 y #81796b. Volumen #bdae8c, #776e59 y #15286199. Revisa también #6a6152, #bdc2d0, #d5d6d2, #ffffff90 y máscaras negras en global.css. Para cristal consulta Contacto. Inspecciona la cascada con `rg -o --no-filename '#[0-9a-fA-F]{3,8}' src -g '*.css'` antes de cambiar colores fijos.

**Tipografía.** Hanken variable local, peso 100–900, swap, Segoe UI y sans-serif de reserva. Cuerpo 1.0625rem/1.5. H1–H3 parten de .96 y tracking -.07em. Nombre 820, clamp(4.4rem,14vw,14rem), .84 y -.075em. Lead 450/1.08, strong 760. Títulos de sección 760, clamp(3.5rem,8.1vw,8.7rem). Georgia/Times New Roman cursiva 400 para énfasis, Georgia 500 en bio. --mono usa ui-monospace, Consolas y monospace para labels .78rem/1.5, peso 500 y tracking .05em. Mantén tildes, descendentes y aire dentro de máscaras.

**Medidas.** .wrap centra min(91%,1440px), .section usa clamp(64px,8vw,136px), barra sticky de 64 px, scroll-margin-top 72 px, acciones Flex con wrapping. Grid hero 1fr/.76fr y 8% de separación. Perfil .68fr/1.32fr y 10%. Circuito en tres tracks iguales. Ajustes por componente, en px:

- 960 de ancho y 680 de alto habilitan escenas fijadas. Hasta 860 se apilan paneles de perfil, hasta 820 contacto y hasta 800 se pliega la navegación.
- Hasta 740 se apilan etapas de Parchís, 720 su cabecera, 680 cambia el arco, se simplifica el bento y se apilan hitos. Hasta 640 se reorganizan nombre, proyectos y perfil. A 360 hay ajustes adicionales. Comprueba los límites adyacentes y no ocultes desbordamiento de toda la página para resolver un título cortado.

## Contenido

### Inicio y navegación

[Hero](src/sections/Hero.tsx) combina metadatos de especialidad y ubicación, nombre de profile.shortName separado por palabras y letras, frase «Diseño interfaces. Las convierto en código.», resumen, enlaces a proyectos y contacto. La ilustración personal `/ismael-ilustracion.webp` (680×848 declarados) tiene prioridad alta. El arco .hero-art usa 4 px de relleno azul, máximo 17.6rem y 11rem en móvil. Mantén su proporción y la V en la firma. Los destinos son `/#inicio`, `/#proyectos`, `/#sobre-mi`, `/#habilidades`, `/#experiencia`, `/#formacion` y `/#contacto`. No todos aparecen en el menú.

### Proyectos

[Projects](src/sections/Projects.tsx) enumera projects y luego incluye un caso aparte. [ProjectPage](src/pages/ProjectPage.tsx) y [Parchis.css](src/pages/Parchis.css) son específicos pese al parámetro dinámico.

- **Parchís multijugador**, `/proyectos/parchis-multijugador`. Colaboración en acceso y sala de espera con código, sin registro. El cliente permite probar el flujo y jugadores simulados. Multijugador real en desarrollo. JavaScript, Vite, Node.js, SVG y arquitectura prevista con Express y Socket.IO. La aportación descrita cubre diseño de pantallas y PR de interfaz. [Repositorio del juego](https://github.com/ReyesDevIX/Parchis).
- [Board](src/components/Board.tsx) compone patios, nidos, carriles y centro con DOM, CSS y perspectiva. Es decorativo y aria-hidden. La [captura](public/parchis-acceso.webp) es del cliente real, actualizada en #19 desde Chrome, 1620×1200 con proporción HTML 1080×800. El relato alterna objetivo, interfaz, colaboración y estado. Conserva figcaption, texto alternativo, logos y enlace. Si cambia el cliente, vuelve a capturarlo desde su fuente y conserva la relación 1.35. FFmpeg se usó externamente para WebP.
- **CareerManager**, gestor de Modo Carrera de EA SPORTS FC 27, en desarrollo. [Aplicación](https://career-manager-ten.vercel.app/) · [Repositorio](https://github.com/ReyesDevIX/CareerManager) · [Captura Puerto Norte CF](public/careermanager.webp). El texto del portfolio declara plantillas, fichajes, estadísticas, economía, cantera, temporadas y datos extraídos del juego conectados a Supabase. Sincronización automática completa en pruebas. Ismael participa en decisiones técnicas y visuales, diseño de funciones, pruebas con partidas propias, contraste de datos y detección de errores. Es evidencia declarada en la ficha, no una auditoría independiente del otro repositorio.
- Su desplegable atribuye al proyecto React, Vite, TypeScript, HTML5, CSS3, Barlow y Barlow Condensed, CSS Modules, Lucide, Node.js, Supabase, PostgreSQL, autenticación, RLS, SQLite, lectura de partidas, Vitest, Playwright, ESLint, pruebas de navegador, Git, GitHub, Vercel, ChatGPT, Codex y skills personalizadas. No extrapoles versiones ni dependencias al portfolio.
- **Nuevo caso**. Decide si requiere ruta. Para una ficha interna define slug único, title, category, status, description, sections con title/text, stack, link y linkText. Antes de ampliar el array separa la plantilla específica. Actualmente todos sus elementos recibirían Board, título literal de Parchís, foto y relato numerado. Asocia visual y textos al slug correcto, conserva enlaces profundos y prueba recarga, retorno, 404 y lector de pantalla. Para un caso externo sigue el patrón de CareerManager.

### Perfil y competencias

[About](src/sections/About.tsx) reúne [ProfileImage](src/components/ProfileImage.tsx), título con role heading nivel 2, bio del perfil, tres paneles y competencias. `perfil-mobile.webp` y `perfil.webp` se seleccionan por srcSet y sizes, carga diferida y fallback IR con nombre accesible. `perfil.jpg` permanece en public. El marco recorta a 4:5 con object-position 36% vertical. Las expresiones azules dependen de la regex keywords. Si cambia la bio, comprueba los cuatro emparejamientos y la lectura continua.

- Colaboro agrupa trabajo en equipo y resolución de problemas. Aprendo toma «Aprendizaje continuo» por igualdad literal de título. Comunico presenta español nativo, valenciano con buen dominio e inglés básico. Si renombras o reordenas, revisa el filtro, la selección por índice y los selectores nth-of-type.
- Diseño y desarrollo (`#habilidades`) enlaza Idea → Diseño → Código. Cuatro competencias locales, iconos PenTool, Code2, Terminal y GitPullRequest en orden paralelo. [Studio.css](src/sections/Studio.css) distribuye un dl de cinco columnas con tramos 3/2 y 2/3. El laboratorio de símbolos se activa al pulsar y no contiene datos profesionales.
- **Tecnologías**. HTML5, CSS3, JavaScript, React, PHP, Node.js, Git, GitHub, WordPress, Elementor y Vite se leen de technologies. MVC y Redes locales se retiraron en #16. Para altas y bajas edita ese registro y revisa usos compartidos. [TechnologyIcon](src/components/TechnologyIcon.tsx) elige [path SVG](src/data/technologyPaths.json), recurso Playwright o iniciales/nombre. Usa claves únicas y grafía exacta. Revisa licencias antes de incorporar marcas. Los stacks de cada caso se mantienen por separado.

### Trayectoria y contacto

[Experience](src/sections/Experience.tsx) recorre experiences, education y courses. Serendipium/Joseda Education y tres meses de prácticas en Vinalopó Parques Infantiles conservan funciones desplegables y enlaces. El primer registro no aporta fechas concretas. DAW desde 2025 y SMR 2023–2025 en IES Poeta Paco Mollà. Los cursos de mayo de 2025 enlazan a [Prompting responsable, 8 h](https://drive.google.com/file/d/1UAd0gDzWryja67IStbVL3QTxpNoZ66Bx/view?usp=sharing) e [IA y productividad, 2 h](https://drive.google.com/file/d/16UOQChZ4sbbBMmKDUfP4GWhaWsXSU59Q/view?usp=sharing). Nueva pestaña con noopener noreferrer. Para añadir un hito respeta el orden, la clave única role/degree/title y los campos realmente renderizados. La propiedad note académica está en datos. Verifica permisos de Drive en sesión anónima.

HomePage cierra con «¿Hablamos?», texto y enlaces a correo, [CV](public/CV-Ismael-Reyes.pdf), [GitHub](https://github.com/ReyesDevIX) y [YouTube](https://www.youtube.com/@Reyes-Dev). El formulario va a la derecha. Si cambia el destinatario revisa también [ContactEmail](src/components/ContactEmail.tsx), el fallback y la configuración externa.

## Movimiento

[MotionEnhancer](src/components/MotionEnhancer.tsx) se monta con key pathname y scope main. Registra useGSAP, [ScrollTrigger](https://gsap.com/docs/v3/Plugins/ScrollTrigger/) y [SplitText](https://gsap.com/docs/v3/Plugins/SplitText/). Las escenas de portada se protegen comprobando .hero. About, Experience y ProjectPage tienen sus propios contextos. No apliques un segundo revelado al mismo título.

**Lectura de la tabla.** Tiempos en segundos. Un porcentaje aislado indica `start: 'top NN%'` con once en entradas. Los movimientos scrub dependen del scroll. Cuando no se indica curva, la escena hereda el valor de GSAP o CSS. Las entradas GSAP siguientes se condicionan a movimiento normal, también en móvil salvo límites indicados. M = MotionEnhancer. Las hojas de cada sección contienen sus estados finales.

|Escena y responsable|Activación y coreografía|Punto de ajuste y riesgo|
|---|---|---|
|Nombre y cabecera, global.css|Letra bajo ratón fino cambia a contorno de 1 px en .18 ease. Menú abierto entra desde −7 px y opacidad .4 en .19 ease-out.|Mantén aria-label del nombre y spans decorativos. La entrada por palabras fue sustituida en #17.|
|Hero, M|.hero-art visible entre top bottom y bottom top, --float-y de 0 a −8 px en 6, sine.inOut, yoyo infinito. En escritorio grande el h1 pasa a xPercent 2 y escala .94 desde top 65px hasta 40% 65px, scrub lineal.|Mueve el arco completo. Conserva la V fuera del h1 transformado.|
|Títulos, M|H2 de portada al 94%, caracteres desde yPercent 45 y opacidad 0, .48 power3.out, stagger .026, aria auto.|Revertir la división antes de repetir. La cabecera de About usa su propia máscara.|
|Casos, M|.feature-copy al 82%, y 18 y opacidad .35, .65 power2.out. CareerManager al 88%, xPercent −36, escala .82 y corte derecho 100%, 1.|Evita recortar el foco dentro del contenedor.|
|Escena Parchís, M|Desde 960×680, solo si stage mide menos que innerHeight − 68. Pin desde top 65px por 45% del alto de ventana, scrub .3, invalidateOnRefresh. Inset 6/0/6/10% a cero, tablero −23° a 0 y .78 a 1.06.|Mantén la comprobación de altura. En móvil deja el tablero accesible en flujo normal.|
|Imanes y profundidad, M|Ratón fino, quickTo .28 power3.out. Pills ±4 px, board-frame y case-poster ±2.5°, perspectiva 950, brillo radial .25. Salida/cancelación vuelve a cero.|No acumular transform de hover en el mismo nodo. Iconos de enlaces se desplazan 2 px en .2 cubic-bezier(.2,.7,.2,1).|
|Retrato, M + About.css|Marco al 85%, y 12 e inset inferior 15%, .75 power2.out. Padre .about-float de 0 a −21 px, 4.5 sine.inOut yoyo, pausa fuera de vista. Pseudo de 3 px enmascarado con --portrait-phase 360° en 9 lineal infinito.|Mantén tres capas. El bucle CSS no comparte la pausa GSAP.|
|Sobre mí, About|Al 80%, dos spans desde .55em y máscara, .65 power3.out, stagger .09. Si ya está dentro omite la preparación.|Comprueba acceso por hash, fuentes y acentos.|
|Circuito, About|Desde 861 px al 82%. Tronco SVG .45 power1.inOut, ramas .22 escalonadas .045, nodos .16 cada .04 solapados .14, tarjetas y 12 y opacidad 0 en .45 cada .08. circuit-ready inicia pulso 6 ease-in-out.|Centros a media pista y sus dos pasos siguientes. Mantén tres columnas iguales y gap compartido. Hasta 860 cable vertical 7 y entradas individuales y 18, .6 power3.out al 82%.|
|Paneles y logos, About|Desde 641 con ratón, quickTo .35 en dos ejes ±2.5°, halo .28, borde y sombra .25. Botones .tech-item limitados a ±4 px, .45 elastic.out(1,.55).|Inclina el hijo, revela el padre. AbortController libera eventos. Tooltip de TechnologyIcon por foco, clic o ratón, .15 ease, cierra con Escape, blur o salida.|
|Proceso y bento, About|Al 80% segmentos desde scaleX 0 por la izquierda, .6 cada .45. Coordenadas relativas de ratón alimentan spotlight radial de 230 px.|Conserva el contraste sin hover. El dibujo del proceso es CSS y GSAP.|
|GravityLetters|Pulsación suelta símbolos, mantener 300 ms repite cada 120 ms. Máximo 18, tamaño base 28, gravedad 800, rebote .22, squash 160 ms, salida 350 ms. RAF, refs, alturas por columnas y animación DOM.|deviceTilt false. Enter/Espacio generan símbolos. Movimiento reducido usa still. Revisar cancelación de captura, RAF y temporizadores al salir.|
|Trayectoria, Experience|Progreso scaleY desde arriba, 80% hasta bottom 60%, scrub lineal. Hitos y 14 y opacidad .2 en .48 al 80%.|ResizeObserver refresca tras cambios de altura. Desconectar al desmontar.|
|Ficha, ProjectPage|Título al montar desde y 22 y opacidad 0 en .65 con .13. Diagrama al 88%, máscara inferior 34% .85. Captura al 80%, inset 0/8/12/8% en .8.|Parchis.css inclina tablero con --orbit ±8° en .4, nido 90° .45 y captura 1.3° .35 al hover.|
|Relato de ficha|Progreso vertical lineal 80% a bottom 52%. Cada paso al 82% power2.out. Regla escala X .6, número desde .94 en .55, texto desde ±10 px e y 8 en .5, stagger .09 desde .08.|Alternancia de orden solo en escritorio. Flecha de repositorio gira 45° en .25. Mantén revertOnUpdate al cambiar project.|
|Formulario, M y ContactForm.css|88%, y 12 y opacidad .35 en .55, limpia transform. Desde 821 y ratón, giro ±3° con perspectiva 1100 en .28 ease-out y reflejo según puntero.|Suspendido en focus-within. Foco y botón .2, elevación 2 px y spinner 1 lineal durante envío.|
|Tema, global.css|Cambio de color y fondo .2 en elementos seleccionados cuando se permite movimiento.|No animes el primer pintado ni fuerces transición global.|

### Intro y ciclo de vida

[CodeIntro](src/components/CodeIntro.tsx) usa useLayoutEffect y dialog modal en portal. `reyes-code-intro-v1` en sessionStorage y seen en memoria. Omite al existir hash, scrollY > 2, preferencia reducida o sesión vista. Un acceso por hash omite esa entrada y puede dejar la intro disponible al volver sin hash.

1. Desde 0, ocho fragmentos relativos al viewport aparecen en .14, separación .022. Desde .27 convergen en .55 power2.inOut. A .45 las letras suben 60% y se abren desde inset 90% en .38 cada .042.
2. V poligonal visible desde .78 en .14. A 1.06 se separa .17. A 1.23 ocupa la pantalla en .54 power3.inOut. A 1.77 se oculta la superficie y el mismo polígono se repliega en .83 hacia el rectángulo medido de .hero-v. El ancla real permanece oculta hasta el cierre a 2.6. Preserva el número y orden de vértices.
3. Clic, Escape, Enter, espacio, resize, cambio de preferencia, excepción o límite de 3300 ms cierran. Se restauran overflow, visibilidad y foco, se abortan listeners y se mata la timeline. El desmontaje con close(false) evita marcar como vista la pasada de prueba de StrictMode.

Patrón real de retirada en MotionEnhancer:

```tsx
return () => media.revert();
```

Usa useGSAP con scope y matchMedia. Registra la limpieza del callback que crea listeners, observers y splits. Evita killAll global. Para nuevas entradas mide el elemento real, activa al cruzar el umbral y deja el contenido legible si se entra a media página. Usa clearProps selectivo al terminar. No asignes a dos animaciones el mismo transform. Ajusta refresh tras desplegables o variaciones de tamaño, nunca en cada movimiento. Usa quickTo para eventos frecuentes y pausa bucles costosos. Comprueba reducir movimiento en caliente, cambio de ruta, retorno, reescalado y navegación con teclado durante la entrada.

## Contacto

[ContactForm.tsx](src/components/ContactForm.tsx) · [Estilos](src/components/ContactForm.css) · [FormSubmit AJAX](https://formsubmit.co/ajax-documentation) · [Opciones](https://formsubmit.co/documentation)

- Dos columnas 1.3fr/1fr, panel máximo 29rem, radio 1rem. Fondo art con reflejos #9cc9ff80 y #172e9360. Panel #d9ebff8c o #eef6ffba, brillo #d8ecff66, blur 20 px, saturación 135%, borde #e7f5ffb3, sombras #ffffff80 y #152f6426. Texto #0a1e39, campos #102641 sobre #f6fbffe3, botón #143e85 y blanco. Mantén alternativa de correo y details de privacidad con enlace al proveedor.
- onSubmit previene navegación. FormData se convierte a objeto, email requerido type=email hasta 254 caracteres, _subject hasta 150 y message hasta 5000. Los dos últimos requieren contenido tras trim, se limpia setCustomValidity al escribir. _honey oculto corta el envío si hay valor. No se envía _captcha=false. La ejecución efectiva de CAPTCHA en AJAX depende del servicio.
- El destino por defecto es profile.email, `ismaelreyeselda@gmail.com`. Se concatena `https://formsubmit.co/ajax/` con encodeURIComponent(id). POST HTTPS con Accept y Content-Type application/json, cuerpo JSON con los nombres anteriores y AbortSignal.timeout(20000). Sin almacenamiento local de mensajes. `VITE_FORMSUBMIT_ID` opcional sustituye el destinatario por el identificador público entregado tras activación. Se incorpora al compilar. El mailto sigue siendo público. Nunca poner secretos en VITE_*.
- idle → sending bloquea fieldset y usa pending.current contra duplicados. Exige response.ok y JSON con success booleano true o cadena "true". Solo entonces reset y accepted. Error HTTP, red, timeout o JSON inválido conservan los datos. role=status y aria-live polite anuncian el resultado. Una aceptación no prueba entrega.
- **Pendiente de confirmar**. En #13 se corrigió connect-src 'none'. Hubo pruebas simuladas y una consulta real vacía agotó el tiempo de espera. No consta recepción de extremo a extremo. Para verificarla con autorización, realizar primer envío desde el dominio previsto, confirmar el correo de activación en la cuenta destinataria, comprobar spam y realizar un envío identificado posterior. Si hay id público, configurar por entorno y recompilar. No repetir solicitudes reales como rutina de QA.

**Diagnóstico en orden**. Confirmar commit y dominio. En Network examinar documento, todas las políticas y posibles meta CSP. Si falta POST y hay violación connect-src, corregir la restricción concreta. Si hay OPTIONS, comprobar origen, CORS y permisos del servidor para POST y Content-Type. Si hay POST, examinar estado, contenido JSON, mensajes de activación y límites. Distinguir timeout o bloqueo de extensión de rechazo HTTP. No usar no-cors ni simular aceptación. Si el proveedor acepta pero no llega, revisar destinatario, activación y correo no deseado. No copiar datos personales a logs o incidencias.

[vercel.json](vercel.json) aplica a todas las rutas:

```text
default-src 'none'; script-src 'self'; style-src 'self'; img-src 'self' data:; font-src 'self'; connect-src 'self' https://formsubmit.co; object-src 'none'; frame-src 'none'; frame-ancestors 'none'; base-uri 'self'; form-action 'none'; upgrade-insecure-requests
```

form-action bloquea envío HTML nativo. fetch usa connect-src. Mantén recursos del mismo origen, revisa antes de incorporar CDN, scripts o frames. X-Content-Type-Options nosniff, Referrer-Policy strict-origin-when-cross-origin, Permissions-Policy deniega cámara, micrófono, geolocalización, pago y USB. HSTS 31536000 s con subdominios y X-Frame-Options DENY. [CSP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP) · [Configuración de Vercel](https://vercel.com/docs/project-configuration).

## Skills

Las 13 carpetas coinciden con [skills-lock.json](skills-lock.json), formato 2, con source, skillPath, commit y computedHash. Todas instaladas en el repositorio para agentes. No entran en el bundle. Los enlaces de origen apuntan a la revisión registrada. [Informe #2](.taste-skill/EXPERIMENTAL.md) distingue uso documentado de mera disponibilidad. «Consultar» expresa una aplicación recomendada, sin atribuir una ejecución histórica individual. Las guías GSAP se aplican al GSAP 3 instalado, React usa además @gsap/react. Las creativas son orientaciones en Markdown.

|Guía local|Origen fijado|Uso y compatibilidad|
|---|---|---|
|[creative-direction](.agents/skills/creative-direction/SKILL.md)|[akais-alt/ai-motion-design-skills](https://github.com/akais-alt/ai-motion-design-skills/blob/36f19a03d54d92d79e1ce5b444f18872a76e7009/skills/creative-direction/SKILL.md)|Dirección, secuencia y encuadre del rediseño #2. Definir objetivo antes de animar.|
|[design-taste-frontend](.agents/skills/design-taste-frontend/SKILL.md)|[Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill/blob/6c0b5c78f5d31776e2210305abaa210cdc0030bf/skills/taste-skill/SKILL.md)|Taste 2.5.1. Composición, copia y control visual #1–2. Node 22+ y navegador para verificadores.|
|[gsap-core](.agents/skills/gsap-core/SKILL.md)|[greensock/gsap-skills](https://github.com/greensock/gsap-skills/blob/aed9cfd3277740755f6bfc1155c7aa645403b760/skills/gsap-core/SKILL.md)|API, easing y matchMedia. Consultar para flotaciones y quickTo.|
|[gsap-frameworks](.agents/skills/gsap-frameworks/SKILL.md)|[greensock/gsap-skills](https://github.com/greensock/gsap-skills/blob/aed9cfd3277740755f6bfc1155c7aa645403b760/skills/gsap-frameworks/SKILL.md)|Guía Vue/Svelte. Instalada, sin aplicación directa al runtime React.|
|[gsap-performance](.agents/skills/gsap-performance/SKILL.md)|[greensock/gsap-skills](https://github.com/greensock/gsap-skills/blob/aed9cfd3277740755f6bfc1155c7aa645403b760/skills/gsap-performance/SKILL.md)|Consultar para transformaciones, RAF y pausas.|
|[gsap-plugins](.agents/skills/gsap-plugins/SKILL.md)|[greensock/gsap-skills](https://github.com/greensock/gsap-skills/blob/aed9cfd3277740755f6bfc1155c7aa645403b760/skills/gsap-plugins/SKILL.md)|Consultar para registrar SplitText y ScrollTrigger una vez.|
|[gsap-react](.agents/skills/gsap-react/SKILL.md)|[greensock/gsap-skills](https://github.com/greensock/gsap-skills/blob/aed9cfd3277740755f6bfc1155c7aa645403b760/skills/gsap-react/SKILL.md)|useGSAP y limpieza de escenas #2.|
|[gsap-scrolltrigger](.agents/skills/gsap-scrolltrigger/SKILL.md)|[greensock/gsap-skills](https://github.com/greensock/gsap-skills/blob/aed9cfd3277740755f6bfc1155c7aa645403b760/skills/gsap-scrolltrigger/SKILL.md)|Disparos, scrub y pin de Parchís #2 y perfil.|
|[gsap-timeline](.agents/skills/gsap-timeline/SKILL.md)|[greensock/gsap-skills](https://github.com/greensock/gsap-skills/blob/aed9cfd3277740755f6bfc1155c7aa645403b760/skills/gsap-timeline/SKILL.md)|Coordinación temporal #2 e intro.|
|[gsap-utils](.agents/skills/gsap-utils/SKILL.md)|[greensock/gsap-skills](https://github.com/greensock/gsap-skills/blob/aed9cfd3277740755f6bfc1155c7aa645403b760/skills/gsap-utils/SKILL.md)|Consultar para clamp, escalas y rangos de imanes.|
|[kinetic-typography](.agents/skills/kinetic-typography/SKILL.md)|[akais-alt/ai-motion-design-skills](https://github.com/akais-alt/ai-motion-design-skills/blob/36f19a03d54d92d79e1ce5b444f18872a76e7009/skills/kinetic-typography/SKILL.md)|Jerarquía, ritmo y máscaras #2 e intro #17.|
|[motion-design](.agents/skills/motion-design/SKILL.md)|[LottieFiles/motion-design-skill](https://github.com/LottieFiles/motion-design-skill/blob/d77a9fc8cb371cab1ba5420df5bfd232cd14c9bb/skills/motion-design/SKILL.md)|Coreografía de menús e iconos #2. Solo pautas escritas.|
|[transitions](.agents/skills/transitions/SKILL.md)|[akais-alt/ai-motion-design-skills](https://github.com/akais-alt/ai-motion-design-skills/blob/36f19a03d54d92d79e1ce5b444f18872a76e7009/skills/transitions/SKILL.md)|Continuidad entre composiciones #2 y transición de la V #17.|

**Restauración**. En primer lugar recupera los archivos versionados desde Git. En un clon normal ya están presentes. Ante pérdidas locales, examina el diff y usa `git restore --source=HEAD --worktree -- .agents/skills/NOMBRE` únicamente para una carpeta ausente sin trabajo que conservar, sustituyendo NOMBRE por la fila exacta. Para recuperar de origen, estos comandos corresponden a nombres y fuentes del lock y a la sintaxis de [skills](https://github.com/vercel-labs/skills). No se reinstalaron en esta revisión. La rama remota puede cambiar. Inspecciona primero los SKILL.md, dependencias y scripts, compara los hashes y revisa el diff del lock.

```sh
npx skills add Leonxlnx/taste-skill --skill design-taste-frontend -a codex -y
npx skills add https://github.com/greensock/gsap-skills -a codex -y
npx skills add LottieFiles/motion-design-skill -a codex -y
npx skills add akais-alt/ai-motion-design-skills --skill creative-direction -a codex -y
npx skills add akais-alt/ai-motion-design-skills --skill kinetic-typography -a codex -y
npx skills add akais-alt/ai-motion-design-skills --skill transitions -a codex -y
```

El comando de GreenSock recupera la colección. Para una sola guía añade `--skill gsap-react` o el nombre exacto de la tabla. Si el selector aún no refleja las carpetas, abre otra sesión en el repositorio. El informe #2 consigna una alerta histórica de Snyk para motion-design. Se leyeron directrices sin ejecutar comandos de terceros. No extrapolar ese resultado a otra revisión. ChatGPT y Codex asistieron al desarrollo, sin API de IA en el sitio.

### Procedencia de recursos y licencias

- [GravityLetters.tsx](src/components/GravityLetters.tsx) procede del [registro Rare UI](https://github.com/swamimalode07/rare-ui/blob/main/public/r/gravity-letters.json), adaptado a CSS y teclado. Mantén crédito visible a [Rare UI](https://rareui.com), copyright Swami Malode 2026 y [licencia completa](public/rare-ui-license.txt). MIT con Commons Clause y atribución. No redistribuir los componentes como producto separado.
- [Magic UI](https://magicui.design/) orienta Bento Grid y Animated Beam. [Aceternity](https://ui.aceternity.com/) orienta Card Spotlight y Timeline. Registros consultados, efectos adaptados con JSX, CSS y GSAP. No hay paquetes completos de esas colecciones. [Skills UI](https://skillsui.app/skills/glassmorphism) y [UI Skills](https://www.ui-skills.com/skills/iart-ai/glassmorphism) son referencias del cristal. Glassmorphism no figura como skill instalada.
- [Soft](https://soft.ismaeldev.com/) y [Jose Web](https://jose-web.com/) inspiraron mezcla tipográfica y ritmo de scroll. [Codrops](https://tympanus.net/codrops/) fue referencia conceptual para intro y circuito. Los artículos respondieron 403 en las consultas anteriores. No atribuirles código importado.
- [Hanken Grotesk](public/hanken-license.txt) SIL OFL 1.1, [Devicon](src/data/DEVICON-LICENSE.txt) MIT y [Simple Icons](src/data/SIMPLE-ICONS-LICENSE.md) CC0. Preserva avisos, procedencia de logos y derechos de marca. El repositorio carece de licencia general explícita en la raíz. No asumir permiso para reutilizar fotos, CV o capturas fuera del proyecto.

## Calidad

### Evidencia disponible

[Informe inicial](.taste-skill/INFORME.md), [rediseño experimental](.taste-skill/EXPERIMENTAL.md), [Chrome](.taste-skill/experimental/browser.txt), [layout](.taste-skill/experimental/layout.txt), [copy](.taste-skill/experimental/copy.txt) y [rendimiento](.taste-skill/experimental/perf.txt) son históricos. Incluyen una versión cromática sustituida. El informe registra typecheck, build y pruebas entre 320 y 1440 px, CV, fallback y navegación. Las verificaciones posteriores comunicadas en #17–19 cubrieron intro y salto, geometría del circuito hasta 1920 y proporción de la captura en Chrome a 390 y 1440. [Playwright](https://playwright.dev/) con playwright-core y Chrome se utilizó externamente. No existe suite persistente ni runner de CI de la aplicación en el árbol. No asumir cobertura, auditoría WCAG, rendimiento de campo ni disponibilidad actual de terceros.

### Validadores de Taste

Desde raíz, con preview activo y perfil temporal independiente para Chrome, ejemplo PowerShell basado en el SKILL.md local. Revisa los argumentos de la versión instalada. Los controles pueden generar capturas e informes. No los incluyas por defecto en el diff. El lint del HTML fuente solo ve el fallback, para valorar la SPA usa HTML renderizado.

```powershell
$skillDir = '.agents/skills/design-taste-frontend'
$siteUrl = 'http://127.0.0.1:4173'
$testProfile = Join-Path $env:TEMP 'reyes-taste-profile'
node "$skillDir/scripts/copy-lint.mjs" index.html --kind service
node "$skillDir/assets/layout/check.mjs" --url $siteUrl --profile $testProfile --sizes 1440x900,390x844 --shots shots/layout
node "$skillDir/scripts/perf.mjs" $siteUrl --profile $testProfile
```

También están consistency.mjs, shoot.mjs y gate.mjs. Consulta el protocolo de inicio y cierre de la guía antes de generar un gate. No equipares la existencia del script con una pasada satisfactoria.

### Checklist obligatorio para cambios funcionales

- [ ] Revisar git diff, archivos sin seguimiento, typecheck y build. Servir dist y abrir Chrome real con consola y red limpias.
- [ ] Probar 390 y 1440 px, incluir 320, 768, 1024 y 1920 si cambia composición. Redimensionar sin recargar. Comprobar scrollWidth frente a clientWidth, zoom, carga tardía de fuentes y que no se corten foco, retratos, palabras ni tooltips.
- [ ] Alternar oscuro/claro, recargar, comprobar persistencia y contraste de texto, bordes y foco. Medir combinaciones nuevas. Verificar sin ratón y con tacto.
- [ ] Recorrer con Tab y Shift+Tab. Comprobar enlace de salto, menú con aria-expanded, foco inicial en primer enlace y Escape con retorno. Validar nombres de iconos, alt, aria-hidden decorativo, etiquetas, aria-describedby y role tooltip. Mantener el foco visible de 2 px con separación de 4 px.
- [ ] Probar sesión nueva y repetida, salto de intro, hash directo, navegación atrás, apertura de details, entrada de escenas solo al llegar, fin de pin y movimiento reducido. Comprobar que la página sigue usable si falla una imagen o el almacenamiento.
- [ ] Abrir ficha por navegación y URL directa, revisar CTA, repositorios, CV descargable, diplomas, enlaces externos y 404. Confirmar imágenes decodificadas y proporciones.
- [ ] Para contacto interceptar AJAX en pruebas. Cubrir vacío, email inválido, espacios, doble clic, espera, 200 con success false y true, error HTTP, JSON inválido y timeout. Comprobar conservación de datos y anuncio accesible. Verificar cabeceras reales en preview. Separar pruebas simuladas y entrega real autorizada.
- [ ] Registrar navegadores, tamaños, commit y fallos pendientes en la PR. Revisar la preview y pedir aprobación antes de fusionar.

## Entrega

[GitHub PR](https://docs.github.com/en/pull-requests) · [Vercel Git](https://vercel.com/docs/git) · [Despliegues](https://vercel.com/docs/deployments)

```sh
git status -sb
git diff
git diff --cached
git fetch origin main
git log -1 --oneline origin/main
git switch -c codex/descripcion-breve origin/main
# Implementar, probar y revisar los archivos concretos
git diff --check
git add -- ruta-del-cambio
git diff --cached --stat
git commit -m "Describe el cambio y su finalidad"
git push -u origin codex/descripcion-breve
```

Sustituye los ejemplos por la rama y rutas reales. Si hay trabajo local conserva su base y evita arrastrar cambios ajenos. El historial usa feat/ y codex/, commits descriptivos en español y prefijos como docs:. No hay evidencia de un formato obligatorio automatizado. Desde GitHub abre PR hacia main, incluye alcance, pruebas y límites. Con GitHub CLI autenticada se puede usar `gh pr create --base main --fill` y `gh pr checks`. Es opcional.

- Vercel detecta Vite, ejecuta npm run build, publica dist y reescribe rutas sin punto fuera de assets/ a index.html. Si falla la ficha al recargar, revisar rewrite, mayúsculas de recursos y cabeceras. Preview corresponde al commit de rama y puede exigir login. Una preview protegida o un check verde no acreditan una prueba visual.
- Producción está asociada a main. Tras aprobación y merge compara `git ls-remote origin refs/heads/main` con Source del despliegue Production actual y la asignación del dominio. Revisa checks, permisos de integración Git, rama de producción, filtros de autor, despliegues ignorados, logs de build y caché del navegador. Si faltó el evento, un redeploy de una versión antigua puede repetir el SHA antiguo. Con permiso explícito crea un despliegue desde main o SHA verificado y comprueba Ready, dominio, rutas y recursos publicados.
- Recuperación sin perder trabajo. Identifica el último SHA bueno, preserva cambios locales y abre rama de corrección. Usa git revert del commit concreto. Para un merge revisa padres antes de `git revert -m 1 SHA`. Prueba y abre PR. Un rollback operativo autorizado en Vercel requiere reconciliar después el historial de Git. Evita reset destructivo y push forzado.

## Historial

Hitos de la primera línea de main, verificables con `git log --first-parent --oneline origin/main` y `git diff SHA^1 SHA`. Las motivaciones aquí descritas corresponden al encargo o a informes, no se infieren razones personales de los commits.

|PR y merge|Decisión o resultado|
|---|---|
|#1 b13a570 · #2 3eae4ac|Revisión con Taste, pruebas responsive y paso de paisaje, canvas y relieve a tipografía, GSAP y tablero. La fase verde ácido es histórica.|
|#3 5124954 · #5 288d7b1|Temas azules persistentes, CareerManager en lugar del propio portfolio como caso destacado, logos, monograma y microinteracciones. #4 no figura como merge directo en esta línea.|
|#6 9db6ca4 · #7 4aaf838|Interacciones de perfil. Se sustituyó la radiografía que interfería con lectura por destacados y bloques. Producción quedó anteriormente en #5 hasta desplegar #6 manualmente. Causa exacta del evento ausente sin confirmar.|
|#8 56bddf3 · #9 7835719 · #10 464a852|Bento, símbolos, trayectoria, ritmo editorial y retrato ilustrado. Los destacados pasaron a cursiva azul y se retiró la experiencia presencial ajena al perfil.|
|#11 ca48242 · #12 e9672e3 · #13 e259cc8|Arco, diplomas, AJAX, dos columnas, privacidad, CSP, inclinación, flotación de foto y ficha Parchís.|
|#14 fc7259e · #15 8a9f5b7 · #16 a1a976e|Relato de cuatro etapas, borde, tarjetas conectadas, verbos editoriales y depuración de tecnologías.|
|#17 537f340 · #18 fb45ab5 · #19 ee2c77a|Intro SVG, corrección de alineación de tres paneles y nueva captura de acceso a Parchís.|

## Continuidad

**Comprobación de enlaces del 16 de diciembre de 2026**. Se resolvieron las 78 referencias locales y del índice. De 60 URL externas, Codrops y las dos fichas de tipos de React en npm devolvieron HTTP 403 y Rare UI devolvió 429. Queda por comprobar su acceso manual. Una respuesta HTTP satisfactoria tampoco garantiza permisos de descarga ni entrega de formularios.

**Prioridad operativa**. Confirmar entrega de FormSubmit cuando el propietario autorice la prueba y verificar el SHA público si se solicita una revisión de producción. La CSP ya permite el origen. No consta un fallo activo reproducido en esta revisión documental.

**Siguiente cambio de contenido**. Contrastar la sincronización de CareerManager y el multijugador de Parchís en sus respectivos proyectos antes de actualizar afirmaciones. Son trabajos de esos productos, no tareas de backend del portfolio.

**Deuda técnica a valorar según alcance**. Plantilla de proyecto especializada, strings y listas duplicados, estilos globales con reglas históricas, selectores dependientes del orden y pruebas de navegador externas. Antes de generalizar, verificar el uso de Signal, perfil.jpg y selectores heredados. Faltan evidencias completas de auditoría de lector de pantalla, contraste en todos los estados y regresiones automatizadas versionadas. No se han ejecutado build, instalaciones ni pruebas funcionales durante esta revisión exclusiva de documentación.

**Mantenimiento**. En cada cambio relevante revisa fecha, SHA base, scripts, lockfiles, variables públicas, importaciones, rutas, licencias, comportamiento y evidencias afectadas. Enlaza la fuente y anota qué está verificado, con qué entorno y qué falta. Borra pendientes resueltos, conserva el porqué en el historial y añade una línea al registro. Evita publicar datos de visitantes, rutas personales, credenciales o identificadores privados.

|Fecha|Referencia|Cambio documental|
|---|---|---|
|2026-12-16|ee2c77a|Primera guía de continuidad. Inventario técnico, visual, operativo y de comprobaciones históricas.|
