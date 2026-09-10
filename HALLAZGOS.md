# HALLAZGOS — Revisión del repositorio base

## 1. Alcance y criterio de revisión

El objetivo de esta revisión fue **entender el repositorio, comprobar los problemas reportados, identificar problemas adicionales y definir una ruta de corrección priorizada**.

La entrega documental no representa una implementación de las correcciones. **Los hallazgos y las soluciones propuestas no se consideran ejecutados** mientras el cambio no exista en el repositorio y pueda verificarse.

Se utiliza esta distinción:

- **Reportado:** problema o riesgo señalado por el enunciado de la prueba.
- **Verificado:** comportamiento comprobado en el código base.
- **Riesgo:** consecuencia técnica o funcional que puede producir el comportamiento observado.
- **Estado:** `No corregido — análisis y propuesta`.

### Criticidad

- **CRÍTICA:** puede producir doble cobro, pérdida financiera o incumplimiento de una regla que protege directamente la operación de cobro.
- **ALTA:** afecta un requerimiento funcional importante, integridad de datos, contrato API, concurrencia o capacidad operativa.
- **MEDIA:** afecta resiliencia, mantenibilidad, manejo de errores, cancelación o calidad técnica sin impacto financiero directo demostrado.
- **BAJA:** mejora de limpieza, legibilidad o mantenibilidad con impacto funcional bajo.

> **Criterio de priorización:** primero se protege la integridad del cobro; después se corrigen los requerimientos funcionales y contratos; finalmente se atienden mejoras de calidad y optimización.

## 2. Hallazgos verificados

### H-01 — Falta de control de concurrencia e idempotencia en el reintento

- **Criticidad:** CRÍTICA
- **Relacionado:** RF-3, RF-4
- **Ubicación:** `api/Facturacion.Api/Services/ChargeRetryService.cs`
- **Verificación:** **Confirmado.**
- **Qué sucede:** `RetryAsync()` obtiene el `Charge` y puede llegar a `IPaymentGateway.ChargeAsync()` sin una toma de control persistida del cobro que impida que otra solicitud concurrente haga lo mismo.
- **Riesgo:** dos solicitudes simultáneas pueden intentar cobrar el mismo cobro. El bloqueo visual del frontend no constituye una garantía de integridad.
- **Estado:** **Parcialmente corregido.**

- - **Implementación realizada:** se incorporó una transición persistida de `Failed` a `InProgress` antes de invocar la pasarela y un `ConcurrencyToken` configurado como token de concurrencia en EF Core.
- **Validación realizada:** se verificó manualmente que el flujo de reintento funciona correctamente en los escenarios de éxito, rechazo y timeout.
- **Pendiente:** la idempotencia completa frente a la pasarela externa continúa pendiente. La implementación actual controla la concurrencia sobre el estado local, pero no incorpora todavía una identidad idempotente estable reconocida por el tercero.

- **Punto para sustentación:** concurrencia e idempotencia son mecanismos relacionados, pero distintos: la primera evita que dos procesos tomen el mismo trabajo; la segunda permite reconocer/repetir una misma operación lógica sin producir un segundo efecto.

### H-02 — Las reglas de RF-4 no están centralizadas ni aplicadas antes del cobro

- **Criticidad:** CRÍTICA
- **Relacionado:** RF-4
- **Ubicación:** `api/Facturacion.Api/Services/ChargeRetryService.cs`
- **Verificación:** **Confirmado.**
- **Qué sucede:** el flujo no concentra las precondiciones del reintento en una política de negocio que valide, antes de consumir la pasarela, estados no permitidos, máximo de intentos, motivo `TarjetaVencida`, operación en curso y coincidencia del monto.
- **Riesgo:** una solicitud puede avanzar hacia la pasarela cuando el negocio exige rechazarla.
- **Estado:** **Parcialmente corregido.**
- - **Implementación realizada:** el flujo valida que el cobro se encuentre en estado `Failed` y que no haya alcanzado el máximo configurado de intentos antes de invocar la pasarela.
- **Validación realizada:** se comprobó manualmente que un cobro pagado no puede reintentarse y que un cobro con el máximo de intentos permitido es rechazado.
- **Pendiente:** las reglas todavía no están concentradas en una política de dominio independiente. También quedan pendientes las validaciones específicas de `TarjetaVencida` y diferencia de monto definidas inicialmente para RF-4.

### H-03 — `FacturacionDbContext` registrado con ciclo de vida Singleton

- **Criticidad:** ALTA
- **Relacionado:** arquitectura, calidad de código, sustentación pregunta 8
- **Ubicación:** `api/Facturacion.Api/Program.cs`
- **Verificación:** **Confirmado.**
- **Qué sucede:** `AddDbContext<FacturacionDbContext>` está configurado con `ServiceLifetime.Singleton`.
- **Riesgo:** `DbContext` no está diseñado para ser compartido entre solicitudes concurrentes. Esto puede producir problemas de concurrencia, acumulación del `ChangeTracker` y un alcance de datos incorrecto.
- **Estado:** **Corregido.**
- **Implementación realizada:** se eliminó el registro Singleton y `FacturacionDbContext` utiliza el ciclo de vida Scoped predeterminado de `AddDbContext`.
- **Validación realizada:** la aplicación inicia correctamente y las operaciones de consulta y reintento funcionan con el nuevo ciclo de vida.

### H-04 — Paginación aplicada después de materializar la consulta y sin `TotalCount`

- **Criticidad:** ALTA
- **Relacionado:** RF-1
- **Ubicación:** `api/Facturacion.Api/Program.cs`
- **Verificación:** **Confirmado.**
- **Qué sucede:** `/api/charges` materializa los datos antes de aplicar filtros/paginación y posteriormente usa `Skip()`/`Take()` sobre la colección en memoria. El contrato tampoco devuelve el total filtrado.
- **Riesgo:** se transfieren y mantienen en memoria registros innecesarios; además, el frontend no puede calcular correctamente el total de resultados.
- **Estado:** **No corregido — análisis y propuesta.**
- **Propuesta:** mantener un `IQueryable`, aplicar filtros y ordenamiento antes de materializar, ejecutar `CountAsync()` sobre la consulta filtrada y después `Skip/Take`. El contrato debe devolver `Items`, `TotalCount`, `PageIndex` y `PageSize`.

### H-05 — Consulta de detalle con bloqueo síncrono y consulta adicional

- **Criticidad:** ALTA
- **Relacionado:** RF-2, calidad de código
- **Ubicación:** `api/Facturacion.Api/Program.cs`
- **Verificación:** **Confirmado.**
- **Qué sucede:** el detalle utiliza `FirstAsync(...).Result` y posteriormente realiza otra consulta para los intentos.
- **Riesgo:** se mezcla ejecución síncrona con asíncrona y se dificulta controlar de forma explícita la consulta y su cancelación.
- **Estado:** **No corregido — análisis y propuesta.**
- **Propuesta:** trasladar la consulta al servicio de aplicación y utilizar `FirstOrDefaultAsync(cancellationToken)` con una proyección explícita al DTO. La forma final de la consulta debe verificarse con el SQL generado por EF Core, no asumirse.

### H-06 — Criterio de zona horaria inconsistente

- **Criticidad:** ALTA
- **Relacionado:** RF-1 y requisito transversal de fechas
- **Ubicación:** `api/Facturacion.Api/Services/ChargeRetryService.cs`, `api/Facturacion.Api/Program.cs`, `web/src/app/charges/charges-list/charges-list.ts`
- **Verificación:** **Confirmado como riesgo técnico; el impacto exacto del filtro debe validarse con los datos sembrados.**
- **Qué sucede:** existen valores generados con `DateTime.Now` y otros con `DateTime.UtcNow`; el frontend construye fechas locales y las transforma mediante `toISOString()`; la API no establece explícitamente una política única para interpretar los límites de fecha.
- **Riesgo:** el mismo instante puede representarse de forma distinta entre navegador, API, SQLite y pasarela, provocando límites de búsqueda incorrectos.
- **Estado:** **No corregido — análisis y propuesta.**
- **Propuesta:** definir una convención única, preferiblemente UTC para persistencia y transporte, y convertir a zona local únicamente en presentación o construcción de filtros. La conversión concreta debe hacerse después de establecer qué zona representa cada campo.
- **Nota:** este hallazgo **no requiere crear un archivo nuevo por sí mismo**. El ajuste afecta código existente en los archivos indicados y debe acompañarse de una prueba con los casos borde sembrados.

### H-07 — El componente Angular realiza directamente operaciones HTTP

- **Criticidad:** ALTA
- **Relacionado:** arquitectura frontend y requerimiento de servicio HTTP dedicado
- **Ubicación:** `web/src/app/charges/charges-list/charges-list.ts`
- **Verificación:** **Confirmado.**
- **Qué sucede:** `ChargesList` inyecta `HttpClient`, construye URLs y usa `http://localhost:5080` directamente, aunque ya existe `ChargesService` y este obtiene `baseUrl` desde `environment`.
- **Riesgo:** se mezclan responsabilidades de presentación e infraestructura, se duplica lógica y se dificulta probar el componente.
- **Estado:** **No corregido — análisis y propuesta.**
- **Propuesta:** modificar el componente para consumir `ChargesService` exclusivamente y mantener la URL base en `environment`.

### H-08 — Tipado débil y paginación trasladada al cliente

- **Criticidad:** ALTA
- **Relacionado:** RF-1 y requerimientos de Angular 21
- **Ubicación:** `web/src/app/charges/charges-list/charges-list.ts`
- **Verificación:** **Confirmado.**
- **Qué sucede:** la bandeja utiliza `signal<any[]>([])`, respuestas HTTP tipadas como `any`, solicita `pageSize=500` y después pagina mediante `slice()` en el navegador.
- **Riesgo:** se pierde seguridad de tipos y se contradice el objetivo de paginación en servidor.
- **Estado:** **No corregido — análisis y propuesta.**
- **Propuesta:** utilizar contratos tipados, consumir el resultado paginado del backend y manejar `page`, `pageSize` y `TotalCount` desde la API.

### H-09 — El frontend marca el cobro como pagado antes de conocer el resultado

- **Criticidad:** CRÍTICA
- **Relacionado:** RF-3, manejo de errores
- **Ubicación:** `web/src/app/charges/charges-list/charges-list.ts`
- **Verificación:** **Confirmado.**
- **Qué sucede:** `reintentar()` modifica el estado visual a `paid` antes de que finalice la petición al backend.
- **Riesgo:** la pantalla puede mostrar un cobro como pagado aunque el backend lo rechace, falle o todavía esté procesándolo.
- **Estado:** **No corregido — análisis y propuesta.**
- **Propuesta:** representar explícitamente `retrying`/`InProgress` y actualizar el estado definitivo únicamente con la respuesta del backend. El frontend puede bloquear el botón, pero no decide el resultado financiero.

### H-10 — Interceptor de errores sin manejo centralizado efectivo

- **Criticidad:** MEDIA
- **Relacionado:** manejo de errores y contrato HTTP
- **Ubicación:** `web/src/app/interceptors/error.interceptor.ts`
- **Verificación:** **Confirmado.**
- **Qué sucede:** existe el interceptor, pero no contiene el tratamiento necesario para interpretar de forma centralizada las respuestas de error del backend.
- **Riesgo:** errores de negocio y errores técnicos pueden terminar presentándose de forma indistinguible o quedar sin tratamiento consistente.
- **Estado:** **No corregido — análisis y propuesta.**
- **Propuesta:** centralizar la interpretación del contrato de error (`ProblemDetails` y extensiones como `errorCode`) y dejar al componente únicamente la reacción de UI necesaria.

### H-11 — Uso de `any` en el frontend

- **Criticidad:** MEDIA
- **Relacionado:** requerimiento de tipado estricto
- **Ubicación:** `web/src/app/charges/charges-list/charges-list.ts`
- **Verificación:** **Confirmado.**
- **Qué sucede:** se utilizan tipos `any` en estado y respuestas HTTP.
- **Riesgo:** errores de contrato pueden pasar inadvertidos durante compilación y mantenimiento.
- **Estado:** **No corregido — análisis y propuesta.**
- **Propuesta:** tipar las respuestas y el estado con interfaces/DTOs equivalentes al contrato real de la API.

### H-12 — Flujo de filtros sin debounce/cancelación explícita

- **Criticidad:** ALTA
- **Relacionado:** requerimientos de Angular 21
- **Ubicación:** `web/src/app/charges/charges-list/charges-list.ts`
- **Verificación:** **Confirmado como ausencia en el flujo actual.**
- **Qué sucede:** el filtrado se ejecuta desde el componente sin un flujo RxJS que aplique `debounceTime` y `switchMap` para coordinar solicitudes consecutivas.
- **Riesgo:** cambios rápidos pueden generar solicitudes innecesarias y permitir que una respuesta anterior termine afectando el estado de una búsqueda posterior.
- **Estado:** **No corregido — análisis y propuesta.**
- **Propuesta:** construir un flujo de filtros con `debounceTime`, `distinctUntilChanged` cuando corresponda y `switchMap` para cancelar el trabajo HTTP anterior.

### H-13 — Detalle solicitado dos veces desde el frontend

- **Criticidad:** MEDIA
- **Relacionado:** RF-2, eficiencia
- **Ubicación:** `web/src/app/charges/charge-detail/charge-detail.ts`
- **Verificación:** **Confirmado.**
- **Qué sucede:** el componente realiza dos solicitudes para obtener información del mismo detalle.
- **Riesgo:** tráfico innecesario, latencia adicional y comportamiento duplicado.
- **Estado:** **No corregido — análisis y propuesta.**
- **Propuesta:** realizar una única solicitud al servicio y derivar de esa respuesta el estado requerido por la vista.

### H-14 — Falta de propagación de `CancellationToken` en la API

- **Criticidad:** MEDIA
- **Relacionado:** requerimientos técnicos de .NET
- **Ubicación:** endpoints y servicios de `api/Facturacion.Api`
- **Verificación:** **Confirmado como ausencia en los flujos revisados.**
- **Qué sucede:** las operaciones asíncronas de consulta/persistencia no reciben de forma consistente el token de cancelación de la solicitud.
- **Riesgo:** puede continuar trabajo de base de datos después de que el cliente haya abandonado la solicitud.
- **Estado:** **No corregido — análisis y propuesta.**
- **Propuesta:** recibir `CancellationToken` en los endpoints y propagarlo hasta `CountAsync`, `ToListAsync`, `SaveChangesAsync` y otras operaciones compatibles. No se debe confundir cancelación HTTP con rollback de una operación externa ya enviada.

### H-15 — Excepciones de la pasarela requieren tratamiento explícito

- **Criticidad:** ALTA
- **Relacionado:** RF-3, manejo de errores
- **Ubicación:** `api/Facturacion.Api/Services/ChargeRetryService.cs` y dependencia `IPaymentGateway`
- **Verificación:** **Confirmado como necesidad del flujo; la clasificación concreta de excepciones debe ajustarse a los tipos definidos por el proyecto.**
- **Qué sucede:** la pasarela simulada puede fallar y lanzar excepciones. El flujo de reintento necesita distinguir un rechazo conocido de una excepción/transitorio y dejar un estado consistente.
- **Riesgo:** un error técnico puede terminar como respuesta no controlada o dejar un intento sin información suficiente para su recuperación.
- **Estado:** **Parcialmente corregido.**
- **Implementación realizada:** se mantiene un tratamiento explícito para `GatewayTimeoutException`. Cuando ocurre un timeout, el intento se registra, el contador se incrementa y el cobro retorna a `Failed`, evitando que quede bloqueado en `InProgress`.
- **Validación realizada:** se comprobó un escenario de timeout seguido de un reintento exitoso.
- **Pendiente:** continúa pendiente una clasificación más amplia de excepciones y la definición de una estrategia para resultados inciertos frente a la pasarela externa.

### H-16 — Estados de UI no están modelados de forma explícita

- **Criticidad:** MEDIA
- **Relacionado:** requerimientos de Angular 21
- **Ubicación:** `web/src/app/charges/charges-list/charges-list.ts` y plantilla asociada
- **Verificación:** **Confirmado como incumplimiento del enfoque requerido.**
- **Qué sucede:** el estado de la pantalla no está estructurado claramente como `loading`, `empty`, `error` y `data`.
- **Riesgo:** estados transitorios y errores pueden quedar representados de manera ambigua.
- **Estado:** **No corregido — análisis y propuesta.**
- **Propuesta:** modelar explícitamente el estado con Signals y hacer que la plantilla renderice cada estado de manera determinista.

### H-17 — Falta de pruebas unitarias de las reglas críticas

- **Criticidad:** ALTA
- **Relacionado:** requerimientos técnicos y criterios de evaluación
- **Ubicación:** proyecto de pruebas del backend
- **Verificación:** **No se identificó una cobertura específica de las reglas RF-4 equivalente a la exigida por el enunciado.**
- **Riesgo:** cambios posteriores pueden romper reglas críticas sin detección automática.
- **Estado:** **No corregido — análisis y propuesta.**
- **Propuesta:** crear al menos tres pruebas unitarias significativas sobre `PaymentRetryPolicy`: estado no permitido, máximo de intentos y `TarjetaVencida`/monto según el modelo final.

## 3. Problemas reportados vs. problemas encontrados

El enunciado ya anticipa, entre otros, errores de reintento, paginación, fechas, manejo de errores, frontend y concurrencia. Eso **no significa que todos deban documentarse automáticamente como defectos del repositorio**.

La regla utilizada en esta revisión es:

> **El enunciado define qué debemos investigar, el código determina qué podemos afirmar que existe.**

Por eso H-06, por ejemplo, se presenta como riesgo verificado y no como una afirmación absoluta de que todos los filtros fallan en cualquier fecha. La siguiente fase debe probar los casos borde con los datos sembrados.

## 4. Prioridad de ejecución propuesta

| Orden | Hallazgos | Motivo |
|---|---|---|
| 1 | H-01, H-02, H-09 | Integridad financiera y autoridad del backend |
| 2 | H-03, H-04 | Concurrencia, persistencia y RF-1 |
| 3 | H-06, H-07, H-08, H-12 | Contratos, filtros y arquitectura frontend |
| 4 | H-05, H-10, H-14, H-15, H-16 | Resiliencia y calidad técnica |
| 5 | H-13, H-17, mejoras menores | Optimización y pruebas posteriores |

**Estado global:** análisis y diseño completados. Se inició la implementación priorizada de los hallazgos críticos relacionados con el flujo de reintentos. Existen hallazgos pendientes de implementación y validación.
