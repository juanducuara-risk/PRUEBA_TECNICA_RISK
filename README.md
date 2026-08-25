# Prueba técnica — Facturación

## Enfoque

La revisión priorizó **análisis y diagnóstico técnico antes que volumen de desarrollo**. El objetivo fue identificar los riesgos reales del repositorio base, determinar su causa raíz, priorizarlos por impacto y dejar definido el diseño necesario para corregirlos.

La prioridad principal fue **RF-3/RF-4: evitar cobros duplicados y garantizar que el backend sea la autoridad de las reglas de reintento**.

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
- resultados inciertos de la pasarela.

Los hallazgos están documentados en `HALLAZGOS.md` y el trabajo técnico propuesto está detallado en `PLAN_IMPLEMENTACION.md`.

## Estado de implementación

**Las correcciones propuestas no fueron implementadas en esta entrega.**

Mi decisión fue enfocar esfuerzo en la priorización de la calidad del diagnóstico y dejar una definición técnica suficientemente precisa para que las tareas puedan ser asignadas y ejecutadas posteriormente, evitando presentar como realizadas modificaciones que todavía no existen.

## Decisiones principales

- El backend debe controlar las reglas de RF-4.
- La protección contra doble cobro no puede depender del frontend.
- Concurrencia e idempotencia se tratan como problemas relacionados, pero diferentes.
- Un timeout de la pasarela puede producir un resultado incierto; no debe provocar automáticamente un segundo cobro.
- La base de datos debe mantener el estado suficiente para detectar y resolver operaciones en curso.
- Angular debe consumir un servicio HTTP dedicado y manejar explícitamente `loading`, `empty`, `error` y `data`.
- La paginación debe ejecutarse en servidor y devolver el total filtrado.
- Las fechas deben seguir una única convención de zona horaria.

## Pendientes prioritarios

1. Implementar concurrencia e idempotencia.
2. Implementar RF-4 y sus códigos de negocio.
3. Corregir el ciclo de vida de `FacturacionDbContext`.
4. Corregir paginación y contrato HTTP.
5. Completar manejo de errores y estados del frontend.
6. Agregar las pruebas unitarias de las reglas críticas.

