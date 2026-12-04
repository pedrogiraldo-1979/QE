## Reemplazo de AddActivityEntryBridge por React — 2026-11-08 (PR)

En la rama `codex/phase-9-add-activity-react`, `/agregar` monta `AddActivityEntryForm` como interfaz propietaria. El modelo independiente normaliza/busca clientes y prospectos, valida destino/nota y construye el payload hacia las tablas existentes. Se conserva el bridge anterior y sus estilos como referencia de rollback. No se modifican esquema, RLS, Auth, RPC, Edge Functions ni datos persistentes. Typecheck local aprobado; suite local 59/59; build y smoke locales se verificaron en snapshot aislado. La equivalencia autenticada y la revisión visual en Preview siguen pendientes; no se considera cerrada la aceptación de P9-TECH-02 ni autorizado un release a Production.

# Auditoría inicial del repositorio

## Guardar cambios de prospecto: protección aprobada — 2026-10-06 (rama)

Pedro aprobó corregir sólo la edición de empresa prospecto, en una rama y PR independientes. `codex/phase-9-prospect-edit-safety` parte de `main` remoto `a4082c2`; no incluye el PR #44 de alta/móvil. La validación Android del #44 queda pospuesta a petición de Pedro; ninguno de estos ajustes autoriza merge ni release. Se preservaron los cambios del checkout original.

Una reproducción local del handler real mostró excepción sin aviso visible, mensaje literal del backend y dos actualizaciones con dos envíos pendientes. Se añadió guarda síncrona `useRef`, estado de guardado, mensaje genérico y `try/catch/finally` a `updateSelectedProspect`. El formulario conserva valores ante fallo, se deshabilita sólo durante ese guardado y cambia su etiqueta a Guardando. Se confirma éxito únicamente con respuesta no nula y el mismo ID solicitado. Payload, campos, validaciones comerciales, columnas, filtro por ID y mensaje de éxito se conservan. No se modificaron contactos, estado del prospecto, alta ni componente compartido de campos.

TDD: nueve pruebas de handlers/wiring, RED siete fallos y dos checks preexistentes aprobados; GREEN nueve aprobadas. Typecheck, suite completa 118/118, build y smoke de producción local 13/13 aprobados. Un intento adicional de build coincidió con el proceso anterior y devolvió bloqueo; tras comprobar que terminó se repitió con exit 0, sin borrar artefactos. La ruta dinámica con ID ficticio mostró el acceso Prospección B2B hidratado, sin overlays ni errores/warnings capturados. No hubo sesión CRM ni consultas o mutaciones de datos reales.

Límites: transporte y setters se sustituyen sólo en las pruebas del handler; wiring no equivale a montar el formulario en navegador autenticado. No hay garantía de idempotencia entre pestañas/intentos posteriores, orden de escrituras concurrentes de otras acciones ni protección al cambiar de selección, refrescar o navegar fuera del formulario. Guardas de contactos, cambios de estado y alta interna de la lista siguen fuera de esta unidad. Validación autenticada/visual del editor, preview y release pendientes; PRO-02 y Fase 9 no se cierran.

Se restauró únicamente el cambio automático de next-env.d.ts. Sin cambios de Supabase, Auth, esquema, RLS, RPC, migraciones, datos, tipos generados, configuración persistida, dependencias ni secretos. Reversión mediante revert del ajuste, sin SQL.

## Alta de actividades: guardado protegido — 2026-10-05 (rama)

Pedro autorizó corregir sólo el guardado y los mensajes de `AddActivityEntryBridge`. La rama `codex/phase-9-activity-create-safety` parte de `main` actualizado `eb2be27`; el checkout original y sus cambios pendientes permanecen intactos. El componente conserva su portal, consultas, columnas, límite, tablas y payloads; no se retira ningún bridge ni se modifica otra pantalla.

Causa comprobada: una excepción escapaba de carga/guardado antes de liberar controles; Cerrar no estaba deshabilitado y dos envíos antes de un nuevo render podían iniciar dos inserts. La guarda síncrona impide envíos simultáneos y cierre durante esa petición; `try/catch/finally` libera carga/guardado. Errores devueltos y excepciones muestran mensajes genéricos, sin detalles ni logs de backend. Un fallo al crear conserva entidad, nota, tipo y fecha; el aviso pide consultar Actividades antes de repetir porque una respuesta incierta no demuestra ausencia de escritura. No hay reintentos automáticos ni garantía de idempotencia entre intentos posteriores o pestañas.

Diez pruebas ejecutan los handlers reales con transporte y setters sustituidos, sin conexión remota: nueve fallaron antes del ajuste por excepciones, mensajes técnicos y cierre/doble envío, y después aprobaron las diez. Se conservó la validación preexistente de entidad y nota. `pnpm verify` aprobó typecheck, 109 pruebas y build de trece rutas; el servidor de producción local pasó smoke HTTP 13/13. Login local hidratado con controles habilitados, sin overlay ni errores/warnings capturados y sin overflow a 1280 px. No acredita la UI autenticada ni móvil del formulario.

El contrato TypeScript se regeneró en modo de sólo lectura desde QE2026 y coincidió completamente con el archivo local tras normalizar saltos de línea; no se modificó el snapshot ni se consultaron filas comerciales. Se restauró únicamente el cambio automático de `next-env.d.ts` del build. No se cambiaron Supabase, esquema, RLS, Auth, RPC, migraciones, datos, configuración, dependencias ni variables persistidas. Sin publicación ni merge; quedan prueba visual/autenticada en entorno controlado, preview y release antes de considerar el ajuste publicado. ACT-01 y Fase 9 siguen abiertos.

### Ensayo autenticado posterior del alta — 2026-10-05

Con autorización independiente, se reactivó exclusivamente el proyecto desechable `jfmauklmfhuecftvgjms`. Se esperó a `ACTIVE_HEALTHY` y a la restauración de sus tablas; no se aplicó baseline ni migración. Antes de crear fixtures había cero usuarios, sesiones, membresías, clientes, prospectos y actividades de ambos orígenes. Un build local con variables públicas sólo de ese temporal se sirvió en el puerto 3109; se contrastó que su bundle no contenía el hostname productivo.

Una cuenta sintética `member` accedió desde navegador a `/agregar`. Se creó una actividad de cliente y otra de prospecto; consultas independientes verificaron exactamente una fila por origen, entidad correcta, nota normalizada, tipo esperado, fecha nula y `completed=false`. La UI mostró éxito y reinició los campos. Para provocar un error real de FK se retiró únicamente una tercera entidad ficticia después de seleccionarla en el formulario: no se creó otra actividad, el aviso fue genérico, se conservaron entidad, tipo y nota, y Cerrar/Cancelar/Crear volvieron a estar habilitados. No hubo reintento automático observado.

El mismo formulario autenticado se midió a 1280×720 y 390×844, sin desbordamiento horizontal del documento (1265 y 375 px respectivamente). En móvil, Tab desde la nota enfocó Cancelar y Enter cerró el panel sin nueva escritura. No se detectaron overlays ni errores/warnings capturados. La prueba móvil cubre presentación del estado de error y cancelación por teclado; no acredita un alta móvil adicional, uso táctil del calendario ni accesibilidad completa. El bloqueo durante una petición demorada y el doble envío se acreditan por las pruebas de handlers, no por este navegador con respuestas rápidas. Se conservan los límites de idempotencia y respuesta incierta.

Se cerró la sesión y se eliminaron exclusivamente la cuenta sintética, sus sesiones/membresía y los fixtures creados para este ensayo. Los siete conteos iniciales volvieron a cero y Supabase confirmó el temporal pausado (`INACTIVE`). Se cerró la pestaña de prueba, se restauró el viewport y se comprobó que ya no había servidor escuchando en el puerto 3109. La verificación local repetida aprobó typecheck, 109/109 pruebas y smoke HTTP 13/13 sobre el build aislado. Producción no recibió escrituras; tampoco cambios de esquema, RLS, RPC, migraciones, dependencias ni configuración persistida. Esta evidencia no publica el ajuste: preview, PR y release conservan aprobación separada; ACT-01 y Fase 9 siguen abiertos.

## Reconciliación documental de preparación diaria — 2026-10-05

Pedro aprobó reconciliar fuentes vivas en una rama exclusivamente documental desde `main` publicado `1d1b45c`, manteniendo Fase 9 abierta. El checkout original conserva sus cambios locales; se reutilizó el worktree limpio en `codex/phase-9-readiness-docs`. No se modificaron código, configuración, dependencias, Supabase ni datos.

Contradicciones verificadas: la matriz `ACCEPTANCE-COVERAGE.md` existía sólo en la rama local y aún describía el diálogo nativo, mensaje fugaz y editor no publicado; PR #39–41 ya integraron esos ajustes. El roadmap presentaba como estado actual la superficie/calidad del corte histórico de julio y seguía priorizando la retirada del bridge de contactos ya sustituido. D-032, aprobada el 2026-10-01, no estaba en main; el PR #30 permanece abierto con una propuesta anterior de siete métricas y cierre de Etapa 3. Se incorporan las 46 filas de cobertura reconciliadas y el catálogo aprobado de tres snapshots; no se incorporan las siete métricas ni se cierra la etapa. Se preservan las entradas históricas, incluidas las que describen gates pendientes en su fecha.

Release posterior al ensayo de filas actualizadas: Pedro autorizó integrar PR #41, fusionado el 2026-10-05 como `1d1b45cfc3dd8a35cce197e86c120919c6cafe75`. [CI main 37308187034](https://github.com/pedrogiraldo-1979/QE/actions/runs/37308187034) aprobó typecheck, 99 pruebas, build y smoke. El panel Vercel confirmó `qe-crm`, deployment `dpl_HNHyEGVBVZhgYRNfUkFEootLKyne`, Production/Ready y ese commit. Smoke público 13/13; login hidratado con controles habilitados y sin errores/warnings de consola. Panel de registros: Warning/Error/Fatal 0 en la ventana de 30 minutos revisada. El conector devolvió 404/403 y no se utiliza como evidencia de estado; la comprobación fue por panel y GitHub. [Registro de release](https://github.com/pedrogiraldo-1979/QE/pull/41#issuecomment-5994272277).

Límites conservados: la solicitud de viewport móvil no se aplicó (ancho medido 1280); no acredita aceptación móvil nueva. El ensayo aislado probó cambio de fecha por teclado, no usabilidad completa del calendario. No se ejecutaron escrituras productivas. Concurrencia y referencia UTC heredadas no quedaron resueltas. La evidencia permite actualizar estado de publicación, no declarar todos los criterios operativos cerrados.

Pendientes priorizados: decidir identidad/rol/acceso de la operadora, completar búsqueda/filtros/detalle, alta/edición de prospectos y contactos, alta de actividad, errores, teclado/móvil y primera sesión acompañada. Si se usarán respuestas y maestros, validar su recorrido y token vencido por un gate aislado, y mantener verificación humana de las hojas. Auditoría avanzada, borrado recuperable, otros bridges e instrumentación se mantienen como entregas independientes.

PR #38 conserva una lectura histórica de disponibilidad de herramientas/respaldo: no se toma como prueba contemporánea de restauración ni dry-run de un SQL nuevo. Este trabajo no verifica el archivo privado de backup, no descifra datos ni declara recuperación probada. PR #30/#38/#2 siguen abiertos y no se modifican, cierran ni fusionan desde esta entrega. D-030 conserva todos sus gates.

## Confirmación autenticada de actividades — 2026-10-05 (entorno aislado)

Con autorización explícita, se probó el build de `dc5c523` exclusivamente contra el proyecto desechable `jfmauklmfhuecftvgjms`, con cuenta sintética `member`, empresa/prospecto ficticios y seis actividades. La referencia y el hostname del bundle se comprobaron antes del ensayo; no se accedió al proyecto productivo.

Reprogramar desde la UI persistió `2027-10-05` en ambos orígenes, conservando entidad, notas y `completed=false`; completar anunció éxito y una lectura independiente confirmó `completed=true` en cliente y prospecto. Para completar se devolvieron exclusivamente las fechas de esas dos fixtures al día inicial. El llenado automatizado directo del input mostró fechas que no llegaron al estado React; el incremento de año mediante teclado sí persistió. Por ello, la evidencia de cambio real corresponde a esa interacción de teclado, no al llenado directo ni a un ensayo de usabilidad del calendario.

Se retiraron cuatro actividades ficticias mientras sus filas seguían visibles: completar y reprogramar, cliente y prospecto. Los cuatro intentos mostraron el aviso de actualización no confirmada, sin anuncio de éxito ni recarga; los dos formularios conservaron fecha y controles habilitados. Esto comprueba la respuesta de cero filas real bajo una sesión autorizada, no un fallo de transporte inducido.

Al terminar se cerró sesión y se eliminaron únicamente las fixtures y la cuenta sintética autorizadas. La consulta de control confirmó cero usuarios, sesiones, membresías, empresas, contactos, prospectos y actividades de ambos orígenes. Supabase confirmó la pausa con estado `INACTIVE`, se detuvo el servidor aislado y se restauró únicamente el cambio automático de `next-env.d.ts`. No hubo migraciones ni cambios de esquema, permisos, configuración o datos productivos. La evidencia aislada no equivale a publicación ni cierra ACT-02: el release de esta rama sigue pendiente de aprobación.

## Confirmación de filas actualizadas — 2026-10-04 (rama)

Tras aprobación del diseño escrito, `codex/phase-9-activity-write-verification`, desde `main` publicado `f7871f7`, pide únicamente `id` en la respuesta de las actualizaciones de completar y reprogramar. Conserva tabla por origen, filtro por ID y patches existentes. Sólo una respuesta sin error y con exactamente una fila cuyo ID coincide permite anunciar éxito y recargar. Respuesta vacía/nula, ID distinto, múltiples filas, error o excepción muestran un aviso genérico de actualización no confirmada; no hay reintento automático. Reprogramar conserva formulario/fecha y libera el estado de guardado. El aviso no afirma que un fallo de transporte haya impedido necesariamente la escritura.

La suite base pasó 75/75 antes del ajuste. Se extendió el transporte sustituido del harness para representar el retorno de filas y ejecutar los handlers reales; las 24 nuevas comprobaciones negativas (dos orígenes, dos acciones, seis resultados no confirmados), y las nuevas exigencias de selección/mensaje de pruebas anteriores, fallaron antes de la implementación. Tras el ajuste, las 38 pruebas de actividades y la suite completa 99/99 aprobaron, junto con typecheck, build de trece rutas y smoke HTTP local 13/13 contra el artefacto de producción. El cliente instalado `postgrest-js` 2.110.0 confirma que `select` solicita `return=representation`. El servidor se detuvo y se restauró exclusivamente el cambio automático de `next-env.d.ts` a su contenido previo.

Esta evidencia es local con transporte sustituido y smoke sin autenticación: no demuestra retorno real bajo RLS ni persistencia autenticada de esta versión. No se ejecutaron consultas/mutaciones remotas, migraciones, cambios de esquema/permisos/configuración ni publicaciones. ACT-02 permanece parcial hasta sus gates aislados y de release; la concurrencia entre completar/reprogramar y la referencia de día UTC preexistentes no forman parte de este ajuste. El checkout original y sus cambios pendientes se preservaron.

## Persistencia autenticada del selector — 2026-10-04 (entorno aislado)

Pedro autorizó reactivar `jfmauklmfhuecftvgjms`, crear una cuenta `member` y actividades ficticias, y limpiar y pausar al terminar. Durante la reactivación, Supabase pasó por `COMING_UP` y `RESTORING`: una lectura inicial aún no encontró la tabla de autorización. No se aplicó ninguna baseline ni reparación; al llegar a `ACTIVE_HEALTHY`, reaparecieron las tablas y los conteos confirmaron el entorno vacío.

El build del commit `e93a0c7` recibió exclusivamente las variables del proyecto desechable, con guarda de referencia y comprobación del hostname en el bundle. Se creó una sola cuenta sintética `.invalid`, una empresa, un prospecto y sus dos seguimientos. Con sesión de miembro, cancelar una fecha editada no alteró la fecha almacenada y devolvió el foco. Guardar desde la UI reprogramó cliente a `2026-10-06` y prospecto a `2026-10-07`; una consulta de control confirmó fechas, entidad y notas conservadas, con `completed=false`. La confirmación sobrevivió a la recarga y el foco volvió al botón de la fila.

A 390×844 se abrió el selector autenticado, el campo recibió el foco y Escape cerró sin guardar; no hubo overflow global (379 frente a 390 px) ni errores/warnings de consola capturados. Las fechas iniciales usaron el día UTC de la base (`2026-10-05`), distinto de la fecha local de esta evidencia. El ensayo no modifica esa regla temporal heredada. El error de guardado sigue respaldado por las pruebas locales con transporte sustituido, no por un fallo remoto inducido.

Se cerró sesión, se retiraron exclusivamente los fixtures y la cuenta autorizados y se verificaron cero usuarios, sesiones, membresías, empresas, contactos, prospectos y actividades de ambos tipos. Se detuvo el servidor, se cerraron las pestañas, se descartaron las credenciales efímeras, se restauró el viewport y Supabase confirmó la pausa con estado `INACTIVE`. No hubo consultas o cambios en QE2026, migraciones ni cambios de permisos/esquema. Esta evidencia completa la persistencia aislada pendiente del nuevo selector; quedan deployment y verificación de filas afectadas antes de cerrar ACT-02. No implica push, PR, merge o publicación.

## Selector inline de reprogramación — 2026-10-04 (rama)

Tras aprobación del diseño, `codex/phase-9-activity-feedback` sustituye `window.prompt` por un formulario dentro de la actividad con fecha, Guardar y Cancelar. Valida fechas reales sin prohibir fechas pasadas; conserva tabla/origen, filtro por ID y patch de fecha/estado. Bloquea acciones durante el guardado, conserva el formulario y fecha ante error genérico y anuncia el estado. No se cambian esquema, RLS, Auth, RPC ni configuración.

La prueba visual montó el componente real con React y el CSS existente en un servidor exclusivamente local con transporte y datos ficticios en memoria. Se comprobaron apertura/foco del campo, cancelación sin escritura con retorno al botón, Escape, éxito de cliente y prospecto con los patches esperados, confirmación conservada y error genérico sin detalles de backend manteniendo la fecha. Se encontró y corrigió una carrera de foco: el retorno espera tanto recarga como fin de guardado. A 390×844 el formulario fue utilizable y el documento no excedió el ancho del viewport (379 frente a 390 px). Es una prueba del componente, no de la página CRM autenticada completa.

Las cinco nuevas comprobaciones fallaron antes de la implementación; el contrato adicional de foco falló antes del ajuste. La suite final aprobó 75 pruebas, typecheck, build y smoke HTTP 13/13. Los servidores, pestaña y archivos auxiliares del fixture se retiraron; el viewport se restauró. No se accedió a Supabase durante estas pruebas, no se publicó ni se hizo merge. Pendientes: persistencia autenticada aislada del nuevo selector, aceptación en deployment y verificación de filas afectadas por una actualización (limitación preexistente). ACT-02 permanece parcial.

## Corrección de confirmaciones de actividades — 2026-10-04 (rama)

En `codex/phase-9-activity-feedback`, basada en `main` publicado `57cd6d8`, se corrigió la causa del mensaje fugaz: la recarga posterior a completar o reprogramar limpiaba inmediatamente la confirmación. Sólo esas recargas conservan el mensaje; una carga inicial o actualización manual lo limpia y un error de lectura lo reemplaza. No se alteraron consultas, tablas, permisos ni el diálogo nativo de reprogramación.

Ocho pruebas ejecutan los handlers existentes con transporte y setters sustituidos, sin acceder a Supabase: completar/reprogramar cliente y prospecto, actualización manual, error de recarga, cancelación/formato inválido y error de escritura. Las cuatro pruebas de persistencia del mensaje fallaron antes del arreglo y después aprobaron. `pnpm verify` aprobó typecheck, 69 pruebas y build; el smoke HTTP del servidor de producción local aprobó 13/13 y el servidor se detuvo al terminar. Esto prueba los handlers, no la UI montada, el diálogo nativo ni persistencia remota; la aceptación visual/auth de reprogramación sigue pendiente. No implica publicación ni cierre de ACT-02.

## Preparación de recuperación para uso diario — 2026-10-01

Pedro autorizó añadir/publicar la recuperación en `qe-crm` y solicitar un único correo para la cuenta comercial existente. Se reutiliza el PR #31, que ya contenía `/recuperar-clave` y `/restablecer-clave`, integrando el `main` vigente sin alterar el checkout original ni sus cambios. Se conservan los anexos históricos al resolver el conflicto documental del merge.

Se refuerza el rechazo de enlaces ausentes/vencidos aunque exista una sesión anterior, se verifica la identidad mediante `getUser` y la autorización antes de guardar, se exige coincidencia y mínimo de ocho caracteres y se solicita cierre global de sesiones después del éxito. No se cambian tablas, RPC, RLS, membresías, servicios, dependencias ni variables. La contraseña real sólo la introduce la titular.

Verificación local: typecheck, 55/55 pruebas, build de trece rutas y smoke HTTP 13/13 aprobados; pantallas públicas hidratadas en escritorio y móvil de 390 px, sin overflow ni errores/warnings de consola. La prueba nueva de enlace ausente y sesión normal se observó fallar antes del refuerzo. No se usó una contraseña real ni se ejecutó una mutación de prueba en QE2026. El estado autenticado sigue requiriendo validación interactiva por la titular; el antecedente del 2026-09-25 no acredita por sí solo la entrega del correo actual.

Verificación remota de solo lectura: Vercel identifica `qe-crm` con el proyecto configurado localmente y dominio `qe-crm.vercel.app`; es el proyecto enlazado al repositorio QE y a `main`. El proyecto público `qe` aparece sin enlace Git y queda fuera de esta publicación. Supabase conserva Site URL local y sólo una redirección de preview histórica. El panel informa uso del correo incorporado; su restricción de destinatarios puede bloquear el correo comercial. La redirección productiva y el resultado de la solicitud se registrarán después de verificarse; no se presume entrega ni se configura SMTP sin autorización propia.

Resultado posterior del release autorizado: PR #31 fusionado como `2a6e2669ee047407d15321c608ec891e67273a0c`, CI de `main` aprobado y deployment `dpl_7MU438teFjzzbvx989NZgQMQimMq` en estado `READY` para `qe-crm`. Smoke público 13/13 aprobado. Se añadió únicamente la redirección exacta `https://qe-crm.vercel.app/restablecer-clave` en Supabase Auth; la URL local y la redirección histórica permanecieron intactas. Se solicitó una sola recuperación para la cuenta comercial previamente autorizada y la pantalla productiva devolvió la confirmación genérica sin error. Esto acredita aceptación de la solicitud, no recepción en el buzón ni cambio de contraseña. SMTP, membresías, roles, esquema, RPC, RLS y datos comerciales permanecieron intactos. La titular debe completar el cambio y comprobar el ingreso; su clave no fue conocida ni introducida por el agente.

## Editor React de contactos — evidencia local y aislada (2026-10-02)

La rama sustituye únicamente el `ContactCompletionBridge` por un panel React: la tabla entrega el contacto seleccionado por ID y la página actualiza sólo esa fila mediante el contrato existente. Se conservan nombre, rol, email, teléfono y notas; los errores muestran un mensaje genérico. No se modificaron esquema, RLS, Auth, RPC, Edge Functions, secretos ni datos comerciales.

En el proyecto temporal `QE Schema Baseline Guard Temp 2026-09-26` (`jfmauklmfhuecftvgjms`), una cuenta sintética `member` creó una empresa y su contacto desde la interfaz, consultó el directorio y guardó una edición. Un fallo controlado de guardado mostró el mensaje genérico y mantuvo los valores del formulario. Se limpiaron fixtures y la cuenta temporal y se pausó el proyecto. QE2026 no se consultó ni modificó.

La revisión visual local a 390×844 cubrió alta, directorio y editor: no hubo overflow horizontal global; la navegación principal mantuvo desplazamiento horizontal interno. `pnpm verify` aprobó typecheck, 52 pruebas y build; `pnpm test:smoke` aprobó 11/11. La evidencia no valida los demás flujos ni el preview. El uso diario queda sujeto a la revisión del preview.

Verificación de la entrega aislada sobre `main` en `f939f94`, el 2026-10-03: typecheck, 61/61 pruebas, build de trece rutas y smoke HTTP 13/13 aprobados. El cambio se prepara en `codex/phase-9-contact-editor`; la evidencia autenticada anterior corresponde a la implementación local y aún requiere validación del preview.

## Ensayo aislado de la Etapa 1 del enlace de prueba — 2026-09-28

Pedro autorizó reanudar exclusivamente `QE Schema Baseline Guard Temp 2026-09-26` (`jfmauklmfhuecftvgjms`) en la organización «Quindi Exquisito», aplicar allí la columna `is_test`, verificarla y volver a pausar el proyecto. Detalle y listado confirmaron dos veces la referencia, el nombre y la organización; QE2026 (`izbfawwmbilmsrdjaanw`) permaneció fuera de este ensayo. Antes del SQL, las diez tablas CRM, `private.crm_authorized_users` y `auth.users` tenían cero filas; las diez tablas tenían RLS y `public.cu_links.is_test` no existía.

Se ejecutó sólo el contenido exacto de `supabase/migrations/20260929011508_add_cu_link_test_flag.sql` (SHA-256 `9329E216FBF9BCD7C127F2F204370C61FF0D25FE7342206A4FF5FA80104DA4C8`) mediante `execute_sql`. El temporal no tenía tabla `supabase_migrations.schema_migrations`; no se usaron `apply_migration`, `db push`, `migration repair` ni replay de las migraciones históricas. El catálogo posterior confirmó una sola columna `boolean NOT NULL DEFAULT false`. Una inserción de empresa y enlace exclusivamente sintéticos comprobó el valor predeterminado `false` y la posibilidad de marcar `true`; toda esa prueba se revirtió en la misma transacción. Los conteos posteriores siguieron en cero en las diez tablas CRM, Auth y la allowlist; la cola `get_cu_pending_reviews()` devolvió cero.

Las huellas de las cuatro RPC de actualización de datos inspeccionadas y de las políticas de `cu_links` permanecieron idénticas antes y después; RLS siguió habilitado. Los asesores repitieron los conteos ya documentados para esta baseline: dos avisos de RLS sin política, dos funciones `SECURITY DEFINER` ejecutables por `anon`, siete por `authenticated`, una FK sin índice y 23 índices sin uso observado en la base vacía. No se crearon usuarios de prueba ni se hizo una prueba autenticada de `admin`/`member`; por tanto, este ensayo no demuestra la autorización en tiempo de ejecución ni la equivalencia funcional de la cola con QE2026. Supabase confirmó el estado final `INACTIVE` después de solicitar la pausa. El esquema, historial, funciones y datos de QE2026 no fueron modificados; cualquier release productivo mantiene el gate independiente de D-030.

### Seguimiento: comprobación transaccional de RLS — 2026-09-28

Pedro autorizó dos cuentas sintéticas `admin` y `member` exclusivamente en el mismo proyecto temporal. Se revalidó su identidad y se reanudó. El formulario del panel de Auth no llegó a crear la primera cuenta: la lectura posterior confirmó cero usuarios. En su lugar, siguiendo el patrón de pruebas de RLS de Supabase, se insertaron dos identidades sintéticas, sus membresías y una empresa con un enlace sintético dentro de **una única transacción**, simulando sucesivamente el rol PostgreSQL `authenticated` y los claims de cada usuario. El contexto simulado `admin` pudo actualizar `cu_links.is_test` de `false` a `true` (una fila); el contexto `member` resolvió su rol correctamente, pero su actualización afectó cero filas. La verificación privilegiada dentro de la transacción confirmó que la marca continuaba en `true` y se ejecutó `ROLLBACK`.

La lectura posterior confirmó cero filas en `auth.users`, `private.crm_authorized_users` y las diez tablas CRM. Esta prueba valida la política RLS en el proyecto temporal, **no** un inicio de sesión mediante Supabase Auth ni el flujo completo por API/navegador. No se ejecutó SQL en QE2026 ni se alteraron sus datos, políticas o funciones. Se volvió a solicitar la pausa del proyecto temporal.

### Seguimiento: cola no vacía y permisos de cliente — 2026-09-29

Pedro autorizó reanudar de nuevo únicamente el mismo proyecto temporal para completar el criterio pendiente de la Etapa 1. Se confirmaron su referencia y organización por detalle y listado; antes de la prueba había cero usuarios Auth, membresías, empresas, enlaces y respuestas, y una sola columna `cu_links.is_test boolean NOT NULL DEFAULT false`. En una única transacción se crearon dos empresas, dos enlaces y dos respuestas pendientes **sintéticos**, además de identidades `admin`/`member` simuladas. La cola administrativa devolvió exactamente las mismas dos identidades de respuesta antes y después de que `admin` marcara uno de los enlaces como `is_test = true`; la marca quedó aplicada dentro de la transacción. Esto comprueba que la columna por sí sola no cambia la cola en un caso no vacío. No afirma equivalencia con los filtros literales exclusivos de QE2026.

Con el rol PostgreSQL `authenticated` y claims sintéticos, `member` no pudo ver ni modificar los enlaces ni invocar la cola administrativa. Con el rol `anon`, la lectura directa de `cu_links` fue denegada; la RPC pública `get_cu_form` conservó su comportamiento para el enlace sintético activo antes y después de marcarlo, como corresponde a la Etapa 1. No se realizó un inicio de sesión real por Supabase Auth ni una prueba HTTP del Data API. Se ejecutó `ROLLBACK` y la lectura posterior confirmó cero filas en `auth.users`, la allowlist y las diez tablas CRM. QE2026 no recibió SQL ni mutaciones. Se solicitó de nuevo la pausa del temporal.

## 28. Brecha entre tipos e historial de QE2026 — 2026-09-25

- Revisión inicial de solo lectura en la rama documental `codex/supabase-reconciliation-plan`, creada desde `origin/main` en `14c77ca`; esa revisión no aplicó SQL ni modificó datos o configuración.
- La generación de tipos desde QE2026 (`izbfawwmbilmsrdjaanw`) tiene 914 líneas frente a 882 del snapshot local. La comparación exacta normalizada a LF arroja 33 líneas presentes sólo en el resultado remoto y una línea local reemplazada: `campaign_pilot_recipients.batch_key` en Row/Insert/Update, la cardinalidad de `campaign_pilot_recipients_link_id_fkey` (`false` en producción frente a `true` local), la RPC `claim_campaign_batch` y `batch_key` en la respuesta de `claim_campaign_pilot_batch`. Las seis RPC RBAC ya están en ambos snapshots.
- El catálogo productivo confirma que `batch_key` es `text NOT NULL`; existen unicidades compuestas `(batch_key, link_id)` y `(batch_key, sequence)`, no una unicidad simple de `link_id`. Esto explica la cardinalidad generada; no se leyeron filas de campaña.
- El historial remoto contiene 29 versiones y el directorio local diez archivos. Hay seis versiones numéricas compartidas, cuatro archivos con versión local distinta de la remota y 19 entradas remotas sin archivo local correspondiente. La baseline `20260720000000` y la allowlist `20260720012043` comparten versión pero no SQL histórico equivalente; las tres equivalencias históricas de SQL y sus pares de versiones se documentaron en el plan de release RBAC. La migración RBAC local `20260917000000` figura remotamente como `20260925200537`.
- Revalidación del SQL registrado, sin publicarlo ni ejecutar funciones: ocho pares locales/remotos coinciden después de normalizar comentarios y espacios (cuatro versiones incrementales iguales, tres pares con timestamp distinto y RBAC). Dos coinciden en texto LF completo; siete de los ocho coinciden tras recortar únicamente espacios y saltos exteriores del texto LF. El octavo, `20260720031715`, conserva un comentario local adicional. RBAC coincide tras ese recorte de extremos con el archivo local de SHA-256 `E3333A7D9C394A6ADABB3E41A4D51BE5791A0BAF920B0797A5B8DDD45135FE1E`. La baseline remota es un marcador de 79 caracteres frente a un archivo local estructural, y la allowlist remota contiene una siembra de membresías retirada del archivo local; no se imprimieron identificadores ni correos.
- En las 19 entradas sólo remotas, una lectura del SQL histórico encontró tres actualizaciones de filas de nivel superior: `20260707013441` normalizó campos de `contacts`, `20260722034019` rellenó `campaign_pilot_recipients.batch_key` antes de exigirlo como no nulo y `20260722142520` reconcilió `cu_responses.confirm_no_changes` con su payload. Las instrucciones `INSERT`/`UPDATE` dentro de funciones SQL no deben confundirse con DML ejecutado al aplicar la migración. No se consultaron ni alteraron las filas actuales.
- En esta fecha, el snapshot local aún no reflejaba por completo QE2026 y contradecía la lectura entonces vigente de `docs/DATA-CONTRACTS.md`. Esa brecha de tipos fue cerrada por el PR #33; la distinción actual entre tipos, baseline estructural e historial está en dicho documento. La nota operativa histórica de `D-021` que afirma que la versión de baseline no figura en producción sigue obsoleta: el número figura como marcador de SQL diferente. No ejecutar `db push` ni `migration repair` con esta divergencia de historia.
- Planes de alcance separado: [`sincronización de tipos`](./superpowers/plans/2026-09-25-database-types-sync.md) e [`historial de migraciones`](./superpowers/plans/2026-09-25-migration-history-reconciliation.md). Ninguno autoriza cambios remotos por sí mismo.

### Ensayo estructural aislado autorizado — 2026-09-25

Pedro aprobó un proyecto temporal nuevo en la organización «Quindi Exquisito» tras confirmar el costo indicado por Supabase ($0/mes). Se creó `QE Migration Reconciliation Temp 2026-09-25` (`ludafyflotobvmowlmej`, región `ca-central-1`); su ref y nombre se comprobaron dos veces y son distintos de QE2026 (`izbfawwmbilmsrdjaanw`). Antes de aplicar SQL tenía cero tablas CRM, cero usuarios Auth y ningún historial de migraciones. Los primeros ocho archivos locales se aplicaron íntegros en orden. De `20260826000000_add_prospect_campaign_targeting.sql` se aplicaron exclusivamente la columna `prospects.campaign` y su índice, no las inserciones de 31 colegios/contactos. Finalmente se aplicó íntegra la migración RBAC de SHA-256 `E3333A7D9C394A6ADABB3E41A4D51BE5791A0BAF920B0797A5B8DDD45135FE1E`. El historial temporal registra diez pasos generados por el conector, pero el noveno está explícitamente marcado `schema_only`: no representa una reproducción literal de ese archivo.

Postflight temporal: cero filas en las diez tablas CRM, cero membresías y cero usuarios Auth. El catálogo comparado con producción mostró 11 tablas iguales en nombre/RLS, 25 políticas idénticas y 95 grants de tabla idénticos. El temporal tiene 139 columnas frente a 140 productivas; falta `campaign_pilot_recipients.batch_key`. Hay dos unicidades simples del lote en temporal donde producción usa dos compuestas por `batch_key`; el check de secuencia es 1–5 frente a 1–100. Los índices de lote correspondientes difieren (36 temporales, 37 productivos). De 22 funciones productivas, el temporal tiene 21: falta `claim_campaign_batch`. Entre las 21 compartidas, cuatro definiciones siguen distintas tras normalizar comentarios y espacios (`get_cu_form`, `submit_cu_form`, `get_cu_pending_reviews`, `claim_campaign_pilot_batch`); otras cuatro diferencias de hash se reducen a comentarios/formato. Los grants de funciones compartidas coinciden. No hay vistas, triggers de usuario ni secuencias en ninguno de los dos esquemas inspeccionados.

La generación de tipos del temporal coincide exactamente con el snapshot antiguo local de 882 líneas; QE2026 genera 914. Esto demuestra que la reproducción estructural local, aun excluyendo los datos de la novena migración, no alcanza el esquema productivo. El proyecto temporal usó PostgreSQL `17.6.1.166` frente a `17.6.1.155` de QE2026; esta comparación de catálogo no sustituye pruebas autenticadas ni valida datos reales. Los advisors temporales informaron dos tablas con RLS sin política cliente, dos funciones `SECURITY DEFINER` ejecutables por `anon`, siete por `authenticated` y 22 índices sin uso en una base vacía. No se invocaron RPC de negocio ni se copiaron datos. Tras solicitar la pausa, `get_project` confirmó el estado final `INACTIVE`.

La segunda lectura de sólo esquema/historial identificó el objeto principal y el efecto de cada una de las 19 entradas sólo remotas; la [matriz de conciliación](./superpowers/plans/2026-09-25-migration-history-reconciliation.md) omite literales y datos personales. Confirmó tres `UPDATE` de nivel superior y que `get_cu_pending_reviews` remota incluye filtros por valores literales no presentes en la reproducción local. Esos filtros requieren una decisión antes de declarar una nueva baseline funcionalmente equivalente. No se cambió el esquema, el historial ni las filas de QE2026.

### Estado después de los PR #34 y #33 — 2026-09-28

El PR #34, fusionado como `3293825`, publicó una baseline estructural independiente y protegida para proyectos vacíos. Su replay completo se ensayó en un tercer proyecto temporal sin usuarios ni datos CRM; el catálogo y los tipos generados coincidieron con QE2026 dentro de los límites documentados en el anexo de esta auditoría, incluido el filtro literal deliberadamente excluido de `get_cu_pending_reviews()`. El PR #33, fusionado como `26edde0`, sincronizó el snapshot de tipos con QE2026 y aclaró `docs/DATA-CONTRACTS.md`. Por tanto, la brecha de tipos y la reproducción estructural aislada ya no son pendientes del PR #32. En ese momento permanecían pendientes la decisión sobre historia canónica, la matriz de fingerprints cruzados, la revisión funcional de la diferencia en la RPC y un procedimiento verificable para futuras migraciones. Ninguno de esos merges modificó las 29 entradas históricas de QE2026.

Contradicción detectada para este PR: `docs/ROADMAP.md` todavía describía seis migraciones como baseline reproducible actual y formulaba la conciliación como si sólo faltara registrar la baseline en producción. El replay histórico posterior mostró una brecha estructural y el historial productivo ya contiene esa versión como marcador distinto. La actualización documental posterior, basada en D-030, corrige esa lectura sin reescribir la evidencia histórica ni ejecutar la instrucción obsoleta de D-021.

### Estrategia conservadora aprobada — 2026-09-28

Pedro confirmó conservar intactas las 29 entradas del historial de QE2026 y los diez SQL históricos locales, usar la baseline nueva sólo en proyectos vacíos y preparar futuros cambios como releases SQL individuales y revisados. La decisión se registra en D-030 y se refleja en `README.md`, `docs/ROADMAP.md` y `docs/DATA-CONTRACTS.md`. La aprobación es estratégica y documental: no se ejecutaron `migration repair`, `db push`, SQL remoto mutante, cambios de esquema ni mutaciones de datos. En ese momento quedaban por documentar la matriz de fingerprints cruzados y el tratamiento de los filtros literales; antes de cualquier release siguen pendientes el inventario actualizado, la decisión funcional aplicable y un dry-run que descarte reejecutar SQL antiguo.

### Matriz de huellas y procedimiento condicionado — 2026-09-28

La lectura de detalle confirmó QE2026 (`izbfawwmbilmsrdjaanw`, `ACTIVE_HEALTHY`) antes de consultar únicamente el historial. Se calcularon en el servidor huellas MD5 sobre `supabase_migrations.schema_migrations.statements`, sin devolver el SQL ni consultar filas CRM, y se compararon con los diez archivos locales. La [matriz completa](./MIGRATION-HISTORY-MATRIX.md) contiene las 29 versiones remotas: ocho de diez pares locales/remotos tienen la misma huella tras normalizar comentarios de línea y espacios; las diferencias son la baseline-marker y la allowlist ya conocidas. Dos pares tienen además la misma huella LF sin recortar extremos. Una comprobación adicional que recorta sólo espacios/saltos exteriores reconcilió la revisión textual anterior: siete de los ocho pares esperados son idénticos así; `20260720031715` conserva un comentario local. Ninguna de estas huellas demuestra por sí sola equivalencia semántica o autoriza replay.

El [procedimiento condicionado](./SUPABASE-RELEASE-PROCEDURE.md) fija comprobación doble del proyecto, inventario actualizado, respaldo/recuperación, ensayo aislado, selección demostrable de un único SQL nuevo, autorización específica y verificación posterior. La CLI Supabase no está instalada localmente y no existe aún una nueva migración aprobada; por ello no se ejecutó `db push --dry-run` ni se validó un método de despliegue productivo. Las cuatro versiones locales con timestamps distintos de los remotos impiden presumir que un push convencional elegiría sólo el SQL futuro. No se instaló software ni se ejecutaron migraciones, `migration repair`, DDL/DML o pruebas mutantes en QE2026. Permanecen aparte la revisión de `get_cu_pending_reviews()` y el gate de un release concreto.

Se detectó además una instrucción operativa obsoleta en `docs/RELEASE-CHECKLIST.md` que decía ejecutar `migration repair` si la baseline faltaba. La versión ya figura en QE2026 como marcador no equivalente; el checklist se corrigió para remitir a D-030 y al nuevo procedimiento sin alterar la entrada histórica de D-021.

### Impacto de los filtros de la cola de revisión — 2026-09-28

Se confirmó por detalle del proyecto que la consulta era de sólo lectura sobre QE2026 (`izbfawwmbilmsrdjaanw`). La definición productiva de `get_cu_pending_reviews()` añade dos exclusiones exactas al criterio `status = 'pendiente'`: una por `cu_links.token` y otra por `companies.name`. La baseline estructural conserva la misma selección y ordenación, pero omite ambas exclusiones. No se copiaron ni publicaron los valores literales. La aplicación llama a `admin_get_cu_pending_reviews()`, que invoca esta función después de exigir rol `admin`; por tanto, la diferencia puede afectar la cola que ve un administrador, no sólo una definición SQL sin uso.

Una consulta agregada, sin devolver filas, tokens, nombres ni identificadores, encontró **12 respuestas pendientes** según las uniones de la función: **8** coinciden con la exclusión por token, **8** con la exclusión por nombre y las **8** son las mismas respuestas; quedan **4** visibles. `count(*)` sobre la función productiva confirmó **4**. Este corte no demuestra que las ocho respuestas sean de prueba, que puedan descartarse ni que todas correspondan a un único contacto. Tampoco equivale a una prueba autenticada de la interfaz. La descripción del PRD sobre revisión de respuestas pendientes es más amplia que el comportamiento productivo comprobado; se registra aquí la diferencia, sin reinterpretar todavía el requisito.

**Estado posterior:** Pedro autorizó una revisión agregada mínima y confirmó que las ocho respuestas son del ensayo y deben quedar fuera de la cola real (D-031). Las ocho pertenecen a una empresa y un enlace; el nombre de la empresa contiene una palabra independiente de prueba/demostración. Se crearon entre el 1 y el 19 de julio de 2026, tienen payload no vacío y ninguna figura como revisada. El enlace no tiene fecha de vencimiento. No se devolvieron nombres, correos, tokens, UUID, payloads ni filas individuales. Se conservan los registros y filtros actuales: la decisión de producto no autoriza rechazo, borrado, cambio de RPC o migración y no demuestra paridad funcional de la baseline. Un reemplazo de los filtros exigirá diseño, ensayo aislado, respaldo, recuperación y gate de release propios. Las lecturas agregadas ampliaron el alcance inicial de sólo metadatos del plan de conciliación, primero sin un gate específico y después con autorización expresa; no hubo DDL, DML ni modificación de filas.

### Corrección de vigencia de PRD y roadmap — 2026-09-28

La revisión previa al merge del PR #32 detectó dos contradicciones en las fuentes vivas: `docs/PRD-CRM.md` todavía exigía reconciliar la baseline en el historial productivo antes de otra migración, pese a que D-030 decidió conservar las 29 entradas remotas y los diez SQL locales; y PRD/roadmap seguían presentando la base RBAC como pendiente de publicación compartida. El historial de QE2026 leído para esta auditoría registra el SQL RBAC local bajo `20260925200537`, y la comparación de catálogo documentada arriba observó las 25 políticas esperadas. Pedro aprobó aclarar ambos puntos sin reescribir las notas históricas de D-016, D-021, D-027 o de la validación aislada del 2026-09-24.

Se actualizaron PRD y roadmap para distinguir la **base RBAC observada en QE2026** del resto de gobierno y recuperación aún no implementado, y para reemplazar la instrucción de reparación por los gates prospectivos de D-030. La matriz de huellas ya está documentada; debe actualizarse antes de cada release, no crearse nuevamente. Esta corrección usa la evidencia de historial y catálogo ya registrada, sin nueva prueba autenticada de roles en QE2026, nueva consulta remota, cambio de esquema, datos o despliegue. No autoriza una migración ni acredita la operación futura del método de release.

La revisión final encontró otra contradicción del PRD vivo: aún presentaba la eliminación transaccional de prospectos como disponible y sugería que `admin` podía borrar, aunque la migración RBAC revoca `DELETE` en las tablas CRM y la ejecución de `delete_prospect(uuid)` para `authenticated`; las pruebas contractuales y de interfaz comprueban ese bloqueo. Se corrigió el PRD para presentar el borrado físico como bloqueado para ambos roles y la eliminación lógica/recuperación de D-027 como trabajo futuro, sin modificar la evidencia histórica de la función anterior.

## 27. Validación aislada de la base RBAC de Fase 9 — 2026-09-24

- Se validó la migración `phase_9_rbac_foundation` exclusivamente en `QE RBAC Validation Temp` (`xuqcgcfqzpjuxjnchukb`); producción no recibió SQL, cambios de Auth ni datos.
- La suite mutante pasó 11/11: sesión anónima denegada, identidad externa sin filas, contexto de rol, trabajo comercial de `member`, denegación de enlaces/revisión/borrado, transiciones administrativas terminales, cola y conciliación de maestros, conversión idempotente y bloqueo de borrado físico para ambos roles.
- `src/lib/database.types.ts` se regeneró desde el proyecto temporal tras comprobar la migración y conserva los contratos `admin_*` y `get_crm_session_context`.
- Los fixtures creados durante la prueba se eliminaron por marcas sintéticas; la comprobación final devolvió cero empresas, contactos, enlaces, respuestas, listas y prospectos de prueba. Las tres cuentas sintéticas y sus membresías también se eliminaron; el proyecto temporal terminó pausado.
- Los avisos de advisor se revisaron: los formularios públicos por token y los wrappers `admin_*` son `SECURITY DEFINER` intencionales. Los wrappers verifican el rol en backend; la protección de contraseñas filtradas y las tablas privadas sin política pública continúan como avisos conocidos.
- El SQL de reversión de RBAC se ensayó en el mismo proyecto temporal y la migración se reaplicó sin errores; el procedimiento queda en [`PHASE-9-RBAC-ROLLBACK.md`](./PHASE-9-RBAC-ROLLBACK.md).
- Esta evidencia cubre sólo la base RBAC. Auditoría de negocio, eliminación lógica/restauración, administración de membresías y el nuevo ciclo público de enlaces siguen fuera de esta entrega.

## Anexo — Sincronización local de tipos con QE2026 (2026-09-25)

En la rama `codex/supabase-types-qe2026`, creada desde `origin/main` en `14c77ca`, se generó de nuevo y en modo de solo lectura el contrato TypeScript de QE2026 (`izbfawwmbilmsrdjaanw`). El archivo `src/lib/database.types.ts` quedó idéntico a la salida completa del generador tras normalizar CRLF/LF (914 líneas). El diff frente al snapshot anterior de 882 líneas se limita a `campaign_pilot_recipients.batch_key` en Row/Insert/Update, la cardinalidad de `campaign_pilot_recipients_link_id_fkey`, la firma y el retorno de `claim_campaign_batch`, y `batch_key` en el retorno de `claim_campaign_pilot_batch`. Los tipos RBAC preexistentes no cambiaron.

El catálogo confirmó `batch_key text NOT NULL`, unicidades compuestas `(batch_key, link_id)` y `(batch_key, sequence)`, y `claim_campaign_batch(p_sent_by uuid, p_batch_key text, p_expected_count integer)`. No se leyeron filas, se invocaron RPC de negocio ni se cambió Supabase. Pasaron `pnpm typecheck`, 41/41 pruebas y `pnpm build` con 11 rutas. `next-env.d.ts` generado por el build se retiró del diff. La actualización de tipos no concilia por sí misma el historial remoto ni demuestra reproducibilidad del esquema desde los diez archivos locales; ese trabajo permanece separado en el PR documental #32.

Reconciliación del 2026-09-28: después del merge del PR #34 (`3293825`), Pedro aprobó aclarar en `docs/DATA-CONTRACTS.md` que la cadena histórica de migraciones continúa sin conciliación productiva, mientras la baseline estructural separada sí fue reproducida y comparada en proyectos temporales vacíos. El PR #33 no promueve esa baseline a migración ni modifica Supabase; conserva el snapshot de tipos generado sin ediciones manuales. Sobre la rama reconciliada pasaron typecheck, 46/46 pruebas y build de 11 rutas.

## 26. Cierre documental de la Fase 9, Etapa 2 — 2026-07-21

- El PR #26 publicó la especificación aprobada de gobierno y recuperación junto con el primer plan independiente de RBAC.
- La especificación se reconcilió con su estado integrado en `main`; `docs/PRD-CRM.md` registra el contrato aprobado, `docs/DECISIONS.md` incorpora `D-027` y `docs/ROADMAP.md` marca la Etapa 2 como cerrada documentalmente.
- Los criterios `P9-RBAC-01..03`, `P9-AUD-01..03` y `P9-CU-01..03` quedan aceptados como contrato funcional, no como comportamiento implementado ni como cobertura automatizada completa.
- Las decisiones retiradas del bloque pendiente son la separación `admin`/`member`, el contrato de auditoría y recuperación, y la semántica de enlaces y respuestas públicas.
- El cierre no modificó código, configuración, dependencias, Supabase, esquema, RLS, Auth, RPC, Edge Functions, secretos ni datos.
- El plan RBAC permanece sin ejecutar. Auditoría, membresías, recuperación y ciclo público necesitan planes propios; toda implementación o migración conserva aprobación, reversión y pruebas aisladas.

## 25. Cierre documental de la Fase 9, Etapa 1 — 2026-07-21

- El PR #23 publicó la especificación aprobada del contrato comercial y el PR #24 reconcilió su estado y baseline después del merge.
- `docs/PRD-CRM.md` registra como aprobados el workflow, los campos por operación y las reglas de duplicados y conversión; esos tres puntos dejan de figurar como decisiones pendientes.
- `docs/DECISIONS.md` incorpora `D-026` y `docs/ROADMAP.md` marca la Etapa 1 como cerrada documentalmente.
- Los criterios `P9-WF-01..03`, `P9-FLD-01..02` y `P9-CONV-01..03` quedan aceptados como contrato funcional, no como comportamiento implementado ni como cobertura automatizada completa.
- El cierre no modificó código, configuración, dependencias, Supabase, esquema, RLS, Auth, RPC, Edge Functions, secretos ni datos.
- Cualquier implementación, migración o retiro de compatibilidad conserva un gate separado con autorización, reversión y pruebas aisladas.

## 24. Aprobación completa y reconciliación de maestros — 2026-07-21

- La aprobación se amplió para aplicar razón social, NIT, dirección, contacto principal, celular, fijo y segundo contacto opcional dentro de una sola transacción.
- La selección del contacto principal quedó determinística y prioriza el correo destinatario del enlace, `is_primary`, prioridad y antigüedad.
- Las aprobaciones con cambios generan estado `pendiente` de maestros; `Hoja1` y `contactos_base` deben verificarse antes de marcar `sincronizado`.
- La interfaz muestra todos los campos del segundo contacto antes de aprobar y añade la vista **Pendiente maestros**.
- El formulario público no recibe credenciales de Google ni escribe directamente en las hojas.
- La migración compiló y el E2E transaccional aislado verificó actualización, segundo contacto, reintento idempotente, cola, cierre y `ROLLBACK` con cero fixtures persistidos; el proyecto temporal terminó `INACTIVE`.
- Los advisors no detectaron vulnerabilidades nuevas ni llaves foráneas nuevas sin índice.

## 22. Cobertura controlada de campaña — 2026-07-21

- Se separó el contenido fijo del correo interno en un módulo puro y se añadieron contratos automáticos para remitente, único destinatario interno, asunto, token sintético y aliases del secret.
- Se añadió un smoke de campaña no mutante: carga de rutas, lectura del token sintético, rechazo del token inexistente y rechazo de la Edge Function sin autenticación.
- Se añadió un E2E para entorno Supabase desechable: fixture `.invalid`, precarga pública, envío de respuesta, revisión, aprobación y limpieza final.
- Los runners mutantes bloquean explícitamente el proyecto productivo `izbfawwmbilmsrdjaanw`; no se añadieron secretos, destinatarios de clientes ni automatización masiva.
- La entrega real en Gmail continúa siendo un gate interno manual; no se almacenan credenciales personales ni se automatiza el acceso a la bandeja.

## 1. Alcance y método

Auditoría local, de solo lectura sobre código y configuración, realizada antes de crear estos documentos. No incluyó conexión a Supabase, inspección de datos, ejecución de flujos que mutan registros ni verificación del despliegue.

Fecha de corte: 2026-07-19.

## 2. Estado de Git verificado

- Repositorio: `C:\Users\pedro\Documents\GitHub\QE`
- Rama inicial: `feature/crm-ui-v1`
- Estado inicial: limpio; sin cambios locales pendientes
- Rama de trabajo documental: `main`
- Actualización: fast-forward desde `5f37263` hasta `ecc2704`
- Seguimiento: `main...origin/main`, sin divergencia observada después del pull
- Commit más reciente: `ecc2704c7c0a9e2da3f7f6c1d546b72bb0d644f3`
- Autor: `pedrogiraldo-1979 <pedro.giraldo@gmail.com>`
- Fecha del commit: `2026-07-18T22:59:56-04:00`
- Asunto: `Add authenticated ZeptoMail internal test (#12)`

## 3. Stack observado

- Next.js `^16.1.6` con App Router
- React / React DOM `^19.2.4`
- TypeScript `^5.7.2`, modo estricto
- Supabase JS `^2.75.0`
- Tailwind/PostCSS configurado como dependencias
- Lucide React para iconografía

Scripts disponibles: `dev`, `build`, `start` y `typecheck`.

## 4. Estructura actual

```text
QE/
├── src/
│   ├── app/
│   │   ├── page.tsx
│   │   ├── layout.tsx
│   │   ├── globals.css
│   │   ├── actualizar-datos/
│   │   ├── agregar/
│   │   ├── contactos/nuevo/
│   │   ├── prospectos/
│   │   │   ├── [listId]/
│   │   │   ├── limpieza/
│   │   │   └── nuevo/
│   │   └── prueba-correo/
│   ├── components/
│   └── lib/
├── supabase/
│   └── functions/send-internal-update-test/
├── page.tsx                 # posible duplicado heredado
├── layout.tsx               # posible duplicado heredado
├── globals.css              # posible duplicado heredado
├── supabase.ts              # posible duplicado heredado
├── types.ts                 # posible duplicado heredado
├── package.json
├── tsconfig.json
└── README.md
```

Las carpetas locales `.next/` y `node_modules/` existen, están ignoradas y no forman parte del inventario de código rastreado.

## 5. Rutas observadas

| Ruta | Propósito inferido |
| --- | --- |
| `/` | CRM principal, autenticación, empresas, contactos, actividades, prospectos y revisiones |
| `/agregar` | Alta de empresa/contacto y puente de alta de actividad |
| `/contactos/nuevo` | Alta de contacto |
| `/prospectos` | Listas de prospectos y métricas |
| `/prospectos/nuevo` | Alta de prospecto |
| `/prospectos/[listId]` | Gestión detallada de una lista |
| `/prospectos/limpieza` | Eliminación controlada de prospectos/contactos |
| `/actualizar-datos` | Formulario externo basado en token |
| `/prueba-correo` | Prueba interna autenticada de ZeptoMail |

El propósito es inferido del código y debe validarse con producto.

## 6. Acceso a datos observado

El frontend consulta o muta directamente:

- `companies`
- `contacts`
- `activities`
- `prospect_lists`
- `prospects`
- `prospect_contacts`
- `prospect_activities`

También usa Supabase Auth, Functions y RPC. Se observaron consultas con `select("*")`, consultas con listas explícitas de columnas y límites fijos de 500/600 registros en algunos componentes.

No se verificó:

- esquema real ni restricciones;
- políticas RLS;
- índices o rendimiento;
- contratos y permisos de RPC;
- configuración remota de Auth;
- secretos o despliegue de Edge Functions;
- calidad o volumen de datos.

## 7. Hallazgos

### A-001 — Duplicados estructurales en raíz

Se encontraron cinco pares con hashes y tamaños distintos:

| Raíz | Ubicación bajo `src/` | Tamaño raíz | Tamaño `src/` |
| --- | --- | ---: | ---: |
| `page.tsx` | `src/app/page.tsx` | 24,540 B | 92,137 B |
| `layout.tsx` | `src/app/layout.tsx` | 402 B | 1,723 B |
| `globals.css` | `src/app/globals.css` | 1,789 B | 21,131 B |
| `supabase.ts` | `src/lib/supabase.ts` | 637 B | 766 B |
| `types.ts` | `src/lib/types.ts` | 2,651 B | 3,551 B |

Evidencia a favor de `src/`: el alias `@/*` resuelve a `./src/*`, las rutas están bajo `src/app` y las importaciones encontradas apuntan a `@/lib`. Aun así, no se autoriza retirar los archivos raíz hasta completar la verificación propuesta en `ROADMAP.md`.

Riesgo: edición accidental de una copia inactiva o pérdida de diferencias todavía útiles.

### A-002 — Páginas y estilos de gran tamaño

Archivos destacados por líneas aproximadas:

- `src/app/page.tsx`: 2,209
- `src/app/globals.css`: 1,092
- `src/app/prospectos/[listId]/page.tsx`: 996
- `src/app/agregar/page.tsx`: 517
- `src/app/contactos/nuevo/page.tsx`: 460

Riesgo: alto acoplamiento, revisiones difíciles y regresiones al modificar flujos no relacionados.

### A-003 — Lógica concentrada en componentes cliente

Las rutas principales y varios componentes usan `use client` y combinan autenticación, carga de datos, mutaciones, estado y presentación. Algunos componentes puente manipulan el DOM mediante `document.querySelectorAll`.

Riesgo: comportamiento frágil ante cambios de markup, dificultad para probar y mayor carga en el cliente.

### A-004 — Contratos TypeScript manuales y divergentes

`types.ts` y `src/lib/types.ts` difieren. Los tipos observados son manuales y no hay evidencia local de generación desde Supabase.

Riesgo: desalineación silenciosa entre interfaz, consultas y esquema remoto.

### A-005 — Acceso directo y repetido a Supabase

La creación del cliente está centralizada en `src/lib/supabase.ts`, pero las consultas y mutaciones están repartidas entre páginas y componentes. Se repiten patrones de sesión y autenticación.

Riesgo: manejo inconsistente de errores, permisos y estados de carga; cambios de contrato distribuidos.

### A-006 — Operaciones destructivas desde la interfaz

Las vistas de limpieza y detalle contienen eliminaciones de `prospect_contacts` y `prospects`.

Riesgo: pérdida de datos si confirmaciones, RLS, auditoría o recuperación son insuficientes. No se ejecutaron estas operaciones.

### A-007 — Reproducibilidad no cerrada

No se observó un lockfile rastreado ni scripts de pruebas automatizadas en `package.json`.

Riesgo: resolución variable de dependencias y ausencia de una red de seguridad automatizada.

### A-008 — README parcialmente desactualizado

El README describe principalmente `companies`, `contacts` y `activities`, mientras el código actual incluye prospección, actualización externa y prueba de correo. Además, el texto leído en la consola mostró caracteres mojibake para acentos.

Riesgo: onboarding incompleto y posibles problemas de codificación o visualización que deben comprobarse sin reescribir el archivo todavía.

### A-009 — Configuración y seguridad

Aspectos positivos observados:

- `.env`, `.env.local` y variantes están ignoradas;
- el README advierte no usar `service_role` en el cliente;
- el token de ZeptoMail se mantiene previsto como secreto de Edge Function;
- `src/lib/supabase.ts` evita fallar durante render del servidor cuando faltan variables y usa placeholders solo allí.

Pendiente: validar que las restricciones de usuario, destinatario, RLS y RPC estén efectivamente aplicadas en el backend desplegado.

### A-010 — Dos modelos de estado de prospecto conviven en la aplicación

Prioridad: alta.

Estado posterior a Fase 2: mitigado en frontend. Existe un contrato canónico y una normalización compartida de valores heredados. Falta verificar datos y esquema remoto.

La vista heredada de `src/app/page.tsx` usa estados como `contactado`, `calificado`, `cotizado` y `convertido`. El módulo nuevo de prospectos usa `por_revisar`, `ok_prospecto`, `cliente_actual_excluir`, `sin_contacto`, `contacto_pendiente` y `convertido_cliente`.

También conviven dos nombres de empresa prospecto:

- la vista heredada consulta, ordena y representa `prospect.name`;
- el módulo nuevo crea y representa `prospect.company_name`;
- `src/lib/types.ts` exige ambos campos y declara el bloque antiguo como compatibilidad heredada;
- las respuestas de Supabase se convierten mediante type assertions, sin validar su forma en runtime.

Impacto posible:

- prospectos nuevos invisibles o incompletos en la vista heredada;
- una consulta por la columna `name` puede fallar si el esquema actual solo conserva `company_name`;
- la conversión escribe `convertido`, mientras el módulo nuevo normaliza ese valor a `convertido_cliente`;
- la guarda contra reconversión de la vista heredada compara contra `convertido`, pero su propia función de normalización usa la lista nueva, que no contiene ese valor. Tras recargar, podría no reconocer una conversión previa.

Acción recomendada: acordar un contrato y una máquina de estados canónicos antes de modificar el flujo de conversión.

### A-011 — Mutaciones multietapa sin atomicidad

Prioridad: alta.

Se observaron secuencias donde una segunda operación puede fallar después de confirmar la primera:

- conversión de prospecto: inserta `companies` y después actualiza `prospects`;
- eliminación de prospecto: elimina `prospect_contacts` y después elimina `prospects`;
- alta conjunta: crea `companies` y después intenta crear el contacto principal.

La interfaz informa algunos fallos parciales, pero no existe rollback local. En conversión, un fallo del segundo paso puede dejar una empresa huérfana y permitir reintentos que creen duplicados. En eliminación, puede desaparecer primero la información de contactos aunque el prospecto permanezca.

Acción recomendada: definir operaciones transaccionales/idempotentes del lado de base de datos o una estrategia explícita de compensación. Esto requiere autorización separada para Supabase.

### A-012 — Bridges internos montados globalmente, incluso en rutas públicas

Prioridad: alta para aislamiento y media para rendimiento.

Estado posterior a Fase 2: mitigado en frontend. Los bridges usan carga dinámica y solo se montan en `/`, `/agregar` o `/contactos/nuevo`; el smoke del build confirmó que `/actualizar-datos` no descarga sus módulos.

`src/app/layout.tsx` monta ocho componentes bridge para todas las rutas, incluidas `/actualizar-datos` y `/prueba-correo`. Los manifests del build confirman que esos componentes forman parte de la ruta pública. En particular, `AddContactFromDetail`:

- consulta `companies` inmediatamente al montar;
- instala un `MutationObserver` sobre todo `document.body`;
- mantiene un intervalo cada 800 ms;
- se ejecuta aunque no exista un panel interno de cliente.

Con RLS correcto, la consulta anónima debería ser rechazada; con una política demasiado amplia podría exponer empresas en una ruta pública. Incluso cuando no expone datos, genera trabajo y tráfico innecesarios. Otros bridges también registran observers, listeners o portales globales, aunque varios difieren sus consultas hasta detectar una vista activa.

Acción recomendada: separar layouts público e interno o montar cada extensión dentro de la ruta/componente propietario. Validar RLS antes de confiar en el cliente como control de seguridad.

### A-013 — Fuente canónica confirmada por el build

Prioridad: decisión pendiente, riesgo de ejecución bajo.

Los source maps del build de producción contienen `src/app`, `src/components` y `src/lib`. No contienen los cinco duplicados de raíz. El manifest generó todas las rutas desde `src/app`.

Conclusión técnica: en la configuración local inspeccionada, `src/` es la fuente activa de la aplicación. Los archivos raíz siguen incluidos por el patrón amplio de TypeScript y por ello pueden afectar typecheck, pero no generan rutas ni módulos del bundle observado.

La eliminación continúa bloqueada hasta recibir aprobación explícita y comprobar que el despliegue usa la misma raíz/configuración.

### A-014 — Versiones instaladas sin bloqueo

Prioridad: alta para reproducibilidad.

Estado posterior a Fase 2: resuelto localmente con `packageManager`, `.nvmrc` y `pnpm-lock.yaml`. Falta validar una instalación limpia en CI.

La instalación local usa estructura de pnpm, pero el repositorio no declara `packageManager` ni rastrea lockfile. Las versiones instaladas difieren de los mínimos declarados:

| Paquete | Declarado | Instalado |
| --- | --- | --- |
| Next.js | `^16.1.6` | `16.2.10` |
| React / React DOM | `^19.2.4` | `19.2.7` |
| Supabase JS | `^2.75.0` | `2.110.0` |
| TypeScript | `^5.7.2` | `5.9.3` |
| Tailwind CSS | `^4.1.0` | `4.3.2` |

El build con Next `16.2.10` reescribió automáticamente `next-env.d.ts`; el archivo fue restaurado al hash exacto de Git después de la prueba. Esto es evidencia adicional de que distintas instalaciones pueden producir diffs y comportamiento diferentes.

Acción recomendada: elegir gestor, fijar versión de runtime y generar un lockfile en un cambio aprobado.

### A-015 — Baseline automatizado insuficiente

Prioridad: alta antes de una reorganización amplia.

Estado posterior a Fase 2: parcialmente mitigado con seis pruebas puras y script `pnpm test`. Siguen pendientes lint, integración, end-to-end y CI.

## 7.1 Estabilización Fase 2 ejecutada

Cambios locales realizados, sin tocar Supabase ni datos:

- `src/` registrado como fuente canónica;
- pnpm y Node declarados, con lockfile proveniente de la instalación verificada;
- máquina de estados de prospectos tipada y normalización heredada centralizada;
- vista principal alineada con `company_name` y `convertido_cliente`;
- protección contra reconversión por estado o `converted_company_id`;
- bridges cargados dinámicamente según la ruta;
- consulta de empresas de `AddContactFromDetail` diferida hasta existir un panel aplicable;
- sesión CRM centralizada en un hook compartido;
- seis pruebas puras añadidas.

Verificación:

- typecheck: aprobado;
- pruebas: 6/6 aprobadas;
- build: aprobado, 10/10 páginas generadas;
- ruta pública: scripts iniciales sin módulos de bridges internos.

No existen scripts ni archivos observados para lint, pruebas unitarias, integración o end-to-end, y no se observó configuración de CI. TypeScript detecta errores estructurales, pero no las inconsistencias semánticas descritas arriba ni fallos parciales de mutaciones.

Acción recomendada: añadir primero pruebas puras para normalización/estados y contratos; después cubrir autenticación y mutaciones contra un entorno de datos controlado.

## 8. Priorización sugerida

| Prioridad | Tema | Acción documental/técnica siguiente |
| --- | --- | --- |
| Alta | Fuente canónica y duplicados | Baseline de build/rutas; presentar comparación y pedir aprobación |
| Alta | Seguridad y operaciones destructivas | Revisar contratos y entorno, sin mutar datos |
| Alta | Reproducibilidad | Elegir gestor, lockfile y checks mínimos |
| Media | Páginas grandes y bridges DOM | Diseñar extracción incremental por dominio |
| Media | Tipos y acceso a datos | Verificar esquema y centralizar contratos con autorización |
| Media | README y codificación | Actualizar después de aprobar alcance y estructura |
| Baja | Consolidación de estilos | Abordar después de fijar baseline visual |

## 9. Plan antes de tocar duplicados

1. Confirmar que `main` continúa limpia salvo por estos documentos.
2. Ejecutar typecheck y build en una fase autorizada.
3. Verificar rutas locales y artefactos de despliegue.
4. Comparar cada par por funcionalidad e historial, no solo por tamaño.
5. Presentar qué se conserva, qué se integra y qué se propone retirar.
6. Recibir aprobación explícita.
7. Aplicar cambios en commits separados y reversibles.

## 10. Declaración de no intervención documental

Durante la fase documental inicial no se modificó código funcional, configuración de Supabase, Edge Functions, secretos ni datos. La Fase 2 fue autorizada después y sus cambios se registran en la sección 13. No se borró ni movió ningún archivo duplicado.

## 11. Baseline técnico ejecutado

Fecha: 2026-07-19.

Verificaciones completadas:

- TypeScript: aprobado con `tsc --noEmit`, sin errores.
- Build de producción: aprobado con Next.js `16.2.10` y Turbopack.
- Generación estática: 10 de 10 páginas generadas.
- Rutas estáticas confirmadas: `/`, `/actualizar-datos`, `/agregar`, `/contactos/nuevo`, `/prospectos`, `/prospectos/limpieza`, `/prospectos/nuevo` y `/prueba-correo`.
- Ruta dinámica confirmada: `/prospectos/[listId]`.
- Smoke HTTP local: todas las rutas inventariadas respondieron `200`; una ruta inexistente respondió `404`.
- Source maps/manifests: confirman que el bundle usa `src/`.
- Codificación: documentos y README son UTF-8 válidos; el mojibake observado fue una limitación de visualización de PowerShell.

Limitaciones:

- no se hidrató ni navegó la UI en un navegador porque no existe `.env.local` y usar los valores públicos de `.env.example` habría conectado con el backend remoto;
- no se inició sesión ni se inspeccionaron datos;
- no se invocaron RPC, Auth, Edge Functions ni ZeptoMail;
- no se validaron RLS, esquema, transacciones ni despliegue remoto;
- el smoke HTTP confirma entrega de HTML, no comportamiento funcional cliente.

## 12. Conclusión y orden recomendado

El repositorio compila y sus rutas base se generan, pero todavía no es seguro iniciar una reorganización extensa. El orden recomendado es:

1. aprobar `src/` como fuente canónica y decidir el tratamiento separado de duplicados;
2. cerrar reproducibilidad con gestor, runtime y lockfile;
3. unificar contrato/campos/estados de prospectos y proteger la conversión contra duplicados;
4. aislar rutas públicas de bridges internos y verificar RLS;
5. volver atómicas o idempotentes las mutaciones críticas;
6. crear una red mínima de pruebas;
7. modularizar páginas, acceso a datos y estilos;
8. verificar visual y funcionalmente con un entorno de datos controlado.

## 13. Auditoría y estabilización remota de Supabase

Fecha: 2026-07-19. Proyecto verificado: `QE2026` (`izbfawwmbilmsrdjaanw`), PostgreSQL 17, estado saludable.

Inventario observado antes y después de las migraciones, sin cambios en los conteos:

- 83 empresas y 83 contactos;
- 2 actividades CRM;
- 220 prospectos, todos con estado legado `por_validar` y ninguno enlazado todavía a `converted_company_id`;
- 0 contactos de prospecto y 80 actividades de prospecto;
- 3 listas, 83 enlaces de actualización y 8 respuestas.

Hallazgos y mitigaciones:

- RLS está habilitado en las nueve tablas expuestas, pero cada política permite todas las filas a cualquier usuario `authenticated`. No se modificó porque falta un modelo de ownership/roles.
- `approve_cu_response`, `reject_cu_response` y `get_cu_pending_reviews` eran ejecutables por `anon` como `SECURITY DEFINER`. Ahora son `SECURITY INVOKER`, sin privilegio `PUBLIC`/`anon` y solo para `authenticated`.
- `get_cu_form` y `submit_cu_form` permanecen públicas por diseño de token, con `PUBLIC` revocado, `search_path` vacío y concesiones explícitas. El envío ahora exige token activo/no vencido, objeto JSON y máximo 32 KB.
- `convert_prospect_to_company` bloquea la fila, devuelve la empresa ya enlazada en reintentos e inserta/actualiza dentro de una sola transacción.
- `delete_prospect` elimina una sola fila y deja que las claves foráneas `ON DELETE CASCADE` retiren contactos/actividades en la misma transacción.
- Se añadieron índices para las nueve claves foráneas reportadas; el advisor ya no reporta claves foráneas sin índice.
- La protección de contraseñas filtradas sigue deshabilitada y requiere configuración de Auth.

Migraciones remotas y locales:

- `20260720001733_phase_2_stabilization.sql`;
- `20260720002112_public_form_guardrails.sql`.

Verificación posterior:

- permisos efectivos de las siete RPC auditadas comprobados;
- conteos productivos invariantes; no se invocaron RPC que mutan datos;
- typecheck aprobado;
- pruebas puras 6/6;
- build de producción aprobado, 10/10 páginas.

El riesgo de acceso para cualquier usuario autenticado quedó resuelto mediante allowlist privada. Riesgos abiertos: los roles `admin` y `member` todavía comparten CRUD; la protección de contraseñas filtradas sigue deshabilitada; y queda pendiente decidir una eventual migración de `por_validar` a `por_revisar`, actualmente normalizado solo en frontend.

## 14. Modelo de autorización aplicado

- Miembros activos: Pedro (`admin`) y Ventas (`member`).
- Fuente de autorización: `private.crm_authorized_users`, con referencia a `auth.users`, estado activo y borrado en cascada si se elimina la cuenta Auth.
- Políticas: las nueve tablas CRM requieren `private.is_crm_authorized()` en `USING` y `WITH CHECK`.
- Privilegios: `authenticated` conserva únicamente `SELECT`, `INSERT`, `UPDATE` y `DELETE`; `anon` no tiene acceso directo; `TRUNCATE`, `TRIGGER` y `REFERENCES` fueron retirados de los roles cliente.
- Superficie pública: `get_cu_form` y `submit_cu_form` siguen siendo las únicas operaciones anónimas deliberadas y no conceden acceso directo a tablas.
- Interfaz: `useCrmSession` consulta `is_crm_authorized`; una cuenta ajena a la allowlist recibe un mensaje explícito y se cierra su sesión.
- Advisor: desaparecieron las nueve alertas de políticas RLS siempre verdaderas. Permanecen las advertencias esperadas por las dos funciones públicas con `SECURITY DEFINER`, la protección de contraseñas filtradas y avisos informativos de índices sin uso reciente.

Pruebas de solo lectura:

- Pedro: autorizado; 83 empresas, 220 prospectos y 8 respuestas visibles.
- Ventas: autorizado; 83 empresas, 220 prospectos y 8 respuestas visibles.
- UUID externo: no autorizado; cero filas visibles.
- `anon`: consulta directa a `companies` rechazada con código `42501`.
- token público inexistente: respuesta nula, sin exposición de datos.

## 15. Auditoría de duplicados — Fase 3

La comparación completa está en `docs/PHASE-3-DUPLICATES.md`.

Conclusiones:

- los archivos raíz `page.tsx`, `layout.tsx`, `globals.css`, `supabase.ts` y `types.ts` no generan rutas ni aparecen en source maps;
- antes del retiro, los cuatro archivos TypeScript raíz eran incluidos innecesariamente por el patrón amplio de `tsconfig.json`, aunque no formaban parte del runtime;
- `page.tsx` raíz quedó congelado en `d390f5e`; sus 14 funciones tienen equivalente nominal en `src/app/page.tsx`, que contiene 65 funciones y los flujos posteriores;
- `layout.tsx` raíz no contiene bridges ni hojas de estilo posteriores;
- `.card` es el único selector simple exclusivo de `globals.css` raíz y solo es usado por `page.tsx` raíz;
- `supabase.ts` raíz no tiene consumidores y carece del fallback seguro de render de servidor;
- `types.ts` raíz conserva estados heredados y no contiene listas/contactos de prospectos; no tiene consumidores;
- no existe contenido que deba migrarse desde raíz hacia `src/`.

Evidencia de build y despliegue:

- el manifest local genera diez páginas desde `src/app`;
- referencias de source maps: cero para los cinco archivos raíz y referencias positivas para los cuatro equivalentes TypeScript de `src/`;
- Vercel identifica el proyecto `qe` como Next.js, Node 24, conectado a `main`;
- la producción previa `READY` corresponde a `ecc2704` y la URL pública entrega el texto de sesión de la variante canónica;
- el deployment de `957ba5e` falló antes del build, durante instalación de pnpm, con `ERR_PNPM_IGNORED_BUILDS` para `sharp@0.34.5`;
- la producción continúa sirviendo el deployment anterior y el fallo no guarda relación con los duplicados;
- se añadió `pnpm-workspace.yaml` con `allowBuilds: { sharp: true }`, el permiso mínimo compatible con pnpm 11;
- con esa configuración, la instalación ejecutó el instalador de `sharp` y pasaron typecheck, 6/6 pruebas y el build local de 10 rutas;
- el checkpoint `f7dff54` produjo el deployment de producción `dpl_AtBieAF6GGuzDNJkPA11wzK1zvga` en estado `READY`;
- `https://qe-chi.vercel.app` respondió `200`, mostró la variante canónica y no se detectaron errores de runtime en la hora posterior al deployment.

Ejecución autorizada:

- Pedro autorizó explícitamente eliminar los cinco archivos inventariados;
- se retiraron juntos `page.tsx`, `layout.tsx`, `globals.css`, `supabase.ts` y `types.ts` de la raíz;
- no se modificó `src/`, Supabase ni datos;
- `tsc --listFilesOnly` confirmó que las cuatro copias TS/TSX ya no forman parte del typecheck;
- pasaron typecheck, 6/6 pruebas y el build de las mismas 10 rutas;
- el manifest mantuvo el baseline y los source maps conservaron referencias a `src/` sin referencias a las copias eliminadas.

Decisión operativa: Fase 3 completada localmente; el commit estructural debe validarse en producción antes de cerrar la entrega remota.

## 16. Modularización de interfaz — Fase 4

Fecha: 2026-07-19.

Baseline inicial:

- `src/app/page.tsx`: 2.375 líneas;
- lógica de vista, calidad, filtros, formatters, carga, mutaciones y tablas coexistían en la misma ruta;
- `CrmClientBridges` montaba ocho extensiones dinámicas en `/`.

Corte estructural ejecutado:

- `src/features/crm/dashboardModel.ts` concentra tipos de vista, etiquetas, formatters, filtros, calidad y selección de próxima actividad;
- `src/hooks/useCrmDashboardData.ts` concentra las cinco lecturas paralelas del dashboard y la lectura/aprobación/rechazo de respuestas, conservando los nombres de tablas y RPC;
- `src/components/crm/` contiene vistas nombradas separadas para inicio, métricas, navegación, empresas, contactos, actividades, prospectos, calidad y respuestas;
- `src/app/page.tsx` quedó en 1.498 líneas, una reducción de 877 líneas (36,9 %);
- `GlobalTopbarAddAction`, `AddContactFromDetail` y `ProspectingRouteBridge` fueron retirados; botón Agregar, enlace contextual de contacto y navegación usan React/Next directamente;
- la selección de próxima actividad dejó de ordenar en sitio el arreglo recibido y ahora preserva el orden fuente;
- se añadieron cinco pruebas puras para estados de cliente, próxima actividad, vencimiento, calidad de contacto, enlaces y respuestas.

Fuera de alcance y sin cambios:

- esquema, RLS, Auth, Edge Functions, secretos y datos de Supabase;
- nombres de tablas, columnas y RPC usados por el frontend;
- cinco bridges complejos que dependen de portales, workbenches o decoración DOM;
- archivos CSS y parches visuales, pendientes de una comparación autenticada.

Verificación local completada: typecheck aprobado, 11/11 pruebas aprobadas, build de las mismas 10 rutas y smoke HTTP `200` en 7 rutas representativas. La verificación remota se ejecutará al publicar el commit de Fase 4.

## 17. Contratos y capa de datos — Fase 5

Fecha: 2026-07-19. Autorización: Pedro indicó continuar después del cierre de Fase 4 y del aviso explícito de que Fase 5 incluía inspección controlada de Supabase.

Baseline remoto de solo lectura:

- proyecto `QE2026` saludable, PostgreSQL `17.6.1.127` y PostgREST `14.5`;
- nueve tablas públicas con RLS y los mismos conteos registrados en Fase 2;
- ocho RPC públicas tipadas y una función privada de autorización;
- Edge Function `send-internal-update-test` activa, versión 2 y `verify_jwt = true`;
- `authenticated` conserva CRUD explícito sobre las nueve tablas; `anon` no conserva grants directos;
- las nueve políticas públicas exigen la allowlist en `USING` y `WITH CHECK`.

Desalineación encontrada y corregida:

- `approve_cu_response` y `reject_cu_response` reciben `p_response_id`;
- el frontend enviaba `response_id`, diferencia que los tipos manuales no detectaban;
- el cliente ahora usa el contrato generado y envía el argumento correcto.

Cambio remoto aplicado:

- migración `20260720031715_guard_customer_response_transitions.sql`;
- `reject_cu_response` sólo actualiza filas con estado `pendiente`;
- `anon` continúa sin `EXECUTE`; `authenticated` conserva `EXECUTE`;
- no se invocó la RPC ni se modificaron datos: los conteos posteriores siguen en 8 respuestas, todas pendientes.

Capa local:

- `src/lib/database.types.ts` generado desde el esquema remoto;
- cliente `SupabaseClient<Database>` centralizado;
- tipos de entidad derivados del contrato generado;
- consultas amplias sustituidas por columnas explícitas compartidas;
- dashboard/RPC de revisión movidos a `crmDashboardRepository`;
- límites de referencia y workbench nombrados y documentados.

Decisión de no intervención sobre datos: las ocho respuestas existentes corresponden a un único enlace duplicado de prueba. No se añadió una restricción única ni se cambió `is_active`/`responded_at`, porque eso requiere definir si el formulario admite reenvíos y autorizar una limpieza separada.

Advisors posteriores: sin nuevas alertas. Permanecen las advertencias deliberadas de las dos RPC públicas por token, la protección de contraseñas filtradas deshabilitada y el aviso informativo de RLS sin política sobre la tabla privada sin grants de cliente.

Verificación local: typecheck aprobado, 11/11 pruebas aprobadas, build de 10 rutas y smoke HTTP `200` en 7 rutas representativas. El deployment se verificará después de publicar el commit.

## 18. Calidad y operación — Fase 6

Fecha: 2026-07-19. Alcance autorizado: calidad, CI, verificación no mutante y operación; sin cambios funcionales, de esquema, RLS, Edge Functions o datos.

Red de seguridad añadida:

- cuatro pruebas de contrato elevan el total de 11 a 15;
- se comprueban las nueve tablas y ocho RPC del contrato generado;
- el árbol `src/` no puede reintroducir `select("*")` sin romper CI;
- el repositorio de revisión debe conservar `p_response_id`;
- la migración de rechazo debe conservar el estado origen `pendiente`, revocar ejecución amplia y concederla sólo a `authenticated`;
- `scripts/smoke.mjs` comprueba ocho rutas `200`, la declaración `lang="es"`, un documento HTML y una ruta inexistente `404`;
- `.github/workflows/ci.yml` instala desde el lockfile y ejecuta typecheck, pruebas, build y smoke.

Hallazgo de verificación corregido en el procedimiento:

- un primer build sin variables públicas entregó HTML `200`, pero el navegador falló al hidratar con `Missing Supabase env vars`;
- reiniciar el servidor con variables no reparó ese bundle, porque `NEXT_PUBLIC_` se incorpora durante el build;
- al recompilar con los valores públicos ya versionados en `.env.example`, el login hidrató correctamente y una pestaña limpia no registró warnings ni errores;
- CI declara esos dos valores públicos en el job de build. No se añadió ninguna clave privada.

Verificación observable:

- build aprobado: 10/10 páginas, incluidas ocho rutas de aplicación y la ruta dinámica;
- pruebas: 15/15 aprobadas;
- smoke: 9/9 verificaciones aprobadas;
- escritorio 1280×720: login visible, `lang="es"`, sin error overlay, overflow horizontal ni errores de consola;
- móvil 390×844: login sin overflow, campos etiquetados y botón con nombre accesible;
- superficie pública sin token: mensaje `Enlace no disponible`, sin overflow ni controles sin etiqueta;
- no se introdujeron datos de usuario, payloads, tokens privados o credenciales en logs.

Límite del resultado: no se validaron dashboard, tablas, portales, login real, RLS bajo sesión ni mutaciones. Esa evidencia exige una rama/proyecto Supabase controlado y credenciales de prueba. El procedimiento y la reversión quedan definidos en `docs/RELEASE-CHECKLIST.md`.

## 19. Gate autenticado y mutante aislado — Fase 6

Fecha: 2026-07-20. Alcance autorizado: proyecto Supabase temporal, fixtures exclusivamente sintéticos, pruebas mutantes y limpieza posterior; producción permaneció en modo de solo lectura.

Entorno:

- Supabase Branching no estaba disponible en el plan Free; el intento fue rechazado antes de crear recursos y no generó cargo;
- se creó un proyecto gratuito y desechable en Canadá Central, separado del proyecto productivo;
- no se copiaron filas productivas; la inspección del proyecto real se limitó a metadatos de catálogo necesarios para contrastar el contrato;
- se comprobó que las cinco migraciones versionadas son incrementales y no reconstruyen las tablas iniciales en una base vacía;
- para desbloquear exclusivamente este ensayo se reprodujo el contrato observado dentro del proyecto temporal. Esa reproducción no sustituye una migración baseline revisada y versionada.

Cobertura ejecutada:

- 8/8 pruebas de integración: denegación anónima, usuario externo sin acceso, allowlist administrativa, guardrails del formulario público, aprobación/rechazo terminales, conversión idempotente, eliminación idempotente y cascadas;
- navegación autenticada manual por dashboard, clientes, contactos, actividades, actualización de datos y respuestas, usando sólo fixtures sintéticos;
- consola limpia, sin overflow horizontal y controles con nombres accesibles después de añadir etiquetas a búsqueda y filtros;
- la navegación automatizada hacia Prospección quedó sin evidencia visual por una restricción de seguridad del navegador de prueba; el endpoint sí permanece cubierto por smoke HTTP y los flujos de prospectos por la suite de integración.

Resultado y deuda:

- los advisors no detectaron una regresión crítica; persistieron únicamente las advertencias deliberadas de las dos RPC públicas `SECURITY DEFINER` y avisos informativos de índices sin uso en la base nueva;
- el suite normal continúa siendo no mutante; la integración requiere variables `QE_TEST_*` y falla si faltan;
- la deuda de baseline quedó resuelta y verificada en la sección 20;
- al cerrar la prueba se eliminaron todas las filas de negocio, la allowlist y los usuarios Auth sintéticos; los conteos quedaron en cero y el proyecto temporal entró en pausa. La eliminación definitiva del proyecto puede requerir el Dashboard de Supabase.

## 20. Baseline reproducible de Supabase — Fase 7

Fecha: 2026-07-20. Alcance autorizado: estructura Supabase versionada y validación mutante exclusiva en el proyecto temporal; producción permaneció sin cambios de esquema, historial ni datos.

Implementación:

- baseline creada con Supabase CLI 2.109.1 y ordenada como `20260720000000_initial_crm_baseline.sql`;
- contiene nueve tablas públicas, la tabla privada de autorización, FKs, índices, RLS, nueve funciones y grants explícitos;
- no contiene usuarios Auth, membresías ni filas de negocio;
- la migración de allowlist dejó de sembrar dos UUID productivos y ahora declara que la membresía se provisiona por entorno;
- el cambio reciente de Supabase que retira la exposición automática de tablas nuevas quedó cubierto mediante `GRANT` explícito y RLS.

Validación desde cero:

- proyecto temporal confirmado `ACTIVE_HEALTHY`, reseteado a cero tablas CRM, cero esquema privado y cero historial antes del replay;
- los seis archivos locales se aplicaron en orden sin errores;
- producción y el proyecto reconstruido reportaron las mismas firmas normalizadas para columnas, constraints, índices, funciones, políticas y 47 grants;
- resultado estructural: nueve tablas públicas con RLS, una tabla privada, nueve funciones y nueve políticas;
- advisors: sólo los avisos esperados de las dos RPC públicas `SECURITY DEFINER`, la tabla privada sin política de cliente y los índices todavía sin uso en una base nueva;
- dos identidades sintéticas permitieron repetir la suite autenticada/mutante: 8/8 aprobadas;
- después de la prueba, las nueve tablas, la allowlist y Auth quedaron en cero; el proyecto temporal terminó en estado `INACTIVE`.

Límite operativo: `20260720000000` no se registró en el historial de producción. Antes de desplegar otra migración remota se necesita un gate separado para ejecutar `supabase migration repair --linked --status applied 20260720000000`, sin ejecutar el SQL de la baseline sobre producción.

**Nota de vigencia (2026-09-28):** la instrucción anterior conserva la evidencia del corte de Fase 7, pero quedó invalidada por la lectura posterior del historial: la versión sí existe en QE2026 con otro SQL. No ejecutarla. D-030 y el [procedimiento condicionado](./SUPABASE-RELEASE-PROCEDURE.md) rigen cualquier release nuevo.

## 21. Gate visual autenticado restante — Fase 8 completada

Fecha: 2026-07-20. Alcance autorizado: validación visual autenticada con fixtures exclusivamente sintéticos en el proyecto Supabase temporal; sin cambios funcionales, de esquema o de datos productivos.

Evidencia completada:

- escritorio 1280×720 y móvil 390×844 con sesión sintética autorizada;
- `HomeCommercialWorkbench` y `ActivitiesOperationalWorkbench` visibles con los conteos esperados; la rejilla heredada de Actividades permaneció oculta;
- `LegacyViewLayoutPolish` activo en Clientes, sin overlay, overflow horizontal ni controles sin nombre;
- `ContactCompletionBridge` decoró el directorio y abrió/cerró su formulario en escritorio y móvil sin guardar datos;
- `AddActivityEntryBridge` mostró clientes y prospectos como destinos y abrió su formulario en escritorio y móvil sin enviarlo;
- listado de Prospección con 1 lista, 4 prospectos, 3 activos, 2 con contacto y 1 email válido;
- detalle con los cuatro estados sintéticos, filtros y panel de datos; ninguna acción mutante fue activada;
- consola y errores de página vacíos al cierre, sin error overlay ni overflow global.

Hallazgos corregidos durante el gate:

- la decoración de `ContactCompletionBridge` se hizo idempotente para evitar que su `MutationObserver` realimentara el cambio de texto del botón;
- buscadores y filtros de Prospección recibieron nombres accesibles explícitos;
- los botones de salida de las rutas de Prospección conservan `aria-label` cuando el texto se oculta en móvil;
- la tabla móvil de listas conserva columnas legibles mediante scroll horizontal interno;
- el formulario de actividad puede encogerse dentro del panel móvil y dejó de ampliar el documento de 390 a 463 px.

Red de regresión: typecheck aprobado, 22/22 pruebas aprobadas y build de producción aprobado para 10 rutas. Se añadieron contratos para la idempotencia del bridge, nombres accesibles y límites responsive.

Cierre del entorno: se eliminaron las filas de las nueve tablas públicas, la allowlist y Auth; todos los conteos quedaron en cero y el proyecto temporal terminó `INACTIVE`. El proyecto productivo no recibió consultas mutantes ni cambios.

## Anexo — Auditoría documental de vigencia (2026-07-21)

Alcance: revisión documental iniciada sobre `main` en `862e195d79b0be4c895b859aa8e415d7a06ef3b9` y actualizada después sobre `ab1a616a39c87c7617cc9996eab25b69c8f61fa4`. No se modificaron código, configuración, esquema, RLS, Auth, Edge Functions ni datos desde esta rama. La Fase 8 fue publicada separadamente mediante el PR #13 y se incorporó como evidencia del baseline vigente.

Contradicciones verificadas:

1. `docs/PRD-CRM-FASE-1.md` seguía marcado como borrador sobre `ecc2704`, aunque sus gates de estabilización y organización ya dieron lugar a las Fases 1–7.
2. `docs/ROADMAP.md` declaraba la Fase 0 como actual y mantenía en Fase 1 que faltaban instalación reproducible, backend real y verificación remota; esos puntos quedaron resueltos y documentados en fases posteriores.
3. El roadmap todavía listaba como pendiente ejecutar pruebas autenticadas/mutantes, aunque la Fase 6 completó una suite aislada 8/8.
4. Las Fases 4, 6 y 7 repetían como pendiente la comparación visual de Prospección y bridges. La Fase 8 cerró ese trabajo, quedó documentada en la sección 21 y se publicó mediante el PR #13.
5. `README.md` indicaba un baseline inicial de 82 empresas/contactos, mientras `DATA-CONTRACTS.md`, las pruebas RLS y la auditoría remota verificaron 83 empresas y 83 contactos.
6. README fijaba un número de pruebas que cambia por fase y describía sólo una parte de la superficie funcional vigente.
7. `AGENTS.md` dirigía primero al PRD histórico, lo que podía hacer que futuros agentes tomaran una especificación cerrada como fuente actual.

Ajustes documentales aplicados:

- el PRD de Fase 1 recibió únicamente una advertencia de cierre; su contenido histórico se conservó;
- se creó `docs/PRD-CRM.md` como fuente viva del producto, con alcance, reglas, criterios, pendientes y fuera de alcance;
- el roadmap se reorganizó en estado actual, fases cerradas, Fase 9 activa en planificación, backlog y fuera de alcance;
- D-022 registró la separación entre fuentes históricas y vigentes;
- README y `AGENTS.md` pasaron a enlazar la fuente viva y se corrigieron las contradicciones verificadas;
- ERP quedó explícitamente fuera del alcance actual;
- ningún pendiente de Supabase o datos quedó autorizado por esta reorganización documental.

Relación con la Fase 8: este cambio se creó como un PR exclusivamente documental. Después de fusionar el PR #13, la rama se actualizó sobre `ab1a616` y resolvió los solapamientos de README, roadmap y auditoría conservando la evidencia cronológica.

## 23. Piloto controlado de campaña — implementación en rama

Fecha: 2026-07-21. Alcance autorizado: implementar una vista previa autenticada y un envío real limitado a cinco clientes previamente revisados, sin efectuar el envío durante desarrollo, pruebas, CI o publicación del PR.

Controles implementados:

- tabla `campaign_pilot_recipients` con RLS, sin políticas para clientes y sin grants para `anon`/`authenticated`;
- destinatarios y tokens reales excluidos del repositorio y provisionados únicamente por entorno;
- RPC de `service_role` que toma un advisory lock, exige exactamente cinco filas `approved`, vuelve a validar enlaces/correos y reclama todo el lote en una sola transacción;
- Edge Function separada con `verify_jwt = true`, validación adicional de la única identidad autorizada y un correo individual por llamada al proveedor;
- estados `approved`, `sending`, `sent` y `failed`; ningún estado reclamado vuelve a enviarse automáticamente;
- interfaz `/piloto-campana` con vista previa, checkbox y frase de confirmación explícita;
- logs limitados a conteos y estados, sin correos, tokens, UUID o payloads.

Límites: el PR no contiene datos de los cinco clientes, no aplica la migración en producción, no despliega la función y no invoca ZeptoMail. La provisión, preview autenticado y envío requieren gates posteriores después del merge.

## 24. Campaña Colegios Norte 153+ — actualización controlada

Fecha: 2026-08-26. Alcance autorizado: validar colegios desde la Calle 153 hasta antes del peaje de la Autopista Norte, cruzarlos con clientes actuales, actualizar prospectos sin borrar datos y reflejar la campaña en el módulo de prospección.

Evidencia previa y dry-run:

- la lista maestra contenía 80 prospectos de colegios; 26 cumplían el criterio y cinco colegios públicos verificados eran incorporaciones nuevas;
- `COLEGIO NUEVA YORK` y `COLEGIO GIMNASIO DEL NORTE` se detectaron como clientes actuales y no recibieron la etiqueta de campaña;
- coincidencias textuales con el Hotel Andino y el Hotel La Fontana se descartaron como falsos positivos;
- no se propusieron eliminaciones, traslados de lista, conversiones a cliente ni sobrescrituras masivas de estados.

Mutación autorizada y resultado productivo:

- migración aditiva e idempotente registrada en Supabase como `20260827015743_add_prospect_campaign_targeting`;
- 31 prospectos etiquetados con `Colegios Norte 153+ / antes del peaje`: 26 existentes y cinco nuevos en `por_revisar`;
- 31 canales institucionales públicos añadidos; 20 tienen correo público y todos conservan nota de validación humana antes de contactar;
- 31/31 tienen dirección y teléfono, 27/31 tienen sitio web; no existen duplicados dentro de la campaña;
- los totales posteriores son 225 prospectos y 31 contactos de prospecto.

Verificación técnica:

- tipos TypeScript regenerados contra producción y contrato explícito de columnas actualizado con `campaign`;
- pruebas específicas de migración, exclusiones y UI aprobadas; typecheck aprobado y build de producción aprobado con Webpack;
- los asesores posteriores no atribuyen alertas nuevas a `prospects.campaign`; las advertencias de seguridad y rendimiento reportadas pertenecen a superficies preexistentes y quedan fuera de esta mutación no destructiva.

## Anexo — Activación documental de la Fase 9 (2026-07-20)

Alcance: reconciliación del estado publicado y definición documental de la siguiente fase activa. No se modificaron código, configuración, dependencias, esquema, RLS, Auth, RPC, Edge Functions, secretos ni datos.

Evidencia remota verificada:

- el [PR #13](https://github.com/pedrogiraldo-1979/QE/pull/13) fue fusionado en `main` como `ab1a616a39c87c7617cc9996eab25b69c8f61fa4` y cerró la Fase 8;
- el cambio publicó las correcciones responsive y de accesibilidad, seis contratos de regresión y la documentación asociada, con 22/22 pruebas y build de diez rutas;
- el PR documental posterior produjo el baseline `09ade91d9ac575aee2c22d913a76b4d9166e8122`;
- el PR #15 avanzó después el baseline publicado a `f55ae78d90ff05eb4ea7c57b6c0ea7e9c70a7490` con pruebas controladas de campaña, sin envío a clientes ni mutaciones productivas;
- por tanto, la descripción anterior de la Fase 8 como activa y pendiente de merge quedó obsoleta al fusionarse ambos PR.

Activación de la Fase 9:

- `docs/PRD-CRM.md` define objetivo, nueve frentes de alcance, exclusiones, 25 criterios `P9-*`, decisiones pendientes, dependencias y riesgos;
- `docs/ROADMAP.md` incorpora la Fase 8 a las fases cerradas y organiza la Fase 9 activa en contrato comercial, gobierno y recuperación, evidencia operable y mantenibilidad incremental;
- las decisiones pendientes no se presentan como comportamiento publicado ni como autorización para cambiar backend o datos;
- ERP permanece fuera del alcance actual;
- cualquier migración, cambio de RLS/Auth/RPC, Edge Function, mutación o limpieza de datos conserva un gate separado con autorización, reversión y pruebas aisladas.

Separación operativa:

- esta rama no ejecutó ni volvió a publicar la Fase 8;
- no se realizó deployment, merge, migración ni operación remota como parte de la reorganización;
- el trabajo se limita a actualizar las fuentes documentales vigentes y registrar la diferencia entre el corte histórico y el estado remoto comprobado.

## Anexo — Recuperación de contraseña CRM en rama (2026-09-25)

La rama `codex/crm-password-recovery` añade una solicitud pública de enlace y una página de cambio de clave. La solicitud usa la respuesta genérica de Supabase para no revelar si existe una cuenta; la página de cambio exige sesión y autorización CRM antes de actualizar la contraseña. Ninguna cuenta, dato, política, esquema o configuración remota fue modificado durante esta implementación.

Verificación local: typecheck aprobado, 48/48 pruebas aprobadas, build de 13 rutas con las variables públicas versionadas de Supabase y smoke HTTP 13/13. En navegador local se comprobó el enlace desde el login, el formulario de solicitud y el estado de enlace ausente o vencido; no se envió ningún correo ni se cambió una contraseña. La revisión visual móvil y los estados autenticados de cambio siguen sin evidencia de navegador.

Gate pendiente antes de ofrecerlo a usuarios: publicar un preview, autorizar su URL exacta de retorno en Supabase Auth mediante aprobación independiente y hacer una prueba interactiva controlada de envío, enlace y cambio de clave. El código de esta rama no se considera comportamiento publicado hasta superar ese gate y fusionarse por separado.

Durante la prueba del preview, el enlace de recuperación llegó a la página pero esta mostró «No se pudo verificar el acceso». La inspección de solo lectura de QE2026 confirmó que `public.get_crm_session_context()` aún no existe allí; `public.is_crm_authorized()` sí existe y `authenticated` puede ejecutarla. El flujo de recuperación ahora usa esta última comprobación booleana, suficiente para impedir que una identidad ajena a la allowlist cambie la clave desde el CRM. No se aplicó la migración RBAC ni se modificaron datos. El cierre interactivo con un enlace nuevo permanece pendiente tras publicar el ajuste.

## Anexo — Despliegue productivo de la base RBAC (2026-09-25)

Después de una aprobación separada, se aplicó a QE2026 exclusivamente el contenido revisado de `20260917000000_phase_9_rbac_foundation.sql` mediante el conector de Supabase. El historial remoto la registró como `20260925200537_phase_9_rbac_foundation`; la diferencia de versión local/remota debe conservarse visible para la siguiente reconciliación. No se ejecutó `db push` ni ninguna migración histórica. El proyecto Free no tenía una copia diaria automática ni se creó una exportación completa; Pedro aceptó expresamente continuar con el SQL de reversión previamente ensayado y sin backup integral de datos.

Preflight: proyecto `ACTIVE_HEALTHY`, migración aún ausente, nueve políticas `crm_allowlist_all`, archivo con SHA-256 `E3333A7D9C394A6ADABB3E41A4D51BE5791A0BAF920B0797A5B8DDD45135FE1E` y `pnpm verify` aprobado (48/48 pruebas, typecheck y build de 13 rutas). Postflight de solo lectura: los conteos de las nueve tablas CRM y la allowlist permanecieron idénticos; aparecieron el contexto de sesión y cinco wrappers `admin_*`; las políticas heredadas desaparecieron y quedaron 21 políticas comerciales y cuatro administrativas; `authenticated` ya no posee `DELETE` sobre esas nueve tablas ni `EXECUTE` sobre `delete_prospect`. Los grants de las RPC heredadas de revisión fueron retirados y los nuevos wrappers no son ejecutables por `anon`.

Los advisors posteriores muestran los cinco wrappers `admin_*` como nuevos avisos `SECURITY DEFINER` para `authenticated`, previstos y protegidos por la comprobación de rol en backend; permanecen los avisos previos de las dos RPC públicas por token, tablas intencionalmente sin política de cliente y protección de contraseñas filtradas deshabilitada. No se ejecutaron pruebas autenticadas ni mutantes contra producción desde el agente. La validación manual de acceso de Pedro se registra más abajo; la verificación de los demás roles y flujos sensibles sigue pendiente.

Contraste adicional de tipos: una regeneración de solo lectura desde QE2026 contiene las seis RPC RBAC en `src/lib/database.types.ts`, pero el archivo local no es idéntico al esquema productivo completo; la primera diferencia observada es `campaign_pilot_recipients.batch_key`, presente remotamente y ausente del snapshot local generado antes desde el proyecto temporal. No se reescribió el archivo generado dentro de este despliegue RBAC. Su reconciliación requiere una revisión de alcance separada para no mezclar contratos de campaña con el gate de acceso.

Validación manual posterior informada por Pedro: tras aplicar RBAC, una sesión que ya estaba abierta pudo entrar al CRM y, después de cerrar sesión, un nuevo inicio de sesión con la contraseña restablecida también funcionó. El agente no vio ni registró la contraseña ni ejecutó pruebas autenticadas con esa cuenta. Esto cierra el gate manual de acceso de ese usuario; no sustituye la futura verificación de los demás roles y flujos sensibles en un entorno aislado.
## Anexo — Ensayo aislado de baseline estructural (2026-09-25)

Alcance: se creó `supabase/baselines/qe2026-schema-only.sql` en la rama `codex/schema-only-baseline`, separada de las migraciones históricas y del PR #32. No se ejecutó SQL ni se modificaron datos en QE2026 (`izbfawwmbilmsrdjaanw`). El archivo conserva el replay estructural de ocho migraciones locales, seis deltas remotos, dos sentencias de esquema de la novena migración local y la migración RBAC; excluye las 31 filas de campaña, dos backfills sobre datos preexistentes y dos filtros literales de prueba específicos de QE2026. Es para un proyecto vacío, no una migración incremental ni un respaldo de datos.

Ensayo: Pedro autorizó crear por $0/mes el proyecto temporal `QE Schema Baseline Temp 2026-09-25` (`hsuxurarysmvmprgdeqo`) en «Quindi Exquisito». Su referencia y su estado vacío se verificaron antes de aplicar el SQL. La aplicación terminó correctamente sólo allí. Se volvieron a comprobar cero filas en las diez tablas CRM, cero membresías en `private.crm_authorized_users` y cero usuarios en `auth.users`. Se solicitó la pausa y Supabase confirmó el estado `INACTIVE`.

Comparación de catálogo con lectura de QE2026: coinciden 11 tablas, 140 columnas, 36 restricciones, 37 índices, 22 funciones, 25 políticas, 172 privilegios de tabla y 55 privilegios de rutina, según las consultas de este ensayo. Las 465 firmas examinadas coinciden salvo diez hashes de texto de función; al normalizar comentarios y espacios, nueve son iguales y la única diferencia semántica restante es `public.get_cu_pending_reviews()`, precisamente por los dos filtros literales excluidos. Los tipos TypeScript generados desde ambos proyectos coinciden exactamente tras normalizar saltos de línea. Esta equivalencia estructural no demuestra por sí sola paridad de comportamiento con datos, autenticación o integraciones externas.

Asesores: el proyecto temporal reportó dos avisos informativos de [RLS habilitado sin política](https://supabase.com/docs/guides/database/database-linter?lint=0008_rls_enabled_no_policy), dos advertencias de [funciones `SECURITY DEFINER` ejecutables por `anon`](https://supabase.com/docs/guides/database/database-linter?lint=0028_anon_security_definer_function_executable) y siete para [`authenticated`](https://supabase.com/docs/guides/database/database-linter?lint=0029_authenticated_security_definer_function_executable), con los mismos conteos observados en QE2026. En rendimiento se registró una [FK sin índice](https://supabase.com/docs/guides/database/database-linter?lint=0001_unindexed_foreign_keys) y 23 [índices sin uso observado](https://supabase.com/docs/guides/database/database-linter?lint=0005_unused_index); QE2026 mostró uno y 18 respectivamente, diferencia esperable por el historial de uso. Estas alertas no se corrigen ni se descartan en este PR y requieren evaluación independiente antes de una adopción operativa.

Verificación local: prueba contractual 4/4, suite completa 45/45, `pnpm typecheck`, `pnpm build` (11 rutas) y smoke HTTP 11/11 aprobados. Los diez archivos de migración existentes permanecen intactos. No se ejecutaron `db push`, `migration repair`, fixtures autenticados, envío de correo ni cambios productivos.

## Anexo — Guarda de proyecto vacío de la baseline (2026-09-26)

Pedro aprobó reforzar el PR #34 con una comprobación al inicio de `supabase/baselines/qe2026-schema-only.sql`: si existe cualquiera de sus diez tablas CRM o `private.crm_authorized_users`, el archivo se detiene antes de cambiar esquema o privilegios. La prueba contractual falló primero por ausencia de la guarda y luego pasó 5/5; la suite completa pasó 46/46, junto con typecheck, build de 11 rutas y smoke 11/11. El cuerpo del replay estructural no cambió.

El ensayo de rechazo usó únicamente el proyecto temporal autorizado `QE Schema Baseline Temp 2026-09-25` (`hsuxurarysmvmprgdeqo`), cuya identidad se comprobó por detalle y listado antes de reanudarlo. El archivo completo devolvió el error previsto `P0001: QE schema-only baseline requires an empty CRM schema`. Antes y después hubo 498 firmas de catálogo con la misma huella `27c73c078b290e534d9b60476d0d768b`; las diez tablas CRM, la allowlist privada y `auth.users` conservaron cero filas. Se solicitó la pausa y Supabase confirmó `INACTIVE`. Este ensayo valida el rechazo en una base ya estructurada, no una nueva ejecución completa de la versión protegida en una tercera base vacía. QE2026 no recibió SQL.

## Anexo — Reproducción completa de la baseline protegida (2026-09-26)

Después del ensayo de rechazo, Pedro autorizó un tercer proyecto temporal vacío para verificar también la ruta de aplicación completa. Supabase indicó $0/mes y se creó `QE Schema Baseline Guard Temp 2026-09-26` (`jfmauklmfhuecftvgjms`) en «Quindi Exquisito». Detalle y listado confirmaron la referencia, nombre y organización, distintos de QE2026. Antes del replay había cero tablas de aplicación en `public`/`private`, cero usuarios Auth y ninguna tabla de historial de migraciones.

El archivo completo `supabase/baselines/qe2026-schema-only.sql`, con la guarda inicial del commit `e242af1`, se aplicó correctamente sólo al nuevo temporal mediante `execute_sql`, sin `apply_migration`. Tras la aplicación, las diez tablas CRM, la allowlist privada y `auth.users` conservaron cero filas. Su catálogo produjo 498 firmas y la misma huella `27c73c078b290e534d9b60476d0d768b` del temporal anterior. Los conteos de catálogo coincidieron con la lectura de QE2026: 11 tablas, 140 columnas, 36 restricciones, 37 índices, 22 funciones, 25 políticas, 172 privilegios de tabla y 55 de rutina. Los tipos TypeScript generados de ambos proyectos coincidieron exactamente tras normalizar saltos de línea. Permanece la diferencia funcional intencional de `get_cu_pending_reviews()` ya descrita: no se copiaron los dos filtros literales de prueba de QE2026.

Los asesores del nuevo temporal repitieron los conteos conocidos: dos avisos de [RLS sin política](https://supabase.com/docs/guides/database/database-linter?lint=0008_rls_enabled_no_policy), dos advertencias de [`SECURITY DEFINER` para `anon`](https://supabase.com/docs/guides/database/database-linter?lint=0028_anon_security_definer_function_executable), siete para [`authenticated`](https://supabase.com/docs/guides/database/database-linter?lint=0029_authenticated_security_definer_function_executable), una [FK sin índice](https://supabase.com/docs/guides/database/database-linter?lint=0001_unindexed_foreign_keys) y 23 [índices sin uso observado](https://supabase.com/docs/guides/database/database-linter?lint=0005_unused_index) en la base vacía. No se ejecutaron pruebas autenticadas ni RPC de negocio. Se solicitó la pausa y Supabase confirmó `INACTIVE`; QE2026 no recibió SQL ni cambios de historial o datos.

Contradicción documental detectada durante la revisión del PR #34: `README.md`, `docs/PRD-CRM.md` y `docs/ROADMAP.md` siguen describiendo un piloto cerrado de cinco destinatarios, mientras la interfaz y la validación versionadas de `send-approved-campaign-pilot` exigen un lote de trece. La prueba de contrato comprueba ambos comportamientos en épocas distintas: trece en la validación vigente y cinco en la migración inicial de 2026-07-21. Esta observación no acredita un envío real ni decide qué alcance comercial debe regir. Se requiere decisión de producto y una corrección documental separada antes de asumir que cualquiera de las dos cifras representa el contrato vigente; el PR #34 no modifica el piloto.

Estado posterior: Pedro aclaró que ya realizó el piloto y que ninguna cifra histórica debe tratarse como límite vigente. El PR #35 corrigió las fuentes vivas y el checklist de release sin alterar el piloto; la diferencia anterior se conserva como hallazgo cronológico, no como decisión pendiente.

## Anexo — Cierre documental del piloto de correo (2026-09-26)

Pedro confirmó que ya realizó el piloto de correo y que su cantidad no debe interpretarse como límite vigente; no precisó aquí cuál lote se envió. La decisión D-024 y la sección 23 de esta auditoría conservan el alcance histórico de cinco destinatarios. El código versionado de la interfaz y la validación del envío exige trece para otro lote específico; esta actualización documental no verifica entregas del proveedor ni establece una política numérica nueva. README, PRD, roadmap y release checklist dejan de presentar cinco como permiso o límite actual. No se modificaron código, configuración, Supabase, destinatarios ni datos; un nuevo envío requiere aprobación y gate propios.

## Anexo — Protección de edición de contactos de prospecto en rama (2026-10-06)

Alcance aprobado: únicamente «Editar contacto» en el detalle de listas, en `codex/phase-9-prospect-contact-edit-safety`, desde `main` `a4082c2`. No incorpora los PR #44/#45 ni modifica alta de contactos, edición de empresas, estados, conversión, Supabase, tipos generados, configuración o datos.

Reproducción local del handler real con transporte simulado: dos envíos pendientes producían dos actualizaciones; una excepción escapaba sin aviso; una fila devuelta con ID diferente cerraba el editor y mostraba éxito. El cambio añade una guarda síncrona y un estado de guardado, protege cerrar/cambiar de editor, conserva el formulario ante error y sólo confirma una fila con el ID y `prospect_id` esperados. Conserva payload, filtro por ID y columnas; no expone errores privados ni reintenta automáticamente.

Evidencia TDD: 9 regresiones fallaron primero y 2 contratos existentes pasaron; después 11/11 específicas y 120/120 totales aprobadas. Typecheck y build aprobados; servidor de producción local y smoke HTTP 13/13, más HTTP 200 del detalle dinámico. En navegador se comprobó sólo el acceso sin sesión: login hidratado sin errores/avisos de consola, ancho de contenido de 390 px en viewport de 390 px. Esto no verifica visualmente el editor autenticado ni resuelve el reporte Android del PR #44.

Límites: protección por instancia montada, no idempotencia entre pestañas, navegación o recarga global. La validación autenticada del editor en un entorno aislado aprobado sigue pendiente antes de release. No se ejecutaron pruebas mutantes, migraciones, merge ni publicación productiva.

## Anexo — Protección del alta de contactos de prospecto en rama (2026-10-06)

Alcance aprobado: únicamente «Agregar contacto» en el detalle de listas, en `codex/phase-9-prospect-contact-create-safety` desde main `a4082c2`. No incorpora ni fusiona PR #44, #45 o #46. No modifica edición de contactos/empresas, estados, conversión, Supabase, tipos generados, configuración o datos.

Reproducción local del handler real con transporte simulado: un doble envío iniciaba dos inserts y añadía dos filas locales; una excepción escapaba sin aviso; una respuesta nula anunciaba éxito, limpiaba el borrador e incorporaba una fila nula. Se añade guarda síncrona y estado de guardado; el formulario queda deshabilitado mientras espera. Sólo una fila con ID no vacío y `prospect_id` esperado confirma el alta. Errores y respuestas inciertas conservan el borrador, no exponen detalles privados y piden revisar los contactos antes de reintentar; no hay reintento automático.

Evidencia TDD: RED 10 regresiones fallidas y 2 contratos existentes aprobados; GREEN 12/12 específicas. Suite 121/121, typecheck y build aprobados. Servidor local de producción: smoke 13/13 y detalle dinámico HTTP 200. Navegador sin sesión: login hidratado sin errores/avisos de consola y sin overflow a ancho 390 px. No se creó ningún contacto remoto ni se inició sesión.

Límites: protección por instancia montada, no deduplicación entre pestañas ni garantía de no duplicar un reintento manual tras respuesta incierta; por eso el aviso exige revisar primero. Navegación/recarga global y el reporte Android del PR #44 quedan fuera del arreglo. Validación del formulario autenticado en un entorno aislado autorizado pendiente antes de release; no se ejecutaron migraciones, merge ni publicación productiva.

## Anexo — Validación conjunta local de PR #45, #46 y #47 (2026-10-06)

Con autorización de Pedro, se creó la rama exclusivamente local `codex/phase-9-prospect-safety-validation` desde main `a4082c2` en el entorno de trabajo aislado existente. Los tres commits se copiaron como `0453991`, `8cc4b8b` y `371dc2f`; sus ramas originales no cambiaron. El único conflicto fue documental y se conservaron completos ambos anexos. Los segmentos de los handlers de edición de empresa, edición de contacto y alta de contacto coinciden exactamente con sus commits originales; las tres guardas conservan una declaración cada una.

Evidencia conjunta: baseline 109/109; tras integración, typecheck, 141/141 pruebas y build aprobados. Servidor local de producción: smoke 13/13 y detalle dinámico HTTP 200. Navegador sin sesión: login visible e hidratado, consola sin errores/avisos y ancho de contenido de 390 px en viewport de 390 px. Se cerró la pestaña temporal y se detuvo exclusivamente el servidor identificado. El cambio automático de `next-env.d.ts` se revirtió para no versionar artefactos generados.

No hubo push, nuevo PR, merge de main, publicación productiva, sesión autenticada ni operaciones de Supabase. PR #44 permanece excluido y su reporte Android sigue pendiente. Esta evidencia acredita compatibilidad local de las tres protecciones, no aceptación autenticada ni persistencia real: ambas siguen siendo gates anteriores al release. La Fase 9 no se declara cerrada.

## Anexo — Aceptación autenticada conjunta aislada (2026-10-06)

Pedro autorizó reactivar exclusivamente `jfmauklmfhuecftvgjms`, crear una cuenta y registros sintéticos, probar los tres formularios, limpiar el ensayo y volver a pausarlo. Proyecto/organización comprobados por detalle y listado; organización Free, distinta del proyecto productivo. Tras finalizar la restauración y alcanzar `ACTIVE_HEALTHY`, los conteos iniciales de listas, prospectos, contactos, usuarios y membresías eran cero. Los tipos se regeneraron en memoria: los tres contratos de tablas coinciden con el snapshot local, sin sobrescribirlo ni aplicar SQL de esquema.

Commit funcional probado: `371dc2f`, sobre la rama local que incluye documentación hasta `775c710`. Con una cuenta sintética `member` autorizada, una lista, dos prospectos y dos contactos previos, se verificaron desde navegador: edición de Ciudad, edición de Cargo y alta de un contacto. Cada recorrido mostró éxito y persistió después de recargar. Una lectura agregada aislada confirmó exactamente una alta y que el segundo prospecto/contacto conservaron sus valores. Las ediciones se repitieron en viewport 390 × 844 y persistieron; contenido 375 px, sin overflow horizontal global, consola sin errores/avisos y foco visible al avanzar con Tab de Ciudad a Teléfono. No hubo cambios de estado, conversiones, campañas ni formularios públicos.

Typecheck, 141/141 pruebas, build con las variables públicas del temporal y smoke 13/13 aprobados. La latencia no permitió capturar el estado pendiente de guardado; doble envío, excepciones y respuestas inválidas siguen respaldados por pruebas de transporte simulado, no por fallos remotos inducidos. Esta aceptación es acotada a los tres recorridos sintéticos y no sustituye la aceptación Android del PR #44 ni el uso diario de la operadora.

Limpieza parcial verificada: se cerró sesión, los tres contactos, dos prospectos y lista se retiraron por sus IDs exactos; listas, prospectos, contactos, membresías y sesiones de prueba quedaron en cero. Pestaña local cerrada, viewport restaurado y servidor identificado/detenido. La única cuenta sintética Auth permanece sin rol ni sesiones mientras se espera confirmación del borrado irreversible en la interfaz; la pausa del temporal queda pendiente tras ese paso. No declarar todavía limpieza completa. Sin cambios de producción, migraciones, esquema, RLS, RPC, Edge Functions, push o merge.

## Anexo — Cierre de limpieza del ensayo conjunto (2026-10-09)

Tras la confirmación de Pedro, se volvió a comprobar que `jfmauklmfhuecftvgjms` era el temporal previsto y que sólo permanecía la cuenta sintética creada para este ensayo, sin rol ni sesiones. Se eliminó exclusivamente esa cuenta mediante el diálogo irreversible de Supabase. La lectura agregada posterior confirmó cero listas, prospectos, contactos de prospectos, membresías, sesiones y usuarios Auth, restaurando los conteos iniciales. No se eliminaron identidades ni datos productivos; el borrado definitivo afectó sólo la cuenta desechable autorizada y no es recuperable mediante el flujo normal.

La pausa se solicitó después de comprobar los conteos y el detalle del proyecto confirmó `INACTIVE`. Typecheck y 141/141 pruebas locales volvieron a aprobar. El ensayo autenticado de los tres formularios y su limpieza quedan completos dentro de su alcance sintético; se conserva la evidencia y las limitaciones del anexo anterior. Sin cambios de código, esquema, RLS, RPC, Edge Functions, configuración, secretos, push ni merge en este cierre. La rama conjunta permanece local; publicación, integración y el reporte Android del PR #44 conservan gates independientes. Fase 9 sigue abierta.

## Anexo — Núcleo local de métricas D01/D03 (2026-10-09)

Pedro aprobó una unidad acotada: cálculos y pruebas locales de cobertura de empresas con contacto utilizable y seguimientos vencidos, sin interfaz ni conexión a datos reales. Rama `codex/phase-9-metrics-kernel`, desde `origin/main` en `361f63b`; el PR documental #49 permanece independiente. Plan: [núcleo local de métricas](./superpowers/plans/2026-10-09-phase-9-metrics-kernel.md).

La inspección confirma diferencias entre contrato y comportamiento vigente: `validateProspectContact` usa presencia de canal para `crmValid`, sin exigir email válido o teléfono normalizado de siete dígitos; `isOverdue` usa medianoche del dispositivo y no distingue notas por sí sola. La normalización de `por_validar` a `por_revisar` tampoco implementa la separación de etapa/calidad de D-026. Se conservan esas funciones y sus consumidores sin cambios. La aprobación de esta unidad sólo permite un cálculo independiente conforme a D-032; no resuelve ni migra los estados comerciales, ni modifica silenciosamente formularios o agenda.

Se añadió `src/features/crm/operationalMetrics.ts`, sin imports, consultas, efectos ni consumidores de aplicación. D01 devuelve numerador, denominador y porcentaje; base vacía devuelve porcentaje nulo. D03 suma acciones proyectadas de ambos dominios con fechas civiles anteriores al día de referencia en `America/Bogota`; excluye notas, completadas y acciones sin fecha. Fuentes incompletas/fallidas devuelven indisponibilidad, nunca cifras parciales ni cero. Fecha inválida o finalización desconocida de una acción fechada también devuelve indisponibilidad. Sólo se devuelven agregados y causas genéricas; las entradas no se mutan.

Los estados `complete`, `kind: follow_up|note` y la semántica de finalización son contratos del núcleo local, **no adaptaciones verificadas del esquema remoto**. Un futuro adaptador debe contrastar esquema/RLS, nulabilidad, tipos, paginación y población antes de declarar una fuente completa. No se regeneró `database.types.ts` ni se consultó Supabase porque esta unidad no consume datos remotos ni depende de ese snapshot. MET-D02 queda fuera; no hay metas, históricos, alertas ni telemetría. P9-MET y Fase 9 permanecen abiertos.

TDD observado: D01 falló inicialmente por módulo inexistente y pasó sus 18 pruebas tras implementarse; D03 mantuvo esas 18 aprobadas y falló 23 casos por función inexistente antes de implementarse. Resultado final: 41/41 nuevas, suite completa 182/182, typecheck y build aprobados; smoke HTTP local de producción 13/13 en puerto 3110, sin sesión ni mutaciones. Las 41 pruebas también aprobaron con zonas del proceso `Pacific/Auckland` y `America/Los_Angeles`, comprobando el corte explícito de Bogotá. El smoke acredita rutas HTTP, no hidratación, aceptación autenticada ni métricas con población real. El build modificó automáticamente `next-env.d.ts`; se restituyó exactamente su contenido previo y quedó fuera del diff.

Las verificaciones usaron las herramientas ya disponibles: Node 24.19.0 y pnpm 11.25.0 con selección automática de versión desactivada sólo en la invocación, sin modificar configuración ni instalar dependencias. Un primer intento sin ese ajuste no pudo iniciar por permisos de la herramienta; no se contabiliza como prueba del código. No hubo cambios de Supabase, datos, permisos, configuración, dependencias, rutas o componentes; tampoco push, PR nuevo, merge o despliegue productivo en esta unidad.

## Anexo — Integración local de métricas D01/D03 (2026-10-09)

Pedro aprobó conectar el núcleo a lecturas paginadas independientes y dos tarjetas de Inicio, con la sesión y RLS existentes. Se mantiene la rama local `codex/phase-9-metrics-kernel`, desde main `361f63b`; no se mezcla con el PR documental #49. Diseño y plan: [integración D01/D03](./superpowers/plans/2026-10-09-phase-9-metrics-integration.md).

Contraste remoto autorizado y exclusivamente de metadatos: las filas de `companies`, `contacts`, `activities` y `prospect_activities` coinciden con los tipos regenerados en memoria; no se sobrescribe `database.types.ts`. Las cuatro tablas tienen RLS habilitada. `due_date` admite nulos en ambos dominios; `activities.completed` admite nulos y `prospect_activities.completed` no. No se encontraron CHECK que enumeren los tipos de actividad. El adaptador reconoce notas y los cinco tipos de acción usados por la interfaz; un tipo desconocido impide publicar D03, sin asumir una clasificación. No se consultaron filas de negocio, ni se verificó la población o el acceso efectivo de una sesión productiva. Esta comprobación no concilia el historial de migraciones ni sustituye una prueba autenticada de RLS.

El repositorio solicita sólo las columnas necesarias y conteo exacto, ordena por ID y recorre páginas de 500 hasta un máximo de 10.000 filas por fuente. Conteo ausente/cambiante, páginas truncadas, IDs duplicados, errores o límite excedido producen indisponibilidad, nunca un parcial presentado como cifra completa. Las consultas usan el cliente existente, sin RPC ni privilegios alternativos. Estas comprobaciones validan cobertura de lectura, **no una instantánea transaccional** ante ediciones simultáneas; la interfaz lo advierte. La revisión con el SDK real y transporte totalmente sintético detectó 16 peticiones ante cuatro errores HTTP 503 por sus reintentos predeterminados; `.retry(false)` reduce el caso a las cuatro peticiones previstas. La regresión falló antes del ajuste y pasó después.

El controlador cancela lecturas anteriores, descarta respuestas tardías y limita la espera a 15 segundos. El hook invalida al cambiar Auth, salir de Inicio o desmontarse; no hay caché compartida ni persistencia. Las tarjetas distinguen carga, base vacía, cero real e indisponibilidad; Refrescar inicia una lectura nueva. El contador heredado de agenda queda etiquetado como vista parcial de clientes cargados, sin cambiar sus reglas. Se conservan las diferencias de validación de canales, corte horario de agenda y estados comerciales registradas en el anexo anterior; esta unidad no las resuelve.

Evidencia final: 211/211 pruebas, typecheck y build aprobados. Incluye paginación, errores y nulabilidad, SDK real con transporte simulado, cancelación, timeout, aislamiento entre instancias y render real React de los estados de las tarjetas. Servidor local de producción: smoke HTTP 13/13; navegador nuevo sin sesión muestra el acceso con Entrar habilitado y consola sin errores ni avisos. Se cerró la pestaña temporal y se detuvo el servidor. El archivo autogenerado `next-env.d.ts` se restituye y queda fuera del cambio. Sin dependencias nuevas ni cambios de configuración; mismas herramientas y flags de invocación del anexo anterior.

Límites de aceptación: no se inició sesión, no se ejecutó la integración contra población remota ni se comprobó visualmente el dashboard autenticado; render sintético y HTTP no acreditan esos recorridos. Esa aceptación aislada sigue pendiente antes de release, junto con los gates independientes de Android y uso diario de la operadora. No hubo escrituras de Supabase, migraciones, Auth/RLS, datos, ERP, metas, históricos, telemetría, push, PR nuevo, merge ni despliegue. P9-MET y Fase 9 permanecen abiertos.
