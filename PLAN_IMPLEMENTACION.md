# PLAN_IMPLEMENTACION — Ruta técnica propuesta

Este documento convierte los hallazgos de `HALLAZGOS.md` en tareas concretas. **No describe cambios ya realizados.** Cada acción es una propuesta para una futura implementación.

## Tipos de ajuste

- **Corrección funcional:** cambia un comportamiento que incumple un requisito.
- **Corrección de arquitectura:** separa responsabilidades o cambia dependencias/ciclos de vida.
- **Diseño de dominio:** concentra reglas de negocio en una unidad testeable.
- **Contrato API:** modifica DTOs, códigos HTTP o formato de respuesta.
- **Concurrencia/idempotencia:** protege una operación contra ejecuciones simultáneas o repetidas.
- **Persistencia/consulta:** modifica LINQ, índices, transacciones o materialización.
- **Frontend/estado:** modifica Signals, componentes o estados de UI.
- **Integración:** ajusta la comunicación con la pasarela o HTTP.
- **Resiliencia:** tratamiento de errores, cancelación y resultados inciertos.
- **Pruebas:** incorpora cobertura automatizada de reglas o integraciones.
- **Optimización:** reduce trabajo innecesario sin cambiar el comportamiento esperado.

## Plan por hallazgo

### H-01 — Concurrencia e idempotencia

**Archivos involucrados**
- Modificar: `api/Facturacion.Api/Services/ChargeRetryService.cs`
- Modificar: entidad/modelo de persistencia de `Charge` o `ChargeAttempt`, según el modelo real.
- Crear, si el diseño final lo requiere: componente/servicio de dominio para generar la identidad idempotente.

**Tipo:** concurrencia/idempotencia + diseño de dominio + persistencia.

**Solución propuesta**
1. Validar las reglas de RF-4 antes de invocar la pasarela.
2. Tomar el cobro de forma atómica: solo una solicitud debe poder pasar de `Failed` a `InProgress`.
3. Persistir una identidad estable del intento lógico.
4. Invocar la pasarela usando esa identidad si el contrato del tercero la soporta; si la pasarela simulada no la soporta, mantenerla como mecanismo interno de deduplicación y dejar documentado el límite.
5. Si el tercero responde con éxito, marcar `Paid` y registrar el intento.
6. Si existe un resultado incierto, mantener `InProgress` y resolver mediante conciliación.

**Qué sucede si no se corrige:** dos solicitudes concurrentes pueden producir dos llamadas al tercero.

> **Importante:** una transacción de SQLite protege el estado local, pero no puede deshacer un cargo externo.

### H-02 — Reglas RF-4

**Archivos involucrados**
- Modificar: `api/Facturacion.Api/Services/ChargeRetryService.cs`
- Crear: `api/Facturacion.Api/Domain/PaymentRetryPolicy.cs` — si esa carpeta/estructura no existe.
- Crear o modificar: tipos de estado/motivo, únicamente si los tipos actuales no cumplen el requisito.

**Tipo:** diseño de dominio + corrección funcional.

**Solución propuesta:** `PaymentRetryPolicy` debe recibir el estado necesario y devolver una decisión de negocio diferenciable. Debe cubrir `Paid/Cancelled`, máximo de tres intentos fallidos, `CardExpired`, reintento en curso y diferencia de monto.

**Qué sucede si no se corrige:** reglas críticas pueden quedar dispersas o no ejecutarse antes de consumir la pasarela.

### H-03 — Ciclo de vida de `FacturacionDbContext`

**Archivo:** modificar `api/Facturacion.Api/Program.cs`.

**Tipo:** corrección de arquitectura.

**Solución:** cambiar el registro del contexto a `Scoped` y revisar las dependencias que lo consumen.

**Qué sucede:** un `DbContext` Singleton puede ser compartido entre solicitudes concurrentes y retener entidades durante toda la vida de la aplicación.

### H-04 — Paginación y `TotalCount`

**Archivos involucrados**
- Modificar: `api/Facturacion.Api/Program.cs` o el servicio donde quede la consulta después de la refactorización.
- Reutilizar/modificar: DTOs existentes de la solución cuando corresponda.
- Crear: un DTO paginado genérico solo si no existe uno equivalente.

**Tipo:** persistencia/consulta + contrato API + optimización.

**Solución:** construir `IQueryable`, aplicar filtros/ordenamiento, ejecutar `CountAsync(ct)`, después `Skip/Take` y finalmente `ToListAsync(ct)`.

**Qué sucede:** el repositorio actual materializa más datos de los necesarios y no entrega al frontend el total filtrado.

### H-05 — Consulta de detalle

**Archivos involucrados**
- Modificar: `api/Facturacion.Api/Program.cs`.
- Modificar: servicio de aplicación que se cree/reutilice para consultas.

**Tipo:** corrección de arquitectura + asincronía + consulta.

**Solución:** eliminar `.Result`, utilizar `FirstOrDefaultAsync(cancellationToken)` y proyectar al DTO. La forma final de la consulta debe verificarse con el SQL generado.

**Qué sucede:** el flujo mezcla asincronía con bloqueo síncrono y realiza trabajo adicional para armar el detalle.

### H-06 — Fechas y zona horaria

**Archivos involucrados**
- Modificar: `api/Facturacion.Api/Services/ChargeRetryService.cs` si allí se generan fechas.
- Modificar: `api/Facturacion.Api/Program.cs` para interpretar los filtros.
- Modificar: `web/src/app/charges/charges-list/charges-list.ts` para construir el filtro conforme al contrato definido.

**No se requiere crear un archivo nuevo por este hallazgo.**

**Tipo:** corrección funcional + contrato de fechas.

**Solución:** definir UTC como representación de persistencia/transporte y establecer explícitamente cómo se convierten los límites de fecha del usuario. Probar casos en cambio de día.

**Qué sucede:** `Now`, `UtcNow` y `toISOString()` pueden representar el mismo momento de forma distinta.

### H-07 — Servicio HTTP dedicado

**Archivos involucrados**
- Modificar: `web/src/app/charges/charges-list/charges-list.ts`.
- Reutilizar: `web/src/app/charges/charges.service.ts`.

**Tipo:** corrección de arquitectura frontend.

**Solución:** eliminar `HttpClient` directo del componente y delegar operaciones a `ChargesService`, usando `environment` para `baseUrl`.

**Qué sucede:** el componente contiene responsabilidades de infraestructura que ya tiene un servicio dedicado.

### H-08 — Tipado y paginación frontend

**Archivos involucrados**
- Modificar: `web/src/app/charges/charges-list/charges-list.ts`.
- Modificar: `web/src/app/charges/charges.service.ts`.
- Crear/modificar interfaces de contrato solo si no existen equivalentes reutilizables.

**Tipo:** corrección funcional + tipado + contrato API.

**Solución:** eliminar `any`, consumir el contrato paginado y eliminar la paginación por `slice()`.

**Qué sucede:** el frontend solicita muchos registros para paginarlos localmente y pierde seguridad de tipos.

### H-09 — Estado del reintento

**Archivo:** modificar `web/src/app/charges/charges-list/charges-list.ts`.

**Tipo:** corrección funcional + estado de UI.

**Solución:** no establecer `paid` antes de recibir la respuesta. Representar `retrying/InProgress`, éxito y error de negocio/técnico por separado.

**Qué sucede:** la UI puede afirmar que el cobro fue exitoso cuando todavía no existe confirmación del backend.

### H-10 — Manejo centralizado de errores

**Archivo:** modificar `web/src/app/interceptors/error.interceptor.ts`.

**Tipo:** resiliencia + contrato API.

**Solución:** interpretar `ProblemDetails`, `status` y `errorCode`; diferenciar error de validación, regla de negocio, conflicto y error técnico.

**Qué sucede:** el interceptor actual no centraliza este comportamiento.

### H-11 — `any`

**Archivo:** modificar `web/src/app/charges/charges-list/charges-list.ts`.

**Tipo:** tipado/calidad.

**Solución:** reemplazar `any` por contratos explícitos.

### H-12 — Debounce y cancelación de filtros

**Archivo:** modificar `web/src/app/charges/charges-list/charges-list.ts`.

**Tipo:** frontend/estado + optimización.

**Solución:** usar RxJS para el flujo de filtros: `debounceTime`, `distinctUntilChanged` cuando aplique y `switchMap` para cancelar la solicitud anterior. Signals mantiene el estado final de la vista.

### H-13 — Solicitud duplicada del detalle

**Archivo:** modificar `web/src/app/charges/charge-detail/charge-detail.ts`.

**Tipo:** optimización.

**Solución:** realizar una sola solicitud y derivar el estado de la vista de la respuesta.

### H-14 — `CancellationToken`

**Archivos:** modificar endpoints/servicios de `api/Facturacion.Api`.

**Tipo:** resiliencia.

**Solución:** recibir `CancellationToken` y propagarlo a EF Core. No utilizarlo como mecanismo de compensación de la pasarela.

### H-15 — Excepciones de pasarela

**Archivo principal:** modificar `api/Facturacion.Api/Services/ChargeRetryService.cs`.

**Tipo:** resiliencia + integración.

**Solución:** capturar excepciones conocidas, registrar el intento y distinguir fallo confirmado de resultado incierto. No aplicar reintentos automáticos sin una estrategia idempotente.

### H-16 — Estados explícitos de UI

**Archivos:** modificar `web/src/app/charges/charges-list/charges-list.ts` y su plantilla.

**Tipo:** frontend/estado.

**Solución:** modelar con Signals los estados `loading`, `empty`, `error` y `data`; durante un reintento añadir un estado transitorio explícito.

### H-17 — Tests de reglas críticas

**Archivos:** crear/modificar proyecto de pruebas del backend.

**Tipo:** pruebas.

**Solución:** mínimo tres tests unitarios significativos sobre `PaymentRetryPolicy`. Posteriormente, un test de integración debe cubrir persistencia/concurrencia real y contrato HTTP.

---

## Orden recomendado de ejecución

1. H-01/H-02/H-09 — seguridad del reintento.
2. H-03/H-04 — persistencia, concurrencia y RF-1.
3. H-06/H-07/H-08/H-12 — contrato y frontend.
4. H-05/H-10/H-14/H-15/H-16 — resiliencia y calidad.
5. H-13/H-17 y mejoras menores.

Este orden refleja **prioridad de riesgo**, no cantidad de código.
