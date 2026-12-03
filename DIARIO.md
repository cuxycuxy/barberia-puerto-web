# DIARIO — barberia-puerto-web

## 27/10/2026 — Favicon con el logo real, título corto, y fallo de seguridad: .git expuesto en producción

A petición de Oscar: logo de la barbería (emblema tijeras/navaja + corona de laurel, dorado
sobre negro) como icono de la pestaña, en vez del emoji 💈 genérico. La foto original tenía
fondo negro sólido (no transparente) — procesado con Python/Pillow (`max(R,G,B)` como canal
alfa: el negro se vuelve transparente, el dorado se queda opaco) para que se vea limpio sobre
cualquier fondo de pestaña. Guardado en `assets/favicon.png` (icono) y `assets/logo-completo.png`
(con el nombre y "Raúl Giménez" debajo, para uso futuro) — el segundo fue pedido explícitamente
por Oscar "por si lo necesitamos en el futuro", no se usa todavía en la web. También acortado el
`<title>` de "La Barberia del Puerto — Raúl Giménez · Burriana" a solo **"Barbería del Puerto"**
(Oscar: no hace falta su nombre ni la ciudad en la pestaña).

**Hallazgo al desplegar — fallo de seguridad real, no causado hoy:** `wrangler.jsonc` tiene
`"assets": { "directory": "." }` (sirve la raíz entera del proyecto como web pública), y sin un
`.assetsignore`, Cloudflare Workers subía también `.git/` y `.wrangler/` como archivos públicos.
Confirmado con `curl` que `labarberiadelpuerto.cuxy.app/.git/config` devolvía 200 con el contenido
real del archivo — cualquiera podía reconstruir el historial completo de git del repo desde la
web en producción. Ya estaba así desde el primer despliegue (no es un fallo introducido hoy).

**Arreglado**: creado `.assetsignore` (mismo formato que `.gitignore`) excluyendo `.git`,
`.wrangler`, `node_modules` y `DIARIO.md`; añadido `.wrangler/` también al `.gitignore` del repo
(no debería haber estado sin ignorar). Verificado tras el redeploy: `.git/config` → 404, tanto en
`labarberiadelpuerto.cuxy.app` como en `barberiadelpuerto.es` (el dominio propio de Raúl, que
apunta al mismo Worker). El mismo problema se encontró y arregló a la vez en `peluqueria-mary-web`
(mismo patrón de `wrangler.jsonc`) — ver su propio `DIARIO.md`. Comprobados también
`cuxy-website` (Cloudflare Pages, no afectado) y `estetica-rebeccah-web`/`pimpam-web` (sirven
desde `./dist`, tampoco afectados) — el patrón vulnerable era específico de los proyectos con
`"directory": "."`.

**Nota**: el repo de GitHub (`cuxycuxy/barberia-puerto-web`) es **público** — el historial de git
sigue siendo accesible ahí igualmente, esto solo arregla la exposición vía la web en producción,
no el repo en sí. Comprobado el historial completo (`git log --all --diff-filter=A --name-only`)
buscando nombres de archivo tipo `.env`/`credential`/`service_account`/`token`/`secret`/`key`: no
hay ninguno — es un sitio estático simple, nunca ha tenido backend ni credenciales. Riesgo real
descartado, pero queda anotado por si en el futuro se añade algo sensible a este repo.

## 26/08/2026 — Redirect www → apex

Tras migrar a `barberiadelpuerto.es` (21/07), se había creado el registro DNS de `www` pero sin destino real: `www.barberiadelpuerto.es` daba error 522 (Cloudflare sin origen que responder). Quedó a medias porque esa sesión no se documentó.

**Fix**: Page Rule en Cloudflare (`barberiadelpuerto.es` → Rules → Page Rules) — `www.barberiadelpuerto.es/*` → Forwarding URL 301 → `https://barberiadelpuerto.es/$1`. 1 de 3 Page Rules usadas.

Verificado: `www.barberiadelpuerto.es` (http y https) → 301 → `https://barberiadelpuerto.es/` → 200.

---

## 20/07/2026 — Dominio propio para Raúl: precio acordado, pendiente de compra y migración

**Contexto**: la web vive en `labarberiadelpuerto.cuxy.app` (subdominio de Cuxy). Oscar le ofrece a Raúl la opción de tener su propio dominio (`barberiadelpuerto.es`, ~16€/año) para que, si la relación con Cuxy termina en algún momento, él conserve el dominio de su web y de su app.

**Precio acordado** (aplica también como plantilla para futuros clientes de CitaBot/MenuWeb en el mismo caso):
- **50€ pago único** por la gestión inicial: registrar el dominio y configurarlo (DNS, apuntar la web y lo que haga falta).
- **50€ cada 3 años** en concepto de "gestión y renovación de dominio" — cubre el coste real (3 × 16€/año ≈ 48€) más un margen mínimo. No se plantea como partida de beneficio: el beneficio de esta relación viene de la mensualidad (30€/mes), el dominio solo tiene que no dar pérdidas. Evitar en el contrato justificarlo como "el dominio vale más dinero" (no es cierto y es comprobable por el cliente) — mejor "gestión y renovación de dominio: 50€/3 años", más honesto y sin flancos.
- Redactar esta cláusula en la plantilla de contrato de `cuxy-empresa/4-contratos/` cuando se confirme con Raúl.

**21/07/2026 — Migración completada**: `barberiadelpuerto.es` comprado y en producción.
- Revisado antes de migrar: ni `citabotapp-barberia-puerto` ni `barberia-puerto-api` referencian `labarberiadelpuerto.cuxy.app` en el código (solo salía en documentación) — confirma que la URL nunca se compartió realmente con clientes.
- Verificación de email del contacto registrante (ICANN) bloqueó la propagación varias horas — hay que revisar el correo inmediatamente después de comprar cualquier dominio nuevo en Namecheap y confirmar ese enlace cuanto antes, si no el dominio no llega a activarse.
- Cloudflare: dominio conectado como "Connect a domain" (no transferido, sigue registrado en Namecheap) → nameservers de Cloudflare puestos en Namecheap → una vez activa la zona, añadido como Custom Domain en el Worker `labarberiadelpuerto` (Workers & Pages → Domains → Add Domain).
- `barberiadelpuerto.es` responde HTTP 200 y sirve la web correctamente.
- **Sin redirección** desde `labarberiadelpuerto.cuxy.app`: al no haberse compartido nunca esa URL, se decidió no crear la regla de redirección. Si en el futuro aparece alguien con el enlace viejo guardado, añadir una Redirect Rule en el dominio `cuxy.app` (`labarberiadelpuerto.cuxy.app` → `barberiadelpuerto.es`, 301).

**Titularidad**: se registra con los datos de Oscar (no de Raúl) — idea propia de Oscar, no comentada aún con el cliente. Si en el futuro hay que traspasarlo de verdad a Raúl (o a quien él decida), el camino es la **"Transmisión de dominio" de Red.es** (`www.dominios.es`, no Namecheap): se solicita desde ahí con los datos del nuevo titular, este confirma por email (`plandedominios@red.es`), resolución en 1-3 días laborables. Puede pedir certificado digital (DNIe) de alguna de las partes — comprobar eso cuando llegue el momento. La opción "Change Ownership" de Namecheap NO sirve para esto en `.es` (solo mueve la cuenta que gestiona el dominio, obliga a mantener los contactos actuales).

---

## 08/07/2026 — Creación del proyecto

Web pública de reservas para La Barberia del Puerto (Raúl Giménez, Burriana).

**Funcionalidad:**
- Información del negocio: dirección, teléfono, horario
- Google Maps embed (Avinguda Mediterrània, 27, Burriana)
- Formulario de reserva online:
  - Nombre + teléfono
  - Servicios (dropdown dinámico desde `GET /servicios` de barberia-puerto-api)
  - Fecha (picker con mínimo = hoy)
  - Hora (slots dinámicos desde `GET /disponibilidad?fecha=X`, se actualiza al cambiar fecha)
  - Submit → `POST /citas-web` → cita aparece en app en tiempo real
- Política de privacidad: cuxy.app/privacidad

**Diseño:** tema negro/dorado, coherente con el logo de Raúl.

**Deploy:** Cloudflare Pages
- Repo: cuxycuxy/barberia-puerto-web (público)
- Workers & Pages → Create → Connect to Git → barberia-puerto-web → rama main → sin build command → directorio raíz /

## 09/07/2026 — Rediseño web completo + dominio + prueba reserva

- Nav eliminada (nombre y teléfono ya están en hero e info)
- Hero: logo de Raúl (PNG 1024x1024, fondo #000 exacto), ancho hasta 680px, sin recuadro visible
- Formulario de reserva: `<input type="date">` reemplazado por **calendario inline** en CSS/JS puro — muestra el mes actual, hoy seleccionado por defecto con slots ya cargados, domingos y días pasados deshabilitados, navegación con flechas
- Calendario compacto (celdas 34px) para no desproporcionarse respecto al resto del formulario
- **Dominio personalizado**: `labarberiadelpuerto.cuxy.app` activo en Cloudflare Workers
- **Prueba real**: reserva hecha desde la web → cita apareció en tiempo real en la app de Raúl (Expo Go)

**Pendiente:**
- Fotos reales del local cuando Raúl las proporcione

## 03/12/2026 — Diseño de autogestión de citas (cancelar/cambiar), pendiente de Raúl

Nuevo apartado previsto ("Consulta o cancela tu cita", por teléfono sin contraseña) para que los
clientes cancelen o cambien su cita sin llamar a Raúl. Diseño completo, decisiones y el mensaje
preparado para Raúl están documentados en `barberia-puerto-api/DIARIO.md` (03/12/2026) para no
duplicarlo aquí — nada construido todavía, a la espera de su opinión.

## 04/12/2026 — Construido y desplegado: apartado "Consulta o cancela tu cita"

Raúl dio el visto bueno. Nueva sección en `index.html`, bajo el formulario de reserva: el cliente
escribe su teléfono, ve su próxima cita y puede cancelarla o cambiarla de hora (reutiliza el mismo
calendario/slots del formulario de reserva, construido ahora como funciones reutilizables en vez de
depender de los ids fijos del formulario original). También soporta `?cita=ID` en la URL para abrir
una cita concreta directamente, sin pedir el teléfono — pensado para el enlace que irá en el
recordatorio de WhatsApp en cuanto Oscar tenga la plantilla nueva aprobada por Meta (ver
`barberia-puerto-api/DIARIO.md`, 04/12/2026, para el detalle técnico completo del backend).

Desplegado con `wrangler deploy` y verificado en `barberiadelpuerto.es` (sección visible en
producción).
