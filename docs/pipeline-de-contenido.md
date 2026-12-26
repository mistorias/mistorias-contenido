# Pipeline de contenido

Este repositorio no es solo la fuente del sitio: otros clientes (por ejemplo, la
publicación en redes sociales) leen las historias directamente, sin pasar por
mistorias-web. Por eso lo que garantiza que una historia esté bien armada vive
aquí, en la CI de este repositorio, y no en el build del sitio.

Workflow: `.github/workflows/validar-contenido.yml`. Corre en cada PR y en cada
push a `main`, con los pasos en este orden:

| Paso | Comando | Qué valida |
|------|---------|------------|
| Pruebas de los scripts | `npm test` | Que los propios scripts del pipeline funcionan. |
| Estructura de historias | `npm run check:structure` | Que cada historia tiene la sección `## La historia` y no está vacía. |
| Tiempo de lectura | `npm run reading-time -- --check` | Que `readingTimeMinutes` de cada historia coincide con el que se calcula del texto. |

El orden importa: cada paso da por cierto lo que verifica el anterior.

Además de ese job, el workflow tiene otro que corre en paralelo:

| Job | Qué hace |
|-----|----------|
| `workflows` | Audita `.github/workflows/` con zizmor y actionlint. Los workflows son código que corre con permisos sobre el repositorio. |

La revisión de dependencias nuevas (`dependency-review-action`) se agrega cuando el
grafo de dependencias esté activo en este repositorio: sin él, la API de GitHub
responde 403 y el job falla.

## Política SemVer: qué se fusiona solo

El check `politica-semver` (`.github/workflows/evaluar-politica.yml`) decide si un PR del
bot se fusiona solo o espera a una persona. La regla vive una sola vez, en mistorias-web
([ADR 0039](https://github.com/mistorias/mistorias-web/blob/main/docs/adr/0039-politica-semver.md)),
y este repositorio baja su script fijado por SHA y le pasa sus propias rutas:

```mermaid
flowchart TD
    pr["Se abre o cambia un PR"] --> evalua
    resena["Alguien aprueba o descarta una reseña"] --> aviso["Reseña registrada<br/>(sin permisos ni secretos)"]
    aviso --> evalua["Evaluar la política<br/>(corre el workflow de main)"]
    evalua --> bot{"¿Es del bot?"}
    bot -- "no" --> verde["Check en verde"]
    bot -- "sí" --> sola{"¿Es patch y no toca<br/>rutas protegidas?"}
    sola -- "sí" --> verde
    sola -- "no" --> aprobada{"¿La aprobó alguien de la lista,<br/>sobre el último commit?"}
    aprobada -- "sí" --> verde
    aprobada -- "no" --> rojo["Check en rojo:<br/>espera a una persona"]
```

- **Se fusiona solo:** una subida `patch` (una corrección) sin rutas protegidas y con todo en verde.
- **Espera tu aprobación:** una historia nueva o una imagen nueva (`minor`), un cambio que no
  llega a los lectores (`none`), uno mayor (`major`), o cualquiera que toque algo más que
  historias e imágenes: los archivos de la raíz, los que empiezan con punto (`.github/`,
  `.claude/`), `docs/`, `scripts/`, `authors/`, `plantillas/`, los `difusion.json` y todo
  `CLAUDE.md` o `AGENTS.md`. Aprobar la imagen de una historia es esa aprobación.
- **Por ahora, corregir una historia también espera:** la regla fijada cuenta todo `.md` como
  documentación (`none`). Deja de esperar cuando se fije la versión de mistorias-web que
  acepta las rutas que llegan a quien lee.
- **Quién aprueba:** solo quien está en el secreto de repositorio `POLICY_APPROVERS`
  (logins separados por coma), con una cuenta de persona, permiso de escritura y sobre el
  último commit. Es un secreto porque los logs de Actions son públicos; el check enmascara
  esos logins. Sin el secreto, nadie puede aprobar.
- **Sin configurar, todo espera:** sin la variable de repositorio `CONTENT_BOT_LOGIN`
  (`mistorias-contenido-bot[bot]`) no se sabe qué PR es del bot, y todo PR queda en rojo
  hasta que lo apruebe una persona.
- **Más de 30 commits:** un PR del bot así no se lee commit por commit; queda en rojo
  aunque sea `patch` hasta que lo apruebe una persona.
- **Quién firma el check:** el App de la política, no GitHub Actions, y el ruleset de `main` lo
  exige de ese App ([ADR 0042](https://github.com/mistorias/mistorias-web/blob/main/docs/adr/0042-el-check-de-la-politica-lo-firma-un-app-propio.md)).
  Su llave (`POLICY_APP_PRIVATE_KEY`) y su identificador (`POLICY_APP_CLIENT_ID`) viven en el
  environment `politica`, que solo admite la rama `main`. Sin ellos no se publica el check y
  el PR queda bloqueado, nunca aprobado por omisión.
- **Actualizar la regla:** cambiar el SHA del checkout en `evaluar-politica.yml` por un commit
  nuevo de `main` de mistorias-web. Es a mano: Dependabot no lo mueve.

Las excepciones a zizmor, si hicieran falta, irían en `.github/zizmor.yml` con su
motivo. Los checks de frontmatter, auditoría y subida SemVer de este repositorio
se agregan en los siguientes conjuntos de cambios; el diagrama del flujo completo
está en [fabrica.svg](https://github.com/mistorias/mistorias-web/blob/main/docs/fabrica.svg), y
la explicación completa en [fabrica.md](https://github.com/mistorias/mistorias-web/blob/main/docs/fabrica.md).

## Correr los pasos en local

```bash
npm test
npm run check:structure                       # todas las historias
npm run check:structure -- stories/<archivo>.md   # solo esa
npm run reading-time -- --check                   # verifica, no escribe
```

## Cómo corregir un fallo

- **`falta la sección "## La historia"`**: el cuerpo tiene que abrir con ese
  encabezado exacto (dos `#`, un espacio). Otros clientes leen esa sección como
  el texto de la historia.
- **`la sección "## La historia" está vacía`**: la sección existe pero no tiene
  texto antes del siguiente `## `.

- **`readingTimeMinutes es ... y debería ser N`**: el texto de `## La historia`
  cambió y el tiempo declarado quedó viejo, o falta el campo. Corrígelo con
  `npm run reading-time -- stories/<archivo>.md`, o con
  `npm run reading-time -- --changed` para todas las historias que git ve
  modificadas. Se calcula a 200 palabras por minuto, redondeado hacia arriba.

La CI no corrige ni hace commits por su cuenta: los commits de este repositorio
van firmados (ver CLAUDE.md §9).

## Actions fijados por commit

Dependabot (`github-actions` en `.github/dependabot.yml`) propone cada semana la
versión nueva de cada uno. Los actions del workflow se referencian por su SHA completo de commit y no por
una etiqueta como `@v4`: una etiqueta se puede mover a otro código, un SHA no.
Al lado va un comentario con la versión que corresponde, para que se lea.

Para actualizar uno, busca el SHA de la versión nueva (por ejemplo
`git ls-remote --tags https://github.com/actions/checkout 'v4*'`; si la etiqueta
es anotada, usa la línea `^{}`, que es la del commit) y cambia SHA y comentario
juntos.

Las convenciones para escribir o cambiar estos scripts (idioma del código, de los
comentarios y de los mensajes) están en
[convenciones-de-scripts.md](convenciones-de-scripts.md).
