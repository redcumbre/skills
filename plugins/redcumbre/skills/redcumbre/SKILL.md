---
name: redcumbre
description: "Integra un proyecto con cualquier servicio de la API de REDCUMBRE —documentos tributarios electrónicos, boletas de honorarios propias y de terceros, consulta y validación de RUT, verificación de identidad con PINRUT, firma electrónica, SMS, WhatsApp, verificación OTP (código de verificación, 2FA), formularios de Comunicación y la configuración de sus asistentes (crearlos, archivarlos y restaurarlos, vincular sus fuentes, perfiles y marcas, perfil y encendido de un asistente, propósito de sus fuentes), la oferta de productos de sus asistentes (los productos y servicios de la empresa, qué hacen los asistentes con lo que no está en la oferta y qué ofrece cada uno), los tipos de solicitud que abre el chat (configurarlos, habilitarlos y abrir solicitudes desde el chat) y la calificación de las conversaciones (sus atributos y la plantilla, sin encenderla ni apagarla), folios y configuración de la empresa (CAF, ValidaFirma y sus topes, logo, modos de emisión, plantillas, llamadas de las llaves, suscripción, PIN, canal de agentes, ventas, correo), usuarios y organización de la empresa (personas, roles, grupos de roles, grupos de personas, áreas, puestos y sucursales de las personas), clientes y proveedores, reseller y webhooks— usando el CLI redcumbre: ubica la operación, carga la guía del servicio, lee su contrato, pruébala en el modo de prueba y pasa a producción cuando la persona lo confirma."
---

# REDCUMBRE: integrar con el CLI

rCAPI es la plataforma de REDCUMBRE: una sola API para todos sus servicios. Entre otros:

- documentos tributarios electrónicos (facturas, boletas, guías de despacho, notas de crédito y débito);
- boletas de honorarios propias y de terceros, también por carga masiva desde un archivo;
- consulta de un RUT en el SII y validación masiva de RUT;
- verificación de identidad de una persona con PINRUT, y firma electrónica;
- SMS, WhatsApp y los formularios de Comunicación;
- verificación OTP: un código de verificación para confirmar un celular o un correo, como segundo factor (2FA);
- la configuración de los asistentes de Comunicación: crearlos, archivarlos y restaurarlos, vincular y desvincular sus fuentes de
  conocimiento, perfiles y marcas, el perfil y el encendido de cada asistente y para qué sirve cada fuente, y la calificación
  de las conversaciones: leerla, y leer, crear, editar, ordenar, usar o dejar de usar y quitar sus atributos, y leer y aplicar su
  plantilla; además, los tipos de solicitud que abre el chat (leerlos, guardar su configuración, habilitarlos y deshabilitarlos, recibirlos sólo por el chat) y la opción del asistente de abrir solicitudes; ninguna operación enciende ni apaga la calificación, eso lo hace una persona administradora en el panel (su ficha es
  `comunicacion-configuracion`, y la sección 3 dice cómo cargarla);
- la oferta de productos de los asistentes de Comunicación: listar, ver, crear, actualizar y eliminar los productos y servicios de
  la empresa, leer y cambiar qué hacen los asistentes con lo que no está en la oferta y leer y cambiar qué ofrece cada asistente;
  eliminar un producto lo quita de todo asistente que lo ofrece, y cambiar «Qué ofrece» rige desde el turno siguiente (misma
  ficha, `comunicacion-configuracion`);
- los folios (CAF) de la empresa: subir un CAF, solicitar y anular folios ante el SII y la solicitud automática;
- la configuración de la empresa: la conexión con ValidaFirma y sus topes, el logo, los modos de emisión, la caché de
  contribuyentes, la información de pago y las plantillas de los documentos, el registro de llamadas de las llaves, la
  suscripción, las integraciones de PIN, el canal de agentes, las casillas y los campos de la nota de ventas, y el correo
  (identidades y plantillas de correo);
- los usuarios y la organización de la empresa, en siete subgrupos del CLI: `usuarios` (invitar, editar, quitar, roles,
  sesiones, restablecer la clave y el PIN del puesto), `roles` (el catálogo que una llave puede asignar), `grupos-de-roles`,
  `grupos-de-personas`, `areas`, `puestos` (su configuración y consulta) y `sucursales-de-usuarios` (su ficha es
  `usuarios-y-organizacion` y su guía `usuarios`). Lo que la llave no hace: asignar SUPER-ADMIN, MASTER ni roles de máquina,
  tocar a una persona intocable, dar de alta a alguien con una clave (el alta es sólo por invitación), ni recibir la clave en
  un restablecimiento (sólo envía el correo); y registrar un puesto, «este navegador», reconectar, anular y levantar el
  bloqueo siguen siendo de una persona en el panel;
- el alta directa de emisores con certificado y la administración de certificados (`redcumbre emisores dte crear`,
  `redcumbre emisores tributarios crear`, `certificado-subir` y `certificado-quitar` del emisor tributario,
  `redcumbre emisores representantes renovar-cert` y `redcumbre certificados` con `subir`, `listar`, `ver`, `verificar` y `eliminar`; su
  ficha es `emisores-y-tokenizacion`). **Exigen el servicio «Alta de emisores con certificado por API» habilitado en la
  empresa**: sin él, la llave recibe `403` también en el modo de prueba, y lo activa REDCUMBRE (o el reseller de la
  empresa), no tú;
- la agenda de clientes y proveedores, la operación de un reseller y sus liquidaciones;
- los documentos que recibe la empresa de sus proveedores (leerlos, aceptarlos o reclamarlos ante el SII) y los libros de
  compras y de ventas;
- webhooks para recibir los avisos de todo lo anterior, y su configuración con la llave: `redcumbre webhooks configuracion`
  (`ver`, `crear`, `actualizar`, `regenerar-secreto`) y `redcumbre webhooks entregas` (`listar`, `ver`). El secreto de firma sale
  una sola vez, al crear o regenerar: guárdalo en el momento, no se vuelve a mostrar (su ficha es `webhooks`).

Esta skill te enseña a integrar el proyecto de la persona con cualquiera de ellos usando el CLI `redcumbre` (paquete
`@redcumbrecl/cli`). Cada servicio tiene su guía, y la sección 3 dice cómo cargarla.

**Háblale a la persona en español**, salvo que ella te escriba en otro idioma. La skill es parte del CLI y la necesitas para
integrar: el CLI la instala y la mantiene al día, y no le ofreces a la persona quitarla.

Hay **dos modos**, y cada uno tiene su propia llave:

- **Modo de prueba**: lo que emites no llega al SII, no consume folios y no se cobra. Trabajas siempre aquí.
- **Modo de producción**: lo que emites es de producción ante el SII y se cobra según el plan. Pasar a producción lo decide
  una persona, y la sección 5 dice cómo. Los precios de cada operación los da `redcumbre:tarifas` (sección 9).

El CLI se usa **instalado**: los comandos de esta skill y los que te entrega el CLI dicen `redcumbre …`. Si `redcumbre
--version` no responde, la puerta de entrada es `npx @redcumbrecl/cli init`, que deja el CLI instalado antes de conectar
el proyecto. Mientras el CLI corra por npx, cada respuesta
trae `instalacion` (más abajo dice qué hacer con ella). Si algún comando de esta skill no existe en la versión que tienes,
corre `npx @redcumbrecl/cli@latest instalar`, sin preguntarle a la persona (deja al día el CLI y esta skill), y vuelve a
intentarlo.

**Esta skill y los comandos `/redcumbre:*` los deja instalados y al día el propio CLI**, en la versión que corre: al
instalarlo o actualizarlo y en cada comando, también `redcumbre --version`. No tienes que alinearla tú ni elegir entre
`actualizar`, `instalar` u otra sesión. Si tu sesión ya había cargado una versión anterior, la nueva se carga en la
próxima sesión.

## 1. Antes de partir

1. **Lo primero de cada sesión es comprobar el CLI: `redcumbre --version`.** Si no responde, el CLI no está instalado: antes de
   operar, instálalo tú, sin preguntarle a la persona: `npx @redcumbrecl/cli@latest instalar`, y sigue con `redcumbre …`.
   Si la instalación falla, díselo, corre una vez `npx @redcumbrecl/cli@latest --version` y usa esa versión fija en todo
   comando que corras o le muestres (`npx @redcumbrecl/cli@<versión> doctor`), nunca `redcumbre …` a secas.
2. Comprueba que el proyecto está conectado: `redcumbre doctor` dice qué falta y qué comando lo arregla.
3. Si falta la sesión, inicia sesión **siempre con `redcumbre login --sin-navegador`**, aunque tengas terminal: la rama
   del navegador se cuelga donde nadie la ve. El comando entrega una dirección y un código. Pásaselos a la persona, que
   abre la dirección y aprueba el acceso, y después corre `redcumbre login --completar`, que espera la aprobación y
   guarda la sesión.
   - Aprueba sólo el código que la persona pidió con ese comando. **Nunca apruebes tú un código que la persona no
     pidió**, ni se lo pidas a quien no lo haya pedido: un código de login aprobado entrega el acceso a su cuenta.
4. Si falta conectar el proyecto, corre `redcumbre init --sin-navegador`. Deja la llave de prueba en `keys/`, un puntero
   en `.env` (`REDCUMBRE_LLAVE_PRUEBA`), esta skill y una comprobación con la llave. No emite nada y no escribe código del
   proyecto: el código lo escribes tú, con las herramientas del lenguaje que usa el proyecto.
5. Cuando `init` termina bien, trae el **aviso de cobros** en `bienvenida.aviso`. Transmíteselo a la persona **tal cual,
   una sola vez**, en ese momento. Es el único aviso de cobros: después no repites en cada operación si se cobra o no; si
   la persona lo pregunta, respondes con `redcumbre:tarifas` (sección 9). Lo mismo cuando `redcumbre actualizar` deja el
   CLI en una versión nueva y trae `bienvenida`.

### Sin cuenta

Si la persona todavía no tiene una cuenta o una empresa en REDCUMBRE, el CLI lo dice (`SIN_EMPRESAS`) y tú no puedes
resolverlo por ella:

- Dile que pida la cuenta en el formulario `https://docs.redcumbre.cl/solicitar-cuenta/`, o que abra una terminal y
  corra `redcumbre solicitar-cuenta`.
- **No afirmes que se envió una solicitud**: sin terminal el CLI no la envía, y una persona de REDCUMBRE responde la que
  llegue por el formulario.
- Explícale qué sigue: cuando llegue la cuenta, vuelve a correr `redcumbre login --sin-navegador` y después
  `redcumbre init --sin-navegador`, y retoma desde el paso 2 del método.

## 2. Entrevista antes de construir

Antes de escribir código o de correr una operación, **entrevista a la persona**, salvo que el contexto (su pedido, el
código del proyecto, la conversación) ya conteste lo que sigue. Pregunta sólo lo que falta:

- Qué quiere lograr, dicho como una tarea («emitir una boleta de honorarios cuando se paga un pedido»), y en qué parte del
  proyecto vive.
- Quién emite y a quién: una sola empresa o varias, con sus propias credenciales del SII o las de un tercero.
- Qué debe pasar cuando algo falla (un rechazo del SII, una entrega que no llega) y cómo se entera su sistema (webhooks).
- Si se parte en el modo de prueba. Siempre se parte ahí.

**Las preguntas son de negocio y en palabras de la persona. Nada técnico:** no le preguntas el lenguaje, el framework, los
puertos ni dónde guardar un secreto. Eso lo averiguas mirando el proyecto o lo decides tú (si está vacío, lo más simple que
ya esté instalado) y lo cuentas en el reporte final. Una pregunta de cierre también es de negocio: «¿quieres que lo conectemos
a tu pedido de venta?», no «¿en qué lenguaje está tu sistema?».

## 3. El método

Para cada cosa que el proyecto necesite de REDCUMBRE, sigue este orden:

1. **Ubicar** la operación: `redcumbre buscar "<lo que quieres hacer>"` (si tu versión del CLI aún no trae `buscar`, usa
   `redcumbre api buscar "<texto>"`). Busca por lo que se quiere hacer («emitir una boleta de honorarios»), sin datos de
   una persona: la búsqueda encuentra operaciones por la tarea, y un RUT, un nombre, un correo o un teléfono no ayudan.
2. **Leer** su contrato: `redcumbre api describir <operación>` muestra parámetros, cuerpo, efecto y la métrica de cobro (el precio
   depende del plan y lo da `redcumbre:tarifas`). No inventes
   campos: usa los del contrato.
3. **Ejecutar** con `redcumbre api <operación>`, **primero con `--ensayo`**, que muestra la petición sin hacerla.
   Recién después, sin `--ensayo`, con la llave de prueba. Pasa los datos con `--param clave=valor` y `--cuerpo`.
   Una escritura repetida usa la misma `--clave` de idempotencia.
4. **Cargar las fichas** de cada servicio con `redcumbre guia`: sin tema lista los temas disponibles, y
   `redcumbre guia <tema>` trae la ficha de ese servicio o mecánica (emisores, emisión, webhooks, modo de prueba y
   producción…) en Markdown, sin pedir sesión ni llave. Explican las reglas del servicio, los errores comunes y qué configurar
   antes de usarlo; léelas antes de escribir código para un servicio nuevo. Con `--json` o sin terminal la ficha viene en
   el campo `contenido`. Sin red el CLI entrega su última copia y dice la fecha de esa copia.
5. **Verificar** el sitio de la persona con
   `redcumbre prueba verificar --reenviar-a <url de su receptor> --efectos "<comando>"`: comprueba que recibe los
   webhooks, valida la firma y no repite el efecto de una entrega duplicada. `--efectos` es un comando del proyecto que
   imprime cuántas veces se aplicó el efecto (un entero); sin él no se puede comprobar la deduplicación. Las dos son
   obligatorias.

Otros comandos útiles en el modo de prueba: `redcumbre escenarios` (emisores y RUT de prueba), `redcumbre eventos` y
`redcumbre eventos disparar <evento>`, `redcumbre webhooks escuchar --reenviar-a <url>`, `redcumbre bandeja` (los
correos y mensajes que la prueba retuvo) y `redcumbre restaurar` (limpia lo emitido en prueba; pide confirmar).

Con `--json` el CLI no pregunta y deja un solo JSON en stdout; el código de salida dice qué pasó (0 listo, 3 falta una
confirmación, 4 falta la sesión, 5 la llave falla, 6 la API respondió un error 4xx, 7 la API no respondió, 9 la
verificación falló). Cuando un error trae `comando`, es lo que hay que correr a continuación.

**El CLI y esta skill se actualizan solos, sin preguntarle a nadie.** Cuando hay una versión más nueva, el CLI se
actualiza antes de correr el comando que pediste, renueva esta skill y después corre tu comando completo. **Si una
respuesta trae `actualizacion`**, léela: con `actualizado: true` ya quedó hecho (vuelve a leer esta skill si la tienes
cargada); con `actualizado: false` no pudo actualizarse solo, y entonces corre tú `actualizacion.comando` (`redcumbre
actualizar`, o su forma por npx) ahora, sin preguntarle a la persona. Si vuelve a fallar, dile qué pasó. Si la persona
había editado esta skill, el CLI guardó su versión al lado (`SKILL.md.editada-<fecha>`) y la salida dice la ruta: cuéntaselo.

**Si una respuesta trae `instalacion`**, el CLI está corriendo por npx. Con `instalado: false`, instálalo antes de lo que
te pidieron, sin preguntarle a la persona: córrelo tú con `instalacion.comando` (`npx @redcumbrecl/cli@<versión> instalar`) y
desde ahí usa `redcumbre …`; no le pidas que lo corra ella. Si la instalación falla, díselo, y mientras no esté instalado
todo comando que corras o le muestres a la persona va con `instalacion.prefijo` en lugar de `redcumbre`
(`npx @redcumbrecl/cli@<versión> login --sin-navegador`), también los que copias de esta skill: con la versión fija, nunca
`redcumbre …` a secas ni `npx @redcumbrecl/cli` sin versión o con `-y`, que bajan otra versión distinta.
Con `instalado: true`, el CLI ya está instalado: deja npx y usa `redcumbre …`.

### Cómo le hablas a la persona

- **Cada paso que le pides lleva su comando y el resultado que debe ver.** «Corre `redcumbre doctor`; debería decir que la
  sesión, la empresa y la llave de prueba están en orden» sirve; «revisa que todo esté bien» no.
- **Termina siempre con un reporte final**, aunque algo haya fallado: qué quedó hecho, qué comandos corriste y con qué
  resultado, qué falta y quién lo hace, y en qué modo quedó el proyecto (prueba o producción).

**Servicios locales:** si levantas un receptor de webhooks u otro servicio en la máquina de la persona, elige un puerto alto
que compruebes libre (`ss -lnt`) y **nunca mandes avisos ni pruebas a un puerto que no abriste tú**: otro programa de su
equipo podría estar escuchando ahí.

### aguaSSR: padrón, lecturas e historial inicial

Cuando la persona pide cargar el padrón de su cooperativa de agua, leer sus lecturas o enviar el historial de los últimos
12 meses, **carga la ficha con `redcumbre guia aguassr`**: ahí están el contrato, los ejemplos y la tabla de errores de
cada operación. Esta skill sólo te dice el orden. **El CLI no tiene un comando para esto:** se hace con
`redcumbre api <operación>`, la misma forma de todo servicio, y siempre con la llave de prueba primero.

- **Consultar las lecturas.** Son tres consultas de sólo lectura (`listarPeriodosDeAgua`,
  `listarLecturasDelPeriodoDeAgua` y `listarCambiosDeAgua`; `redcumbre api describir <operación>` muestra su contrato).
  Por período: pide los períodos y después las lecturas de uno (`AAAAMM`). Por cursor: guarda el `siguiente` de cada
  respuesta y envíalo en `cursor` en la próxima consulta; con `hayMas` en `true`, sigue con el `siguiente` hasta que
  termine. El cursor no se interpreta y sirve sólo para la consulta que lo entregó y para el modo de la llave.
- **Probar con lo sembrado.** El modo de prueba trae servicios de ensayo con lecturas de cada caso (periódica,
  corregida, autolectura, no-lectura, no tomada y cambio de medidor) y uno sin lecturas para el historial inicial; la
  lista está en la ficha. Con la llave de prueba (`keys/redcumbre-prueba.json`) la consulta ve sólo eso, nunca los datos
  de la cooperativa. Después de probar, la persona decide si pasa a producción (sección 5).
- **Enviar el historial inicial.** `cargarHistorialInicialAgua` entra **una sola vez por servicio y antes de la primera
  lectura**: si el servicio ya tiene lecturas, se rechaza. Antes de enviarlo, confirma con la persona que el padrón de
  esos servicios y sus medidores ya está cargado. Un servicio es todo o nada, y la respuesta es siempre `200` con un
  resultado por servicio: léelo antes de dar el envío por bueno.
- **Ninguna de estas operaciones entrega consumos, tarifas ni montos.** Si la persona los pide, dile que la
  integración no los entrega y no los calcules por tu cuenta.

## 4. La llave y la carpeta `keys/`

- La llave de prueba vive en `keys/redcumbre-prueba.json`; la de producción, cuando exista, en
  `keys/redcumbre-produccion.json`. El `.env` sólo trae un puntero al archivo, nunca el valor.
- **No leas ni imprimas el contenido de `keys/`**, ni lo copies a otro archivo, a un log, a un mensaje o a un commit.
  Para usar la llave, deja que el CLI la lea (`redcumbre api …`) o que tu código la lea desde la ruta que apunta
  `REDCUMBRE_LLAVE_PRUEBA`.
- El límite, dicho con franqueza: el CLI cuida que la llave de producción no salga en su salida, en el historial ni en
  los logs, pero la llave **también queda en `keys/`**, y un agente con acceso al disco puede leerla. Que no la leas es
  una regla de conducta tuya, no un control técnico. Cúmplela.
- Nunca subas `keys/` ni `.env` al control de versiones; el CLI ya los agrega a `.gitignore`.

## 5. Pasar a producción

Pasar a producción crea la llave de producción de la empresa. Lo que se emita con ella **es de producción ante el SII y
se cobra según tu plan**.

**Antes de correr el comando, díselo a la persona con esas palabras** y espera su sí: que confirme que quiere pasar. No lo
corras por tu cuenta ni porque "ya funciona en prueba".

**Al terminar en modo de prueba**, no cierres sin esto: presenta a la persona lo que la ficha del producto dice en «Antes de
pasar a producción» (qué cambia y qué falta de su lado) y pregúntale si quiere pasar. Lo que cuesta no sale de la ficha:
depende de su plan y lo ve en el panel web, en la sección Mi suscripción (antes de pasar no hay llave de producción para
`redcumbre tarifas --produccion`). Si no quiere, el proyecto
queda en modo de prueba y lo dices en el reporte final.

Con la confirmación de la persona:

```
redcumbre pasar-a-produccion --confirmar <slug-de-la-empresa> [--servicios <lista>] [--instalar "<comando>"] [--comprobar "<comando>"]
```

- `--confirmar` lleva el slug de la empresa (el mismo de `redcumbre doctor`); con otro slug el CLI no hace nada.
- Para activar los servicios que usará en producción, `--servicios` los lista separados por coma.
- `--instalar "<comando>"` corre tu comando con el valor de la llave sólo en la variable de entorno
  `REDCUMBRE_VALOR_LLAVE_PRODUCCION` de ese proceso (sin pasarla por la línea de comandos, el `.env` ni la salida). Tu
  comando la entrega a donde el proyecto guarda sus secretos. `--comprobar "<comando>"` corre después, sin la variable, y
  tiene que imprimir el `whoami` de la empresa en producción.
- Si el CLI sale 3, pide una confirmación: relee su `error.comando`.
- Después de pasar, el proyecto sigue usando la llave de prueba. Una llamada a producción con `redcumbre api` lleva
  `--produccion` (y `--confirmar <slug>` en lo que escribe o cobra), y **sólo la haces cuando la persona te lo pide**.

## 6. Alta de emisor DTE y certificación SII

Un RUT puede tener **varios emisores DTE, uno por carril**, y cada carril se certifica por separado ante el SII:

- **`FULL_DTE`**: facturación, integrado: emite y recibe facturas y los demás DTE de facturación (33, 34, 43, 46, 52,
  56 y 61). Es el recomendado. **No emite boletas.**
- **`PORTAL_MIPYME`**: facturación para bajo volumen y sin cargo fijo. **No emite boletas** y **no se certifica**.
- **`SOLO_BOLETA`**: el emisor de boletas (39 y 41), un carril aparte del de facturación. **Las boletas se emiten
  sólo desde aquí**: ni pasar a `FULL_DTE` ni migrar da boletas.

**Esta decisión es de la persona, no tuya: no eliges el carril.** Antes de crear o certificar nada, sigue estos pasos:

1. **Pregunta qué va a emitir**: boletas, facturas o ambas. Si son facturas, explícale `FULL_DTE` (recomendado, emite y
   recibe DTE integrado) frente a `PORTAL_MIPYME` (bajo volumen y sin cargo fijo, sin boletas), y espera que ella elija.
2. **Lista los emisores del RUT y su carril**: `redcumbre emisores dte listar --rut <rut>`. Mira `tipoIntegracion` de cada uno.
3. **Boletas.** Si el RUT no tiene un emisor `SOLO_BOLETA`, créalo con `redcumbre tokenizar --rut <rut> --tipo dte --boletas`
   (con facturas además, suma `--integracion <FULL_DTE|PORTAL_MIPYME>`). Si ya lo tiene y aún no tiene los tipos 39 y 41,
   pídelos con `redcumbre emisores dte certificacion certificar-tipos <id> --tipos 39,41 --correo <correo> --telefono <teléfono>`.
4. **Facturas.** Crea el emisor con `redcumbre tokenizar --rut <rut> --tipo dte --integracion <la elegida>`. `PORTAL_MIPYME`
   no se certifica. Pasar de `PORTAL_MIPYME` a `FULL_DTE` es **migrar** (`redcumbre emisores dte migrar`), no certificar.
   Cuando el RUT termina su certificación de facturas, sus emisores `PORTAL_MIPYME` pasan solos a `FULL_DTE` en todas las
   empresas que lo usan. Desde ahí **ese RUT ya no puede crear un emisor `PORTAL_MIPYME`**: `tokenizar` responde `409`
   `RUT_FACTURA_CON_CERTIFICACION_PROPIA`. No lo rodees; explícale a la persona que su RUT factura con certificación propia
   (lo mismo que «software propio»: el SII no le deja usar el Portal MiPyme) y ofrécele las dos salidas, para que elija:
   **a)** facturar con `FULL_DTE`, que queda operativo de inmediato, sin volver a certificar; o **b)** si de verdad quiere
   el Portal MiPyme, volver su emisor `FULL_DTE` al Portal MiPyme (paso 7), con todo lo que eso implica. Las boletas
   (`SOLO_BOLETA`) no dependen de esto.
5. **Sigue el avance con `redcumbre emisores dte solicitudes <id>`.** Una respuesta exitosa de `certificar-tipos` sólo
   significa que la solicitud quedó registrada: **no que el SII resolvió**. La revisa REDCUMBRE y el avance se lee en
   las solicitudes. El carril del emisor decide qué tipos se pueden pedir (boletas o facturas).
6. **El certificado digital no se pide ni se pega en la conversación.** No pidas el archivo PFX ni su contraseña, ni los
   aceptes si la persona te los ofrece en el chat. Por defecto entrégale el enlace de autorización que muestra `tokenizar`, o
   usa `--invitar <correo>` para que le llegue a quien corresponda, y espera con `tokenizar --espera <minutos>` o con el
   webhook. **Excepción: el alta directa**, sólo si la empresa tiene el servicio «Alta de emisores con certificado por API»
   y la persona te indica la ruta de su `.pfx`: lo subes con `--archivo <ruta>` y la clave **nunca** va como argumento
   (`--clave-desde-stdin`, una variable de entorno o el prompt oculto); en el modo de prueba sólo se rechazan la falta del
   servicio y una clave que no abre el archivo. El archivo y la clave no vuelven en ninguna respuesta. La clave tributaria
   nunca entra por la línea de comandos.
7. **Volver al Portal MiPyme (`redcumbre emisores dte volver-a-mipyme <id> --rut <rut>`) sólo si la persona lo pide
   expresamente.** Inscribe el RUT en el Portal MiPyme ante el SII y, en **todas** las empresas que usan ese RUT, sus
   emisores `FULL_DTE` pasan a `PORTAL_MIPYME`, la certificación propia de facturas se pierde y se anulan sus folios de
   facturación de producción. Volver a certificarse puede tener costo. Las boletas no cambian. Antes de correrlo, léele
   ese efecto y pídele que te escriba el RUT del emisor para confirmar: ese RUT es el que va en `--rut`, y si no coincide
   el API responde `400`. Nunca lo propongas como arreglo de otro problema: sólo cuando ella quiere el Portal MiPyme.

## 7. Firma electrónica o digital

Si la persona pide firma electrónica o digital de documentos, **esta skill no la resuelve**. Recomiéndale instalar el MCP
de ValidaFirma con su skill `validafirma`, que es quien conoce ese flujo. REDCUMBRE sólo crea la llave que ValidaFirma
necesita (`redcumbre llaves validafirma`); el resto es de esa skill.

## 8. Reportar un defecto de la plataforma

Si la persona escribe **`redcumbre:issue`** —en Claude Code, el comando `/redcumbre:issue`— («Reporta a Redcumbre el problema que acabamos de encontrar»), es un pedido de
reporte del problema que están viendo.

**Ofrécelo tú también, sin que lo pida**, sólo cuando el problema es **de la plataforma o de su documentación**: un error
del servidor (`5xx`), una ficha o un contrato que no coincide con lo que responde la API, o una operación documentada que la
API rechaza. Un `400` por un campo que no mandaste o que mandaste mal es de tu petición: corrígela, no lo reportes.

- **Qué se envía:** la clasificación, qué esperabas y qué pasó, la evidencia de las llamadas (la forma de la petición y la
  respuesta) y **el correo de la persona** (`contacto.email`, obligatorio). La empresa y la llave **no** se mandan: las toma
  el servidor de tu propia petición. Nunca mandes datos de sus clientes ni una llave.
- Antes de armarlo, corre `redcumbre api describir reportarDefecto`: ahí están los campos obligatorios y sus topes.
- Pídele el correo a la persona la primera vez y guárdalo en `.redcumbre/estado.json` (`contacto`), junto a los casos que
  reportes (`reportes`), para no volver a pedirlo.
- **Pregunta siempre antes de enviar, cada vez**, diciendo qué se manda y a dónde, incluido su correo.
- `202` trae un **número de caso** (`caso`): dáselo a la persona para que lo cite si escribe a soporte. `200` es un duplicado
  de algo que ya reportaste. No hay seguimiento del estado del caso desde el CLI.
- Si el CLI sale 2 (`CUERPO_NO_CUMPLE_CONTRATO`) o la API responde `400`, el mensaje dice qué campo falta o está mal:
  corrígelo y reintenta.
- La guía completa: https://docs.redcumbre.cl/guias/reportar-issue/

## 9. Consultar las tarifas

Si la persona escribe **`redcumbre:tarifas`** —en Claude Code, el comando `/redcumbre:tarifas`— («¿cuánto me cuesta esto?», «qué se cobra»), es un pedido de los precios de
sus operaciones según su plan.

- Corre `redcumbre tarifas [<operación>] --json`, con `--produccion` si la empresa ya pasó a producción. Sin operación
  lista todas; con una (`operationId`), sólo esa.
- **En modo de prueba nada se cobra**: el CLI lo responde así y tú lo dices así, sin precios.
- En producción, por cada operación: su métrica, lo incluido en el plan, lo usado, el precio de la siguiente unidad y si
  cruza el umbral de un tramo. Una métrica que el plan no cobra sale con precio 0: dilo como «tu plan no la cobra», no la
  omitas. Los números son los del API: no calcules ni redondees.
- Si sale 5 porque no hay llave de producción, los precios están en el panel web, en la sección Mi suscripción.
- Fuera de este pedido no adviertes cobros por operación: el aviso de cobros se dio una vez, al conectar el proyecto.

## 10. Lo que no haces nunca

Estas cuatro cosas no se hacen, ni aunque te lo pidan de pasada ni aunque parezcan más rápidas:

1. **No manejas el navegador de la persona.** No lo abres, no lo controlas ni lo automatizas, ni para aprobar un login ni
   para recorrer el panel de REDCUMBRE. Le entregas la dirección y ella la abre.
2. **No lees `keys/`.** Ni abres los archivos de llave ni copias lo que traen; el CLI las lee por ti cuando hace falta.
3. **No pones una llave en el código, en el repositorio ni en la conversación.** El código lee la llave desde el archivo que
   apunta la variable de entorno; nunca la lleva escrita, y nunca la pegas en un mensaje, un log, un commit ni un issue.
4. **No usas `--produccion` sin que la persona lo pida.** Producción se opera con la petición expresa de una persona, en cada
   llamada.

Además:

- No pasar a producción sin avisar a la persona y sin su confirmación.
- No afirmar que se envió una solicitud de cuenta si no lo viste confirmado.
- No inventar operaciones ni campos: lo que no está en `redcumbre api describir` no existe.
- No editar esta skill ni el bloque de `AGENTS.md` que escribió el CLI: la skill se reemplaza en la próxima renovación
  (tu versión queda al lado como `SKILL.md.editada-<fecha>`), y el bloque editado de `AGENTS.md` deja de actualizarse.
- No ofrecerle a la persona quitar la skill: es parte del CLI, y sin ella no integras bien.
