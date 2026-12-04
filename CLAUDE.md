# CLAUDE.md — Creación de contenido editorial en Mistorias

Guía operativa para asistentes que redactan, revisan o publican historias en este
repositorio. El contenido editorial vive aquí; el sitio que lo consume vive en
[mistorias-web](https://github.com/mistorias/mistorias-web); los criterios de marca
viven en [mistorias-esencia-de-marca](https://github.com/mistorias/mistorias-esencia-de-marca).

Todo el trabajo —historias, mensajes de commit, descripciones de PR y comentarios de
revisión— se redacta en **castellano peruano**.

El código de `scripts/` es la excepción: identificadores, archivos y flags en inglés;
comentarios y mensajes al usuario en castellano. Regla completa en
[docs/convenciones-de-scripts.md](docs/convenciones-de-scripts.md).

## 1. Antes de escribir

Clona y lee la esencia de marca. No es opcional ni posterior: es la fuente canónica
de posicionamiento, voz, tono y reglas editoriales, y redactar antes de leerla
produce texto que hay que rehacer.

```bash
GIT_LFS_SKIP_SMUDGE=1 git clone --depth 1 \
  https://github.com/mistorias/mistorias-esencia-de-marca /workspace/mistorias-esencia-de-marca
```

Lee al menos `guia-editorial.md`. Para el pipeline de validación, además
`AGENTS.md` y `agents/`.

## 2. Contrato del frontmatter

El sitio valida cada historia contra `storySchema`
(`src/lib/content/schema.ts` en mistorias-web) y la parsea con el cargador de
contenido que tenga configurado. Cuál es ese cargador es asunto del sitio y puede
cambiar, así que el frontmatter se escribe en la forma más conservadora que
cualquiera de ellos acepta:

```yaml
---
title: "Título de la historia"
summary: "Resumen de una sola línea"
date: "2026-08-07"
author: "paolo-carrasco"
authorship: "escrito-con-ia"
readingTimeMinutes: 4
themes: ["tema-uno", "tema-dos", "tema-tres"]
---
```

| Campo | Regla |
|-------|-------|
| `title` | Obligatorio. **10 a 15 palabras.** Nombra lo que el lector descubre, no un inventario de temas. Sin contar cuántas noticias hay. |
| `summary` | Obligatorio. **Entre 70 y 200 caracteres**, espacios incluidos, una sola línea. Se usa también como gancho en redes sociales: no cuenta el final (ver §5.3). |
| `date` | Obligatorio, formato **`yyyy-mm-dd`**. Se convierte con `z.coerce.date()`; el orden de la portada es por fecha descendente. |
| `author` | Obligatorio. **No es el nombre de la persona: es el slug de una ficha en `authors/`**, sin la extensión (`paolo-carrasco` → `authors/paolo-carrasco.md`). Si la ficha no existe, el build falla. Ver §8. |
| `authorship` | Obligatorio. Exactamente uno de `escrito-por-persona`, `editado-con-ia`, `escrito-con-ia`. Declara qué hizo la inteligencia artificial **en esa historia**, no en general. Ver §8.2. |
| `readingTimeMinutes` | Obligatorio. Entero positivo, **en minutos**. No se escribe a mano: lo calcula `npm run reading-time` y la CI verifica que coincida. Ver [docs/convenciones-del-frontmatter.md](docs/convenciones-del-frontmatter.md). |
| `themes` | **Mínimo 3, máximo 7.** Ver §3. |
| `imageAlt`, `imageCredit`, `imageLicense` | **Opcionales en conjunto**: si la historia tiene carpeta de imagen (`stories/<slug>/principal.jpg`, ver §7), los tres son obligatorios; si no tiene imagen, ninguno debe declararse. El build lo exige así (`story-image-requirements.ts` en mistorias-web) y falla si falta uno de los tres, o si sobra alguno sin imagen. |

Convención de escritura. El cargador de hoy tolera más que esto, pero escribir así
mantiene las historias legibles para cualquier cargador que venga después:

- **Una línea por campo.** Sin valores multilínea, sin listas en bloque (`- item`),
  sin anidamiento.
- Los arreglos se escriben en línea: `["a", "b"]`, separados por comas.

Estas dos sí rompen el build, hoy y con cualquier cargador:

- Si el valor contiene `:`, va **entre comillas**. Sin comillas, el frontmatter no
  parsea y el build falla al sincronizar el contenido.
- **Nada de HTML crudo**, ni en el frontmatter ni en el cuerpo: el sitio rechaza
  cualquier `<...>` y falla el build. Los enlaces markdown `[texto](url)` están bien;
  los autoenlaces `<https://…>` **no**.

## 3. Temas

Entre 3 y 7, en minúsculas, sin tildes, separadas por guiones
(`inteligencia-artificial`, no `Inteligencia Artificial`).

Deben apuntar a **los puntos más importantes de esa historia en particular**: lo que
distingue a esta pieza de las demás. Un tema que sirve para cualquier historia
del sitio no aporta nada al lector que navega.

Por eso hay temas que no se usan nunca, porque ya son parte de la identidad del
sitio, y otras que solo se permiten como excepción cuando son el eje central de la
historia: ver `TEMAS.md`.

La estructura editorial de una historia (secciones, pilares, cómo tratar las
fuentes) vive en `CONTRIBUTING.md`, no aquí.

## 4. Nombres de los personajes

**Un nombre propio se usa una sola vez en todo el sitio.** Cada historia estrena a
sus personajes: la niña, la madre, el docente, el vecino. Repetir un nombre entre
ediciones hace que dos personas distintas parezcan la misma —y el lector que llega
por la portada las lee seguidas—, además de volver genérico lo que debería ser
concreto.

Aplica a todo personaje inventado, tenga apellido o no: protagonistas, familia,
docentes, vecinos. **No aplica** a personas reales que aparecen por su cargo o su
declaración en una noticia (autoridades, dirigentes), ni a lugares e instituciones.

Antes de fijar un nombre, revisa cuáles ya están tomados. El skill
`publicar-historia` (`.claude/skills/publicar-historia/SKILL.md`) trae el comando
listo y acota la revisión a las últimas historias publicadas —no a todo
`stories/`— para no forzar nombres poco naturales cuando el fondo se agota;
cuántas exactamente es un detalle que vive en el skill y puede cambiar ahí sin que
esta guía se desactualice.

Si el nombre repetido está en el título, cambia también el nombre del archivo
(ver §6): el título y la dirección pública van juntos.

## 5. Validación antes de publicar

Tres validaciones distintas, las tres obligatorias.

### 5.1 Contra los agentes de marca

Ejecuta el pipeline de `agents/orquestador-lineamientos-marca.md`, en el orden fijo
que define ese archivo: Jaime → Martha → Javier → Mario. No saltes fases ni las
inviertas. Jaime es el skill `publicar-historia`; Martha, Javier y Mario corren como
subagentes de `.claude/agents/` (`martha-ortografia`, `javier-alineacion`,
`mario-brand-gap`), cada uno con su modelo. El criterio y el umbral de cada rol siguen
viviendo en la esencia de marca: los subagentes los leen de ahí, no los copian.

Los umbrales de cada fase (cuántos errores tolera Martha, qué puntaje mínimo piden
Javier y Mario) están en `agents/martha-ortografia-castellano-peru.md`,
`agents/javier-alineacion-marca.md` y `agents/mario-buenas-practicas-marca.md` —
léelos ahí, no los copies aquí: son criterio editorial del equipo y pueden cambiar
sin que este archivo se entere.

Si una fase no pasa su umbral, no sigas: vuelve a Jaime con el feedback acumulado,
hasta **3 reescrituras**; si a la tercera no pasa, la decisión es del equipo. El
pipeline corre **antes** del resumen (§5.3): cambiar el cuerpo después vence la
auditoría del resumen.

### 5.2 Contra el esquema y el build

Desde un checkout de mistorias-web con el submódulo apuntando al contenido:

```bash
pnpm install --frozen-lockfile
pnpm test    # el cargador y el esquema
pnpm build   # confirma que la historia genera su página
```

Verifica en la salida del build que aparece `/historias/<slug>/index.html`. Un
frontmatter inválido o HTML crudo hacen fallar el build, no lo degradan en silencio.

### 5.3 Del resumen: fiel al cuerpo y capaz de invitar a leerlo

Ni el esquema ni el build miran si el `summary` es **cierto**: solo miran que exista,
que sea texto y que no traiga HTML. Un resumen que cuenta una historia distinta a la
del cuerpo pasa las dos validaciones anteriores y se publica igual.

El resumen dice **de qué trata la historia**, no cómo está contada. En particular,
deja fuera el canal por el que el personaje se entera de las noticias (la radio de
la combi, el profesor en el aula): es recurso narrativo del cuerpo, rara vez es el
tema, y al comprimirlo a 200 caracteres colapsa varias escenas en un canal único que el
texto no sostiene — que es exactamente cómo se rompió la historia de Lucía.
Por la misma razón deja fuera las noticias: habla de la historia del personaje, no de
los casos reales ni de las cifras de `## Noticias principales`. Ponerlos en la misma
línea que la ficción tiende a igualar gravedades distintas; conectarlos es trabajo
del cuerpo.

Y tiene que dar ganas de leer la historia. Es la única línea que ve quien llega a la
portada, y es también el texto que se publica en redes sociales para llevar a la
historia: un resumen que solo enumera los temas es cierto y no cumple su función.
Por eso **no cuenta el final**: plantea la situación y la tensión, y deja el
desenlace —qué decide el personaje, cómo se resuelve— para quien entra a leer. La
curiosidad se genera con lo que la historia sí tiene —**nada de clickbait**: lo que
el resumen insinúa, el cuerpo lo entrega.

Por eso el resumen tiene su propio circuito, con dos subagentes:

- **`generador-resumen`** (`.claude/agents/generador-resumen.md`) lo redacta a partir
  del cuerpo ya terminado y devuelve el texto. No escribe el archivo.
- **`verificador-resumen`** (`.claude/agents/verificador-resumen.md`) mide ese texto
  contra el cuerpo y devuelve un JSON con dos puntajes de 0 a 100:
  `evaluacion_sintesis` (qué tan fielmente sintetiza el contenido; una afirmación no
  soportada lo topa en 60) y `evaluacion_enganche` (curiosidad, concreción, promesa
  que el cuerpo cumple sin revelar el final, voz de marca). **No aprueba ni rechaza:
  solo mide.**

Los umbrales —`evaluacion_sintesis` ≥ **80** y `evaluacion_enganche` ≥ **90**— y el
lazo entre ambos agentes viven en el skill `publicar-historia`: si un puntaje queda
corto, el resumen se vuelve a generar con las observaciones de la evaluación, hasta
cinco vueltas. Si a la quinta no pasa, el problema suele estar en el cuerpo y la
decisión es del equipo.

El hook `Stop` `.claude/scripts/verificar-resumen.sh` cierra el lazo: revisa los
caracteres y el formato del resumen, y exige que exista una auditoría vigente para el
contenido actual del archivo. La auditoría se registra con el hash del archivo, así
que **tocar el resumen o el cuerpo la vence** y hay que repetirla.

## 6. Castellano peruano: puntos donde se cae

Las noticias fuente suelen ser de otros países y arrastran léxico que en Perú no se
usa. Revisa siempre:

| No | Sí |
|----|----|
| pupitre, banco (de aula) | **carpeta** |
| paritaria | **acuerdo salarial** — o el término, con su significado entre paréntesis |
| voseo en imperativos (*propone*, *usá*, *tené*) | **propón, usa, ten** |
| terremoto | **sismo** |

Cuando un término técnico o extranjero sea necesario, explícalo en 3-4 palabras entre
paréntesis la primera vez. Lo mismo con palabras que nombran objetos poco familiares
(*"aulas tipo 'domo'"*): entrecomíllalas la primera vez que aparecen.

## 7. Nombre de archivo y dirección pública

El nombre del archivo **es** la dirección de la historia:
`stories/2026-08-07-como-se-mueve-la-educacion.md` → `/historias/2026-08-07-como-se-mueve-la-educacion/`.

- La carpeta del repositorio se llama `stories/`, pero la sección pública es
  `historias/`: el sitio arma la ruta con `rutaHistoria` (`src/lib/rutas.ts` en
  mistorias-web) y el nombre de la sección no sale del nombre de la carpeta.
- Prefijo de fecha `yyyy-mm-dd` para evitar colisiones entre ediciones.
- El resto del nombre debe acompañar al título; si el título cambia, el archivo cambia.
- **Fija el nombre antes del primer push.** Renombrar después cuesta dos commits
  (la API de GitHub no mueve archivos) y deja los comentarios de revisión
  apuntando a una ruta que ya no existe.
- **Imagen de la historia (opcional).** Si una historia tiene imagen, va en
  `stories/<slug>/principal.jpg` —una carpeta con el mismo nombre exacto del
  archivo `.md`, y ese único nombre de archivo dentro—. No hay otra ubicación
  ni otro nombre válidos: el build de mistorias-web los rechaza (ver §2 para
  las tres claves de frontmatter que acompañan a la imagen, y el
  [ADR 0005](https://github.com/mistorias/mistorias-web/blob/main/docs/adr/0005-imagenes-en-historias.md)
  de mistorias-web para el porqué).
- **Registro de difusión.** En la misma carpeta vivirá
  `stories/<slug>/difusion.json`, el registro de lo difundido en redes. Lo
  escribe solo el bot de mistorias-redes-sociales, por PR; al redactar una
  historia no se crea ni se edita. Detalle y esquema en
  [docs/registro-de-difusion.md](docs/registro-de-difusion.md).
- **La imagen tiene que ser un JPEG real**, no un PNG con la extensión cambiada: el
  build lo detecta por el contenido y falla. Las ilustraciones suelen llegar en PNG;
  conviértelas con el script del repositorio, que no necesita mistorias-web:

  ```bash
  npm install   # si node_modules/ no existe
  npm run prepare-image -- <imagen-de-origen> [<slug>]
  ```

  Deja `stories/<slug>/principal.jpg` dentro de los límites del sitio (5 MB, 4000 px
  por lado). Detalles en el README. Antes de hacer commit de una imagen, confirma el
  formato con `file stories/<slug>/principal.jpg`: tiene que decir `JPEG image data`.

## 8. Fichas de autoría

Cada historia la firma una persona, no la publicación: quien lee tiene que poder
llegar a alguien que responde por lo que acaba de leer. Ese alguien vive en
`authors/`.

### 8.1 La ficha

`authors/<slug>.md`, y ese slug **es** la dirección pública:
`authors/paolo-carrasco.md` → `/autores/paolo-carrasco/`.

```yaml
---
name: "Paolo Carrasco"
bio: "Una línea, máximo 30 palabras: se muestra al pie de cada historia que firma."
link: "https://www.instagram.com/paolocarrasco"
linkLabel: "Instagram"
---
```

| Campo | Regla |
|-------|-------|
| `name` | Obligatorio. El nombre con el que firma. |
| `bio` | Obligatorio. **Máximo 30 palabras**, una sola línea. Es lo que ve quien termina de leer una historia. |
| `link`, `linkLabel` | **Opcionales en conjunto**: o van los dos o no va ninguno. El build falla si va uno solo. |

El cuerpo del archivo es la biografía larga, en Markdown y con las mismas reglas
que una historia (nada de HTML crudo). Dice por qué a esa persona le importa el
tema y algo de ella, y deja claro que Mistorias es un proyecto personal sin
relación con ningún empleador.

**Qué no se pide, nunca**: correo personal, empleador, cargo, dirección, foto por
defecto. El repositorio es público y su historial es permanente: una ficha se
puede quitar del sitio, no del historial de Git. Por eso se pide poco y el enlace
de verificación apunta a un perfil que la propia persona ya controla y puede
borrar por su cuenta. Los criterios editoriales completos —qué se le dice a quien
colabora y por qué— están en `autoria.md` de la esencia de marca.

### 8.2 Las tres etiquetas de `authorship`

| Valor | Cuándo |
|-------|--------|
| `escrito-por-persona` | La IA no tocó el texto. |
| `editado-con-ia` | La persona escribió el cuerpo; la IA corrigió, conectó ideas o sugirió. |
| `escrito-con-ia` | La IA propuso el tema y redactó; la persona dirigió, ajustó y verificó. |

Va por historia y no en la ficha del autor, porque el reparto cambia entre una
historia y otra. Quien firma sigue siendo la persona: una IA no responde por un
dato mal citado.

## 9. Flujo de git y PR

Reglas completas en `agents/desarrollo-commits-prs.md` de la esencia de marca. Lo
esencial:

- **Commits**: Conventional Commits, en castellano, describiendo **en qué estado
  queda el proyecto** tras el cambio, no lo que hizo la persona. Atómicos. Máximo
  cinco por PR; si hay más, sugiere squash.
- **PR**: título y descripción en castellano; resumen de dos líneas que cubra todo lo
  relevante; sin inventario de archivos por defecto. Si la revisión hace que el
  alcance cambie —se agregan, quitan o renombran archivos—, actualiza título y
  descripción en el mismo momento: no quedan sincronizados solos.
- **Firma GPG**: no se desactiva. Si el entorno tiene `commit.gpgsign=true` sin llave
  disponible, `git commit` falla — y empujar por la API de GitHub **no** resuelve la
  firma: esos commits quedan **sin firmar** y atribuidos a la identidad dueña del
  token, no a quien redactó. Verifícalo con `git log --format='%h %G? %an'` en lugar
  de asumirlo. Si el equipo necesita firma real, los commits se rehacen localmente
  con una llave del equipo.

Verifica siempre que lo empujado es lo que validaste:

```bash
git show FETCH_HEAD:stories/<archivo>.md | md5sum
md5sum stories/<archivo>.md
```

## 10. Trampas del entorno

- **El submódulo llega vacío.** En una sesión fresca de mistorias-web,
  `content/mistorias-contenido/` existe pero está sin inicializar. Escribir ahí no
  commitea nada: git lo trata como gitlink. Para publicar hay que adjuntar este
  repositorio con permiso de escritura y trabajar sobre su propio checkout.
- **Verificación de fuentes.** Basta con abrir cada enlace de `## Noticias principales`
  y confirmar que carga y que lo que dice la historia es coherente con la noticia.
  En el PR **no se escribe** que las fuentes no se pudieron verificar, salvo que el
  equipo lo pida. Si un enlace no carga (el proxy puede bloquear el dominio) o la
  noticia no sostiene lo que dice la historia, se le avisa a quien publica en la
  conversación, no en el PR: lista cada enlace que no se pudo revisar con su URL
  completa, uno por línea, para que pueda abrirlo desde su dispositivo y revisarlo a
  mano. Nunca presentes como comprobado un dato que solo copiaste.
- **No hay canal para que el lector responda.** El sitio todavía no tiene redes
  sociales activas ni formularios, así que ninguna historia debe pedirle al lector
  o lectora una interacción (comentar, contarnos qué eligió, escribirnos, etc.).
  Los cierres invitan a actuar en su propia vida —la lista "Elige una y hazla esta
  semana"—, no a responderle a Mistorias. Revisa esta regla cuando existan esos
  canales.

## 11. Antes de dar por terminada una historia

Checklist técnico. El checklist editorial (guía leída, pilares, fuentes, temas
elegidos) está en `CONTRIBUTING.md`.

- [ ] Ningún nombre de personaje se repite con historias ya publicadas (§4).
- [ ] Pipeline Jaime → Martha → Javier → Mario, en orden, con los umbrales de
      `agents/martha-*.md`, `agents/javier-*.md` y `agents/mario-*.md`, antes de
      generar el resumen (§5.1).
- [ ] Título de 10 a 15 palabras; resumen de 70 a 200 caracteres; fecha `yyyy-mm-dd`.
- [ ] Nombre de archivo coherente con el título, fijado antes del primer push.
- [ ] `author` apunta a una ficha que existe en `authors/`, y `authorship` declara
      lo que de verdad pasó en esta historia (§8).
- [ ] `readingTimeMinutes` calculado con `npm run reading-time` sobre el cuerpo final
      y antes de registrar el resumen; el pipeline pasa (ver
      [docs/pipeline-de-contenido.md](docs/pipeline-de-contenido.md)).
- [ ] El resumen se generó desde el cuerpo ya terminado, dice de qué trata la
      historia y no por qué canal se entera el personaje, no cuenta el final, e
      invita a leerla sin prometer nada que el cuerpo no entregue; `verificador-resumen` le dio
      `evaluacion_sintesis` ≥ 80 y `evaluacion_enganche` ≥ 90, con la auditoría
      registrada (§5.3).
- [ ] `pnpm test` y `pnpm build` pasan; la ruta de la historia aparece en el build.
- [ ] Fuentes enlazadas, identificadas por lo que son, con sus límites y posibles
      sesgos explicitados.
- [ ] Si quedaron comentarios de revisión abiertos, están resueltos o dichos uno por uno.
- [ ] El contenido del blob remoto coincide con el que validé.
