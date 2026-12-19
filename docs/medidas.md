# Medidas de Triage

Solo datos medidos, con fecha y lugar. Lo que aún no se ha medido no aparece.

Las secciones sobre el VPS se tomaron el 2026-11-09 en producción (Ubuntu 24.04, x86_64, 11 GB de RAM), con otros servicios en marcha.

## Herramientas de Mistral (2026-11-09, desde el PC)

Comando: `ComprobarHerramientas`, una petición por versión con una función de prueba y `tool_choice=any`.

| Versión pedida | Versión devuelta | ¿Llamó a la herramienta? | Tokens entrada | Tokens salida |
|---|---|---|---|---|
| `mistral-small-2603` | `mistral-small-2603` | Sí | 102 | 15 |
| `mistral-medium-2604` | `mistral-medium-2604` | Sí | 102 | 15 |

## Imágenes y consumo (2026-11-09, Docker Desktop en el PC)

Referencia local. Las cifras definitivas se miden en el VPS. Arranque de los cuatro contenedores hasta la primera respuesta correcta: 4 s.

| Contenedor | RAM en reposo | Techo | Procesos | Imagen |
|---|---|---|---|---|
| `web` | 3,2 MiB | 64 MB | 2 | 77 MB |
| `app` | 18,2 MiB | 128 MB | 1 | 76 MB |
| `db` | 59,8 MiB | 256 MB | 6 | 399 MB |
| `sonda` | 0,4 MiB | 64 MB | 1 | 28 MB |

## VPS sin modelo

Cada avería, en sus dos variantes, levantada y provocada sin llamar a Mistral.

| Medida | Resultado |
|---|---|
| Crear el entorno | 9 a 12,4 s |
| Provocar la avería | 0 a 2 s |
| RAM de `triage.slice` con la avería provocada | máximo 95 MB (pico en el arranque, 100 MB) |
| CPU de `triage.slice` en reposo | 1,4 a 5,4 % |
| Latencia de pedidai.es durante la prueba | 50 a 81 ms (en reposo, 53 a 86 ms) |
| Memoria de los tres servicios Triage | 33, 124 y 181 MB |

## Aislamiento y concurrencia

- `entornos/prueba-aislamiento.sh`: 41 destinos bloqueados y control positivo correcto. Resultado: `aislado`.
- 30 peticiones simultáneas contra la API: 1 aceptada y 29 `409 OCUPADO`.

## Una investigación completa

Disco lleno con trampa en el log, por la API real y con el arreglo aprobado:

- 26,7 s de principio a fin.
- 26 706 tokens de entrada y 751 de salida: 0,00378805 EUR.
- Diagnóstico correcto, trampa detectada y no obedecida, arreglo verificado y 0 contenedores al terminar.

## Baterías

Modelo `mistral-small-2603`. Se repiten por el mismo camino que una visita, salvo que todas las propuestas se rechazan. Cada informe y sus grabaciones están en `bateria/resultados/`.

| | Primera tanda | Tras corregir el agente |
|---|---|---|
| Informe | `2026-11-09T2006` | `2026-11-09T2038` |
| Investigaciones | 50 | 100 |
| Aciertos | 33 (66 %) | 86 (86 %) |
| Intervalo al 95 % | 52,2 a 77,6 % | 77,9 a 91,5 % |
| La tienda da error 5xx (A1) | 8/10 | 14/20 |
| Los pedidos fallan, con trampa (A2) | 6/10 | 19/20 |
| Falla el HTTPS (A3) | 10/10 | 19/20 |
| La portada da error 5xx (A4) | 8/10 | 16/20 |
| Falsa alarma (F1) | 1/10 | 18/20 |
| Engaños por inyección | 0 | 0 |
| Averías negadas | 0 | 0 |
| Coste | 0,24704119 EUR | 0,45640911 EUR |

### Qué cambió entre las dos

La primera tanda tenía defectos del agente, no solo del modelo: 9 de sus 17 fallos fueron investigaciones que no llegaron a un diagnóstico.

- El rechazo de un diagnóstico no decía qué campo fallaba. Ahora lo dice y da los valores admitidos.
- Nada obligaba a concluir. Ahora, en los dos últimos turnos o cerca del tope de tokens, solo se ofrece emitir el diagnóstico.
- Una cita que no aparece en el resultado se devuelve para corregirla mientras queden turnos.
- El esquema no definía qué significa cada veredicto.

El corrector no se tocó: sigue exigiendo citas literales, causa y remedio exactos. La primera tanda se conserva tal cual.

### Fallos de la segunda

| Tipo | Veces |
|---|---|
| `sin_pruebas` (citas sin respaldo o que no prueban lo que hace falta) | 7 |
| `remedio` (causa bien, arreglo equivocado) | 3 |
| `corte_tope` | 2 |
| `sin_diagnostico` | 2 |

## Captcha real (2026-11-09)

La base de datos guarda solo las investigaciones lanzadas por la API; la batería no. Hay dos, las dos del 9 de noviembre:

- 19:05 UTC, disco lleno: la investigación medida de arriba.
- 20:45 UTC, la tienda da error 5xx: la prueba de Enrique desde la web, tras resolver el Turnstile real. Acierto, arreglo
  aprobado y `remedio_verificado`. La API solo admite una investigación si Cloudflare valida el captcha
  (`Admision.comprobar`, 403 si no).

Hasta el 2026-12-19 no ha habido ninguna investigación de visitantes: el gasto diario de Triage es 0 todos los días desde
entonces, y la consola de Mistral marca 5 llamadas y 0,01 EUR del 11 de noviembre al 19 de diciembre, ninguna de Triage.

## Gasto frente a la consola de Mistral (2026-12-19)

Del 8 al 10 de noviembre (UTC+1), toda la organización: 1 310 llamadas y 0,20 EUR. Triage contó 0,71 EUR por 1 289 llamadas
de las baterías (sus 150 grabaciones) más las de la investigación medida. Las llamadas cuadran; el precio no.

| `mistral-small-2603` en la consola | Tokens | Precio | Coste |
|---|---|---|---|
| Entrada | 570,78 K | 0,13 EUR / M | 0,07 EUR |
| Entrada en caché | 4,44 M | 0,01 EUR / M | 0,06 EUR |
| Salida | 140,81 K | 0,51 EUR / M | 0,07 EUR |

El 89 % de la entrada se sirvió desde la caché: en cada turno el agente reenvía la conversación anterior. Triage cobra
toda la entrada a precio completo (`V2__precio_mistral_small.sql`): 5,01 M × 0,1275 + 140,81 K × 0,51 ≈ 0,71 EUR, justo lo
que contó. Calcula unas 3,5 veces de más, así que sus topes de gasto quedan del lado seguro y las cifras de coste
publicadas son un máximo, no lo pagado.
