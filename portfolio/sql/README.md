# SQL Analytics | Pedidos y KPIs por canal

Demostración sintética preparada con asistencia de IA, no procedente de Línea Directa ni de otro proyecto privado.

**Pregunta:** ¿cómo evolucionan los pedidos completados y los importes de pedidos completados por mes y canal?

**Grano:** una fila por pedido; importe en céntimos; un pedido cancelado no se incluye en el importe completado. No se dispone de visitas ni usuarios: no puede calcularse conversión web.

[Script SQLite reproducible](demo.sql).

## Resultado de la ejecución de comprobación

| Mes | Canal | Pedidos | Completados | Importe completado (€) |
| --- | --- | ---: | ---: | ---: |
| 2026-01 | app | 2 | 2 | 65 |
| 2026-01 | web | 2 | 1 | 35 |
| 2026-02 | app | 2 | 1 | 30 |
| 2026-02 | web | 2 | 2 | 70 |

La consulta se ejecutó en SQLite en memoria y se contrastaron las cuatro filas con los valores esperados. Datos ficticios; no constituyen resultados de negocio reales. La muestra es demasiado pequeña para inferir tendencias generales.

[Diseño de reporting BI](../bi/README.md) · [Portfolio](../README.md)
