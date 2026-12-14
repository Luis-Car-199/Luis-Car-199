# Business Intelligence | Diseño de reporting de pedidos

Propuesta de dashboard sobre el [ejemplo SQL sintético](../sql/README.md), elaborada con asistencia de IA. No es un informe corporativo ni un archivo Power BI implementado.

## Preguntas de negocio

- ¿Cuántos pedidos se completan por mes y canal?
- ¿Qué importe representan los pedidos completados?
- ¿Qué proporción de pedidos se completa?

## Medidas DAX propuestas

Sobre una tabla Orders importada con las columnas del ejemplo:

```dax
Pedidos = COUNTROWS(Orders)
Pedidos completados = CALCULATE([Pedidos], KEEPFILTERS(Orders[status] = "completed"))
Importe completado = DIVIDE(CALCULATE(SUM(Orders[amount_cents]), KEEPFILTERS(Orders[status] = "completed")), 100)
Tasa de finalización = DIVIDE([Pedidos completados], [Pedidos])
```

La tasa de finalización no es conversión de visitas a compra. Formato de importe en euros, tasa como porcentaje. Propuesta de página: tarjetas de KPIs, columnas por mes y canal, segmentador de periodo y tabla de detalle agregado.

Control de referencia sin filtros: 8 pedidos, 6 completados, 200 € de importe completado y 75 % de finalización. Los importes se derivan de la comprobación SQL; las medidas DAX y el dashboard no se han ejecutado en Power BI.

[Portfolio](../README.md)
