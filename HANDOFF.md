# SugarTrack – HANDOFF (contexto completo del proyecto)

> Leer esto primero al retomar el proyecto. Última actualización: noviembre 2026.

## Qué es
App familiar para registrar glicemias e insulina de la hija de Nancy (Lispro rápida, Lantus lenta, "Ambas" o ninguna). Son **datos reales de salud**: no hacer cambios destructivos y respaldar antes de tocar la base. Interfaz en español. Rangos fijos: <70 hipoglicemia (rojo), 70–180 en rango (verde), >180 hiperglicemia (amarillo).

## Dónde vive
- Repo: `Nancyms1012/glicemia-app` (rama `main`).
- Producción: https://glicemia.raceclubhub.com y https://glicemia-app.pages.dev
- Hosting: Cloudflare Pages, proyecto `glicemia-app` (build `npm run build`, output `dist`). Se publica solo al hacer merge a `main`. Los merge se hacen en **GitHub** (Pull requests), no en Cloudflare.
- Supabase: proyecto `ymtiobihwezxhlmfxoci`. URL y llave `anon` en `src/utils/supabase.js` (la anon es pública por diseño; la protección real es RLS).
- Supabase → Authentication → URL Configuration: Site URL `https://glicemia.raceclubhub.com`; Redirect URLs con ese dominio y `https://glicemia-app.pages.dev` (necesario para el correo de recuperar contraseña).

## Tecnología
React 19, Vite 8, Tailwind 4, Supabase (auth correo/contraseña + base de datos), Chart.js, jsPDF + jspdf-autotable, date-fns, lucide-react.

## Estructura
- `src/App.jsx`: sesión, pestañas (Registrar, Historial, Gráficas, Stats, Alertas, Reporte) y encabezado (Respaldo, cambiar contraseña, Salir).
- `src/hooks/useGlicemias.js`: CRUD de `registros` y estadísticas. Carga paginada (Supabase limita a 1000 filas por consulta).
- `src/hooks/useRecordatorios.js`: lee y guarda `recordatorios` (upsert por `user_id`).
- `src/components/`: Login (con "¿Olvidaste tu contraseña?"), NuevaPassword, CambiarPassword, Respaldo, RegistroForm, Historial, Graficas, Estadisticas, OnePager (Reporte), Recordatorios, AlertaRecordatorio.
- `src/utils/`: constants (rangos, momentos, insulinas, `parseFechaLocal`), respaldo (JSON/CSV), exportarPDF, tablaBGLog (estilo Tidepool), adendumNotas, generarGraficas, supabase.
- `supabase/schema.sql`: tablas, RLS y políticas (idempotente, no borra datos).

## Datos
- `registros`: id, user_id, fecha, hora, valor (nullable: se puede registrar solo insulina), momento, insulina, dosis_insulina, notas, creado_en.
- `recordatorios`: user_id (PK), horarios (jsonb), activados, actualizado_en.
- Si insulina = "ambas", las dosis van como texto en `notas` ("Lispro: XU, Lantus: YU") y `dosis_insulina` es la suma.
- Fechas: usar `parseFechaLocal` (evita el corrimiento de un día por zona horaria).

## Seguridad (estado verificado en nov 2026)
- RLS activo en `registros` y `recordatorios`. Políticas "solo el dueño" (`auth.uid() = user_id`) para select, insert, update y delete, solo para usuarios con sesión.
- Sin sesión, ambas tablas responden "permiso denegado".
- Antes de nov 2026, `registros` no tenía política de UPDATE: las ediciones se veían en pantalla pero no se guardaban. `schema.sql` lo corrigió.

## Funciones
- Registrar glicemia, insulina (o solo insulina), momento del día y notas.
- Historial con búsqueda en notas, edición y borrado por registro.
- Gráficas y estadísticas.
- Reporte PDF para el médico (one pager), con tabla BG Log opcional, comentarios en la tabla opcionales y **adendum con todas las notas completas** (tabla cronológica con fecha, hora, glicemia, momento, insulina y nota; últimos 30 días; incluye registros de solo insulina; quita emojis porque jsPDF no los dibuja).
- Respaldo: botón en el encabezado, descarga JSON completo y CSV para Excel.
- Recuperar contraseña por correo y cambiarla con la sesión iniciada.
- Recordatorios de insulina: **solo avisan con la app abierta**.

## Decisiones
- Todo vive en la nube (Supabase), no en el dispositivo.
- Se quitó el botón "Borrar todo". Solo se borra registro por registro.
- Los PR se hacen independientes y directo a `main`. No encadenar PR sobre ramas intermedias: en nov 2026 los merge de #2, #3, #4 y #6 cayeron en ramas intermedias y hubo que abrir el #5 para llevarlos a `main`.

## Historial
- Sep 2026: app original con login, Supabase, edición, "Ambas", One Pager, BG Log y recordatorios.
- Nov 2026: respaldo manual desde Supabase; botón Respaldo; recuperar y cambiar contraseña; se quitó "Borrar todo"; `schema.sql` (tabla `recordatorios`, RLS y política UPDATE); carga paginada; README y HANDOFF; adendum de notas.

## Pendientes
1. **Recordatorios con la app cerrada.** Hoy son un temporizador dentro de la página (`AlertaRecordatorio.jsx`). Requiere PWA (manifest, íconos, service worker) y notificaciones push (Cloudflare Worker + claves VAPID). En iPhone solo funcionan si la app se instala en la pantalla de inicio. Falta saber si la hija usa Android o iPhone.
2. PWA instalable y modo sin conexión.
3. Dosis de Lispro y Lantus en columnas separadas, con migración de los registros viejos.
4. La edición muestra éxito en pantalla aunque la base no haya aplicado el cambio: mostrar el error real.
5. Metas y rangos configurables, HbA1c estimada (GMI), tiempo en rango, carbohidratos.
6. Confirmar con el usuario real de la hija: historial completo, Alertas guarda, editar persiste tras recargar, adendum en el PDF, recuperar contraseña con el correo.
