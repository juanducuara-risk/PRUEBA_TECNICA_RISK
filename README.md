# Prueba técnica — Facturación

## Enfoque

Inicialmente se realizó un diagnóstico del repositorio y posteriormente cada hallazgo fue contrastado contra el código antes de definir la solución.

La revisión priorizó análisis y diagnóstico técnico antes que volumen de desarrollo. El objetivo fue identificar los riesgos reales del repositorio base, determinar su causa raíz, priorizarlos por impacto y establecer una ruta de implementación.

Una vez completado el diagnóstico, se inició la implementación priorizada de los hallazgos críticos.

## Resultado del análisis

Se identificaron problemas relacionados con:

- concurrencia e idempotencia del reintento;
- reglas de negocio de RF-4;
- ciclo de vida incorrecto de `FacturacionDbContext`;
- paginación y ausencia de `TotalCount`;
- manejo de fechas y zona horaria;
- separación de responsabilidades en API y Angular;
- tipado estricto;
- estados de UI y manejo de errores;
- resultados inciertos de la pasarela;
- ausencia de pruebas específicas para las reglas críticas.

Los hallazgos están documentados en `HALLAZGOS.md` y el trabajo técnico propuesto está detallado en `PLAN_IMPLEMENTACION.md`.

## Estado de implementación

La implementación se realiza de forma progresiva y priorizada según el riesgo identificado durante el diagnóstico.

### Primer bloque implementado

El primer bloque se enfocó en el flujo de reintento de cobros:

- corrección del ciclo de vida de `FacturacionDbContext`;
- incorporación del estado `InProgress`;
- validación del estado permitido para realizar un reintento;
- validación del máximo de intentos configurado;
- transición explícita del cobro a `InProgress` antes de procesarlo;
- retorno del cobro a `Failed` cuando la pasarela rechaza la operación;
- retorno del cobro a `Failed` cuando ocurre un timeout conocido;
- incorporación de un `ConcurrencyToken` para controlar conflictos de concurrencia locales.

Estos cambios fueron validados manualmente en escenarios de:

- reintento exitoso;
- intento de reintentar un cobro pagado;
- máximo de intentos alcanzado;
- timeout seguido de un nuevo reintento;
- rechazo normal de la pasarela.

### Pendientes

La implementación continúa pendiente para otros hallazgos identificados durante el diagnóstico, incluyendo:

- idempotencia completa frente a la pasarela externa;
- centralización completa de las reglas de RF-4;
- paginación y contrato de resultados;
- ajustes de fechas y zona horaria;
- arquitectura y tipado del frontend;
- manejo centralizado de errores;
- pruebas automatizadas de las reglas críticas.

## Decisiones principales

- El backend debe controlar las reglas de RF-4.
- La protección contra doble cobro no puede depender del frontend.
- Concurrencia e idempotencia se tratan como problemas relacionados, pero diferentes.
- Un timeout de la pasarela puede producir un resultado incierto; no debe provocar automáticamente un segundo cobro.
- La base de datos debe mantener el estado suficiente para detectar y resolver operaciones en curso.
- Angular debe consumir un servicio HTTP dedicado y manejar explícitamente `loading`, `empty`, `error` y `data`.
- La paginación debe ejecutarse en servidor y devolver el total filtrado.
- Las fechas deben seguir una única convención de zona horaria.
- Las reglas críticas deben contar con pruebas unitarias antes de considerarse terminadas.

## Pendientes prioritarios

1. Completar la estrategia de concurrencia e idempotencia frente a la pasarela externa.
2. Centralizar y completar las reglas restantes de RF-4.
3. Corregir paginación y contrato HTTP.
4. Completar manejo de fechas y zona horaria.
5. Corregir los flujos y estados del frontend.
6. Agregar pruebas automatizadas para las reglas críticas.
