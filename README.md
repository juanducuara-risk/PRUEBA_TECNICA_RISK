# Prueba técnica — Facturación

## Enfoque

Primero hice un diagnóstico del repositorio. Posteriormente contrasté cada hallazgo contra el código antes de plantear la solución.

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
- resultados inciertos de la pasarela;
- ausencia de pruebas específicas para las reglas críticas.

Los hallazgos están documentados en `HALLAZGOS.md` y el trabajo técnico propuesto está detallado en `PLAN_IMPLEMENTACION.md`.

## Estado de implementación

**Las correcciones propuestas no fueron implementadas en esta entrega.**

El trabajo se enfocó en el análisis del código existente, la comprobación de los hallazgos, la priorización por riesgo y la definición de una ruta técnica concreta. De esta forma, las propuestas pueden convertirse posteriormente en tareas de implementación sin presentar como realizadas modificaciones que todavía no existen.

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

1. Implementar concurrencia e idempotencia.
2. Implementar RF-4 y sus códigos de negocio.
3. Corregir el ciclo de vida de `FacturacionDbContext`.
4. Corregir paginación y contrato HTTP.
5. Completar manejo de errores y estados del frontend.
6. Agregar las pruebas unitarias de las reglas críticas.
