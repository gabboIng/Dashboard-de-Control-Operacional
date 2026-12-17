# Dashboard de Control Operacional de Trozos

Proyecto de portafolio (simulación educativa) para practicar **Excel avanzado, Power Query, modelado en Power BI y DAX** aplicado a control de existencias y reportabilidad operacional en una planta de aserradero.

> **Aviso importante:** todos los datos son **ficticios**. Este proyecto **no** representa información real, sistemas reales ni operaciones de CMPC ni de ninguna empresa.

## Objetivo

Construir una solución de análisis que permita:
- Monitorear existencias de trozos aserrables (con/sin corteza).
- Cuadrar 3 vías: **SAP vs Sistema vs Cancha**.
- Analizar consumos y producción/rendimiento (descortezado y aserradero).
- Controlar salidas (devoluciones, traspasos, retiros de rechazo).
- Visualizar indicadores de calidad/muestreos y cierre semanal de desviaciones.

## Estructura del repositorio

```text
.
├── README.md
├── .gitignore
├── data/
│   └── raw/                          # Datos fuente ficticios (NO editar a mano)
│       ├── Datos_Ficticios_Control_Trozos.xlsx
│       └── *.csv                     # Mismas tablas en CSV (para Power Query)
├── docs/
│   └── proyecto_dashboard_control_operacional_trozos.md   # Especificación del proyecto
├── reports/                          # Entregables (PBIX / Excel de conciliación)
└── images/                           # Capturas del dashboard
```

## Datos (raw)

Libro: `data/raw/Datos_Ficticios_Control_Trozos.xlsx` (hojas = tablas).  
También disponibles como CSV individuales en `data/raw/`.

Tablas (modelo estrella):
- **Dimensiones:** `DimFecha`, `DimProveedor`, `DimTipoTrozo`, `DimCalle`
- **Hechos:** `FactRecepciones`, `FactConsumos`, `FactProduccion`, `FactMovimientos`, `FactInventario` (snapshot), `FactCalidad`, `FactMuestreo`, `FactCierreSemanal`
- **Soporte:** `Casos_Prueba`, `README_DATA`

**Periodo simulado:** 2026-01-02 a 2026-02-20 (8 cortes semanales, viernes).  
**Unidad:** m³.  
**Regla de alerta (cuadratura):** `ABS(Desvío %) > 2%` **o** `ABS(Desvío m3) > 30 m3`.

### Casos de prueba sembrados
- **A:** descuadre 3 vías sobre umbral (2026-01-23, C01, TT01; SAP 1250 / Sistema 1240 / Cancha 1215).
- **A2:** alerta por % con m3 bajo (regla combinada).
- **B (bonus):** salto de consumo en descortezado (semana 2026-02-13, con corteza).
- **C:** proveedor con rechazo alto + retiros con estado/fecha.
- **D:** dato dudoso marcado (documento SAP faltante), **no borrado**.

## Cómo usar

1. Abrir `data/raw/Datos_Ficticios_Control_Trozos.xlsx` o conectar los CSV desde Power Query.
2. Limpiar/transformar en Power Query (tipos, catálogos, fechas).
3. Modelar en Power BI (relaciones estrella, calendario marcado).
4. Crear medidas DAX (stock vigente por snapshot, desvíos 3 vías, rendimiento, rechazo).
5. Construir las 5 páginas del dashboard + hoja de cierre semanal en Excel.

## Estado del proyecto

- [x] Especificación del proyecto
- [x] Contrato de datos (grano, claves, reglas)
- [x] Datos ficticios raw (CSV + Excel) con casos de prueba
- [ ] Limpieza/ETL en Power Query
- [ ] Modelo estrella en Power BI
- [ ] Medidas DAX validadas
- [ ] Dashboard (5 páginas)
- [ ] Conciliación/cierre semanal en Excel avanzado
- [ ] Documentación final y capturas

## Stack

- Microsoft Excel (avanzado)
- Power Query
- Power BI Desktop
- DAX

## Licencia / uso

Proyecto personal de práctica para portafolio. Datos ficticios; no usar como referencia operacional real.
