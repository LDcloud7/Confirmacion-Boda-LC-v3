# 💍 Confirmación de Boda

Sitio web de invitación y confirmación de asistencia para una boda. Los invitados entran desde el celular o la computadora, ven la invitación, completan un formulario y reciben por mail toda la información del evento. Los novios ven las respuestas en una tabla de Notion, sin tocar código.

---

## Índice

1. [Qué hace el sistema (en palabras simples)](#1-qué-hace-el-sistema-en-palabras-simples)
2. [Recorrido del invitado](#2-recorrido-del-invitado)
3. [Qué ven los novios](#3-qué-ven-los-novios)
4. [Parte técnica](#4-parte-técnica)
5. [Instalación y puesta en marcha](#5-instalación-y-puesta-en-marcha)
6. [Cómo personalizar el sitio](#6-cómo-personalizar-el-sitio)
7. [Despliegue](#7-despliegue)
8. [Limitaciones conocidas y mejoras sugeridas](#8-limitaciones-conocidas-y-mejoras-sugeridas)

---

## 1. Qué hace el sistema (en palabras simples)

El proyecto tiene **dos pantallas** y un pequeño "motor" detrás:

| Pieza | Para qué sirve |
|---|---|
| **Invitación** (página de inicio) | Una invitación digital con scroll por pantallas: anuncio de la boda, fechas y horarios, textos o citas, botón para confirmar y datos de la cuenta bancaria para quienes quieran colaborar. |
| **Formulario de confirmación** | El invitado dice si asiste o no, si viene con acompañante, sus restricciones alimentarias y deja un mensaje para los novios. Incluye una cuenta regresiva hacia la fecha límite. |
| **Motor (servidor)** | Recibe la respuesta, verifica que ese mail no haya confirmado antes, la guarda en Notion y le manda al invitado un mail con los detalles del evento. |

**Reglas importantes del sistema:**

- Cada invitado puede confirmar **una sola vez por email**. Si intenta de nuevo, se le avisa que ya confirmó.
- Si el invitado responde que **no asiste**, el formulario esconde las preguntas de comida, acompañante y mensaje.
- Si responde que **sí viene con acompañante**, aparece una sección para el nombre del acompañante (obligatorio) y sus restricciones alimentarias.
- Si la respuesta se guarda bien pero el **mail falla**, la confirmación **no se pierde**: el invitado ve un aviso amarillo indicando que se registró pero no se pudo enviar el correo.

---

## 2. Recorrido del invitado

```
  Invitación (/)                    Formulario (/confirmacion)
 ┌──────────────┐   botón          ┌───────────────────────────┐
 │ ¡NOS CASAMOS!│  "Confirmar"     │ Cuenta regresiva          │
 │ Fechas       │ ───────────────► │ Nombre, email             │
 │ Textos/citas │                  │ ¿Asistirás? Sí / No       │
 │ Confirmar    │                  │ Comida, acompañante, msj  │
 │ Datos banco  │                  └─────────────┬─────────────┘
 └──────────────┘                                │ Confirmar
                                                 ▼
                              ┌──────────────────────────────────┐
                              │ Servidor: valida → busca el mail │
                              │ en Notion → guarda → manda email │
                              └─────────────┬────────────────────┘
                                            ▼
                         "¡Gracias por confirmar! Te enviamos la
                          información del evento a tu correo."
```

1. **Inicio**: el invitado recorre 4 pantallas completas (con efecto "snap" al hacer scroll): saludo, fechas y horarios del evento (por ejemplo, ceremonia civil y fiesta), invitación a confirmar con un botón, y datos bancarios opcionales.
2. **Formulario**: completa sus datos y envía.
3. **Resultado**: ve un mensaje de agradecimiento y, además, le llega un **email** con lugares, fechas, horarios y botones "Ver ubicación" (Google Maps) para el civil y la ceremonia.

---

## 3. Qué ven los novios

Todas las respuestas llegan a **una base de datos de Notion**, una fila por invitado, con estas columnas:

| Columna en Notion | Tipo | Contenido |
|---|---|---|
| `Nombre` | Título | Nombre completo del invitado |
| `Email` | Email | Correo (también se usa para evitar duplicados) |
| `Confirmo asistencia` | Casilla | ✅ asiste / ⬜ no asiste |
| `Restriccion alimenticia` | Texto | Restricciones del invitado (`-` si no indicó) |
| `Con acompañante` | Casilla | Si viene acompañado |
| `Nombre acompañante` | Texto | Nombre del acompañante (`-` si no aplica) |
| `Rest alimenticia acompañante` | Texto | Restricciones del acompañante |
| `Mensaje para los novios` | Texto | Mensaje libre (hasta 500 caracteres) |

> ⚠️ Los nombres de las columnas deben ser **exactamente** estos (incluyendo mayúsculas y acentos), porque el código los usa tal cual.

Desde Notion se puede filtrar, contar asistentes, exportar a CSV, armar vistas por restricción alimentaria, etc.

---

## 4. Parte técnica

### 4.1 Stack

| Capa | Tecnología |
|---|---|
| Framework | **Next.js 15** (App Router) + **React 19** |
| Lenguaje | **TypeScript** |
| API | **tRPC 11** (tipado de punta a punta) + **SuperJSON** |
| Validación | **Zod** (servidor) y **React Hook Form** (cliente) |
| Estilos | **Tailwind CSS 4** + fuentes propias (`Brown Sugar`, `Corsiva`, `Sunday`) |
| "Base de datos" | **Notion API** (`@notionhq/client` v5, API de *data sources*) |
| Emails | **Resend** (`resend`) con plantilla HTML propia |
| Cuenta regresiva | `react-countdown` |
| Variables de entorno | `@t3-oss/env-nextjs` (validadas con Zod al arrancar) |
| Base del proyecto | [T3 Stack](https://create.t3.gg/) (`create-t3-app`) |

### 4.2 Estructura de carpetas

```
.
├── public/
│   ├── images/            # header.png (cenefa superior/inferior), background.webp
│   └── font/              # brown-sugar.woff, corsiva.woff, sunday.woff
├── src/
│   ├── app/
│   │   ├── layout.tsx             # Layout raíz: fondo, Header, Footer, provider de tRPC
│   │   ├── page.tsx               # Invitación (página de inicio)
│   │   ├── confirmacion/page.tsx  # Formulario de confirmación
│   │   ├── _components/
│   │   │   ├── Header.tsx / Footer.tsx   # Cenefas decorativas fijas
│   │   │   └── WeddingCountdown.tsx      # Cuenta regresiva
│   │   └── api/trpc/[trpc]/route.ts      # Endpoint HTTP de tRPC (GET y POST)
│   ├── server/api/
│   │   ├── trpc.ts                # Inicialización de tRPC (contexto, SuperJSON, middleware de tiempos)
│   │   ├── root.ts                # Router raíz → expone `wedding`
│   │   └── routers/confirmation.ts  # ⭐ Lógica de negocio: procedimiento `confirmar`
│   ├── lib/
│   │   ├── notion.ts              # Cliente de Notion
│   │   ├── resend.ts              # Cliente de Resend + funciones de envío
│   │   ├── emails/weddingInfoEmail.ts  # Plantilla del email (HTML y texto plano)
│   │   └── weddingConfig.json     # Datos básicos (nombre de novios, fecha, lugar)
│   ├── trpc/                      # Cliente tRPC (react.tsx, server.ts, query-client.ts)
│   ├── styles/globals.css         # Tailwind, fuentes, variables de color y altura del header
│   └── env.js                     # Esquema y validación de variables de entorno
├── .env.example
├── next.config.js
└── package.json
```

El alias `@boda-lc/*` apunta a `./src/*` (configurado en `tsconfig.json`). Es solo un nombre interno: si se renombra, hay que actualizarlo en `tsconfig.json` y en los imports.

### 4.3 Flujo de datos de una confirmación

```
Navegador                         Servidor (Next.js)                    Servicios externos
─────────                         ──────────────────                    ──────────────────
Formulario (react-hook-form)
   │  api.wedding.confirmar.useMutation()
   ▼
POST /api/trpc/wedding.confirmar ─► route.ts ─► appRouter.wedding.confirmar
                                                   │
                                                   ├─ 1. Valida input con Zod
                                                   ├─ 2. notion.dataSources.query(filtro Email = X) ──► Notion
                                                   │      └─ si hay resultados → error "Ya has confirmado…"
                                                   ├─ 3. notion.pages.create(...)  ──────────────────► Notion
                                                   ├─ 4. sendWeddingInfoEmail(...) ──────────────────► Resend
                                                   │      └─ si falla: se registra, NO bloquea
                                                   └─ 5. Devuelve { page, email: { ok, error? } }
   ◄──────────────────────────────────────────────────────────┘
Muestra agradecimiento (+ aviso si el mail falló)
```

### 4.4 API

Un único router (`wedding`) con un único procedimiento público:

**`wedding.confirmar`** (mutation)

| Campo | Tipo | Obligatorio | Validación |
|---|---|---|---|
| `nombre` | `string` | Sí | mínimo 1 carácter |
| `email` | `string` | Sí | formato de email (con `trim`) |
| `asistira` | `boolean` | Sí | — |
| `tieneAcompanante` | `boolean` | Sí | — |
| `nombreAcompanante` | `string` | No | — |
| `restriccionesAlimenticias` | `string` | No | — |
| `restriccionesAcompanante` | `string` | No | — |
| `mensaje` | `string` | No | — |

**Respuesta:** `{ page, email: { ok: boolean, error?: string } }`

**Errores:** si el email ya existe en Notion o falla algún paso crítico, se responde con un error cuyo mensaje se muestra al invitado en un recuadro rojo.

> Nota: el nombre de las props de la API usa español sin ñ/acentos (`tieneAcompanante`) a propósito, para evitar problemas de codificación.

### 4.5 Integración con Notion

- Se usa la API nueva de **data sources** de `@notionhq/client` v5 (`notion.dataSources.query` y `notion.pages.create` con `parent: { type: "data_source_id" }`).
- **Control de duplicados:** antes de crear la fila, consulta la base filtrando por la propiedad `Email` (`equals`). Si hay al menos un resultado, rechaza la solicitud.
- Los campos de texto vacíos se guardan como `-` cuando el valor es `undefined`.

### 4.6 Integración con Resend (emails)

- Remitente: `RESEND_FROM` o, por defecto, `Novios <onboarding@resend.dev>`.
- Asunto: *"Información de la boda - [nombres de los novios]"*.
- Se envía una versión **HTML** (maquetada con tablas y estilos en línea para compatibilidad con Gmail, Outlook y Apple Mail, con soporte básico de modo oscuro) y una versión en **texto plano**.
- El contenido incluye saludo personalizado con el nombre, datos de cada instancia del evento, por ejemplo **Civil** y **Ceremonia** (lugar, fecha, hora) y un botón "Ver ubicación" a Google Maps para cada uno.
- El envío está aislado en un `try/catch`: **un fallo del mail no deshace la confirmación**.

### 4.7 Interfaz

- **Página de inicio:** 4 secciones de alto completo con `scroll-snap`. La altura del header se maneja con la variable CSS `--header-h` (8rem / 9rem / 10rem según el ancho de pantalla).
- **Formulario:** campos condicionales con `watch()` de React Hook Form; botón deshabilitado y texto "Enviando confirmación..." mientras la petición está en curso; mensaje máximo de 500 caracteres.
- **Diseño:** cenefa decorativa fija arriba y abajo (`header.png`), fondo `background.webp`, tipografías manuscritas propias y paleta rosa/dorado definida en `globals.css`.

### 4.8 Variables de entorno

Definidas y validadas en `src/env.js`. El proyecto **no arranca** si faltan las obligatorias.

| Variable | Obligatoria | Descripción |
|---|---|---|
| `NOTION_TOKEN` | Sí | Token de la integración de Notion |
| `NOTION_DATABASE_ID` | Sí | ID de la base de datos (requerida por el esquema, aunque la lógica usa el data source) |
| `NOTION_DATASOURCE_ID` | Sí | ID del *data source* donde se guardan las confirmaciones |
| `NOTION_URL_API` | No | URL de la API de Notion (opcional, hoy sin uso) |
| `RESEND_API_KEY` | Sí | API key de Resend |
| `RESEND_FROM` | No | Remitente. Ej: `Novios <hola@tudominio.com>` |

---

## 5. Instalación y puesta en marcha

**Requisitos:** Node.js 20 o superior (Next 15 / React 19) y npm.

### 5.1 Preparar Notion

1. Crear una base de datos con las columnas de la [tabla de la sección 3](#3-qué-ven-los-novios), con los tipos indicados.
2. Crear una **integración** en <https://www.notion.so/my-integrations> y copiar su token (`NOTION_TOKEN`).
3. **Compartir la base de datos con la integración** (menú `···` → *Conexiones*). Sin este paso Notion devuelve error de permisos.
4. Obtener el ID de la base de datos y del data source (`NOTION_DATABASE_ID`, `NOTION_DATASOURCE_ID`).

### 5.2 Preparar Resend

1. Crear cuenta en <https://resend.com> y generar una API key (`RESEND_API_KEY`).
2. Para pruebas se puede usar el remitente por defecto `onboarding@resend.dev`, **pero Resend solo permite enviar a la dirección de tu propia cuenta**. Para escribirles a los invitados hay que **verificar un dominio** y configurar `RESEND_FROM`.

### 5.3 Levantar el proyecto

```bash
# 1. Instalar dependencias
npm install

# 2. Crear el archivo de entorno
cp .env.example .env
# y completar:
# NOTION_TOKEN=...
# NOTION_DATABASE_ID=...
# NOTION_DATASOURCE_ID=...
# RESEND_API_KEY=...
# RESEND_FROM="Novios <hola@tudominio.com>"   (opcional)

# 3. Modo desarrollo
npm run dev        # http://localhost:3000
```

### 5.4 Scripts disponibles

| Comando | Qué hace |
|---|---|
| `npm run dev` | Servidor de desarrollo (Turbopack) |
| `npm run build` | Compila para producción |
| `npm run start` | Sirve la build de producción |
| `npm run preview` | Build + start |
| `npm run check` | Lint + chequeo de tipos |
| `npm run lint` / `lint:fix` | ESLint |
| `npm run typecheck` | `tsc --noEmit` |
| `npm run format:check` / `format:write` | Prettier |

---

## 6. Cómo personalizar el sitio

Hoy los datos del evento están repartidos en varios archivos. Para cambiar algo, hay que editar **todos** los lugares que lo mencionan:

| Qué cambiar | Dónde |
|---|---|
| Textos, fechas y horarios de la invitación | `src/app/page.tsx` |
| Datos bancarios | `src/app/page.tsx` (última sección) |
| Nombre de los novios en el formulario | `src/lib/weddingConfig.json` (`novios`) |
| **Fecha límite de confirmación** | `src/app/_components/WeddingCountdown.tsx` (`weddingDate`) |
| Lugares, horarios y links de mapas del **email** | `src/lib/emails/weddingInfoEmail.ts` (valores por defecto en las opciones) |
| Asunto y remitente del email | `src/lib/resend.ts` |
| Colores del email | `primaryColor` / `accentColor` en `weddingInfoEmail.ts` |
| Colores y fuentes del sitio | `src/styles/globals.css` |
| Imágenes de fondo y cenefa | `public/images/` |
| Campos del formulario | `confirmacion/page.tsx` **y** el esquema Zod en `routers/confirmation.ts` **y** las propiedades en Notion |

---

## 7. Despliegue

El proyecto está listo para **Vercel** (el cliente tRPC ya contempla `VERCEL_URL`):

1. Subir el repositorio a GitHub e importarlo en Vercel.
2. Cargar las variables de entorno de la sección 4.8 en *Project Settings → Environment Variables*.
3. Deploy.

También funciona en cualquier hosting que soporte Next.js (Netlify, Docker, etc.). Para builds sin variables (p. ej. en Docker) existe `SKIP_ENV_VALIDATION=1`.

---

## 8. Limitaciones conocidas y mejoras sugeridas

Cosas que encontré al revisar el código y que conviene tener presentes:

**Comportamiento actual**

- **La fecha límite no bloquea nada.** La cuenta regresiva usa una fecha escrita a mano en el código y, al terminar, muestra "¡La boda ha comenzado!" (aunque en realidad es la fecha límite de confirmación), pero el formulario **sigue aceptando respuestas**. Si se quiere un cierre real, hay que validarlo también en el servidor.
- **Una confirmación por email, sin edición.** Si alguien se equivoca, no puede corregir su respuesta desde el sitio; hay que editarla a mano en Notion (el email invita a "responder al correo", pero el remitente por defecto no recibe respuestas).
- **Sin protección anti-spam.** El endpoint es público y no tiene captcha ni límite de peticiones.
- **El límite de 500 caracteres del mensaje** solo se controla en el navegador, no en el servidor.
- **Los errores se reenvían como `BAD_REQUEST`.** Incluso el aviso de "ya confirmaste" (originalmente `CONFLICT`) sale con ese código, por el `catch` general del router. El mensaje que ve el invitado sí es el correcto.

**Código sobrante o inconsistente**

- En `confirmacion/page.tsx` hay una constante `EVENT` con datos de ejemplo que **no se usa**.
- El campo `telefono` existe en el tipo del formulario pero no se muestra ni se envía.
- `NOTION_DATABASE_ID` es obligatorio en `env.js` pero la lógica solo usa `NOTION_DATASOURCE_ID`; `NOTION_URL_API` tampoco se usa.
- Un comentario en `env.js` menciona `NOTION_EMAIL_PROPERTY_NAME`, pero esa variable no está implementada: la columna `Email` está fija en el código.
- `weddingConfig.json` solo se usa para el nombre de los novios; fecha, hora y lugar están duplicados en otros archivos, por lo que es fácil que queden inconsistentes entre sí al personalizar.
- `.env.example` está vacío: no lista las variables reales.
- El `<html>` tiene `lang="en"` aunque el sitio está en español.

**Ideas de mejora**

- Centralizar **todos** los datos del evento (fechas, lugares, mapas, límite) en `weddingConfig.json` y que invitación, formulario y email lean de ahí.
- Cierre automático de confirmaciones después de la fecha límite.
- Permitir modificar una confirmación mediante un enlace único enviado por mail.
- Captcha o *rate limiting* en `wedding.confirmar`.
- Completar `.env.example` con las variables necesarias.

---

## Créditos

Proyecto base generado con [create-t3-app](https://create.t3.gg/).
