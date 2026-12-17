# Proyecto: Dashboard de Control Operacional de Trozos

**Contexto:** Proyecto práctico de portafolio orientado a preparar una
candidatura para un cargo de control de existencias y reportabilidad
operacional en una planta de aserradero.

> **Importante:** Los datos serán ficticios y el proyecto será una
> simulación educativa. No representa información interna ni sistemas
> reales de CMPC.

## 1. Objetivo

Construir una solución de análisis en Power BI + Excel que permita monitorear
las existencias de trozos aserrables (con y sin corteza), cuadrar SAP vs
existencias de sistema vs cancha, analizar consumos y producciones
(descortezado y aserradero), controlar salidas (devoluciones/traspasos/retiros
de rechazo) y visualizar indicadores de calidad.

El proyecto busca demostrar competencias prácticas en:

-   Preparación y transformación de datos con Excel avanzado y Power Query.
-   Modelado de datos y relaciones en Power BI.
-   Creación de medidas e indicadores con DAX.
-   Análisis de desviaciones y control de inventarios (cierre semanal).
-   Construcción de dashboards operacionales.
-   Comunicación de hallazgos, acciones y cumplimiento SGI (seguridad, calidad, medio ambiente).

## 2. Escenario de negocio

Una planta recibe trozos de madera de distintos proveedores. El material
se registra en SAP, se almacena en patios/calles de acopio (cancha) y
posteriormente se consume en descortezado y aserradero. Se realizan muestreos
periódicos y control de calidad con registro de observaciones.

```mermaid
flowchart LR
    PR[Proveedores] --> RE[Recepción de trozos\ncon/sin corteza]
    RE --> SAP[Registro SAP PR\nDoc/Material/Centro/Planta]
    RE --> AC[Cancha / Calles de acopio]
    AC --> DE[Descortezado]
    DE --> AS[Aserradero]
    DE --> PRD1[Producción descortezado]
    AS --> PRD2[Producción aserrado]
    AC --> MV[Salidas\nDevolución / Traspaso / Retiro rechazo]
    RE --> QA[Inspección y muestreo\nSemanal/Mensual + fotos]
    SAP --> CU[Cuadratura 3 vías]
    SIS[Existencias sistema] --> CU
    CAN[Conteo cancha/físico] --> CU
    CU --> CIE[Cierre semanal\nDesvíos + acción + responsable]
    CIE --> BI[Dashboard Power BI / Reporte Excel]
    PRD1 --> BI
    PRD2 --> BI
    MV --> BI
    QA --> BI
```

La planta necesita responder preguntas como:

1.  ¿Cuánto material hay en SAP, en sistema y en cancha?
2.  ¿Qué diferencias existen entre las 3 fuentes y cuál supera el umbral?
3.  ¿Cuánto ingresó, se consumió, se produjo, se devolvió/traspasó o retiró como rechazo?
4.  ¿Cómo evoluciona el consumo y el rendimiento por proceso (con/sin corteza)?
5.  ¿Qué proveedores o tipos de trozo presentan más rechazos u observaciones?
6.  ¿Se cumple el plan de ordenamiento de acopios y asignación de calles?
7.  ¿Qué desviaciones semanales requieren investigación y cierre?

## 3. Alcance del dashboard

El informe tendrá cinco páginas principales. El slicer **Con/Sin corteza** debe
estar visible en todas las páginas.

```mermaid
flowchart TB
    D[Dashboard Control Operacional de Trozos] --> P1[1. Resumen de existencias]
    D --> P2[2. Consumo y producción]
    D --> P3[3. Cuadratura SAP vs Sistema vs Cancha]
    D --> P4[4. Calidad, muestreos y rechazos]
    D --> P5[5. Cierre semanal y acciones]

    P1 --> P1A[Stock SAP / Sistema / Cancha m3]
    P1 --> P1B[Entradas, salidas, devoluciones, traspasos]
    P1 --> P1C[Existencias por tipo, con/sin corteza, calle]

    P2 --> P2A[Consumo descortezado y aserradero]
    P2 --> P2B[Producción y rendimiento % por proceso]
    P2 --> P2C[Tendencia por período y con/sin corteza]

    P3 --> P3A[Diferencias m3 y % por 3 vías]
    P3 --> P3B[Desvíos sobre umbral por tipo/proveedor/calle]
    P3 --> P3C[Detalle para investigar registros]

    P4 --> P4A[Inspecciones, muestreos semanal/mensual]
    P4 --> P4B[Rechazo % y coordinación de retiro]
    P4 --> P4C[Observaciones/fotos por proveedor y tipo]

    P5 --> P5A[Resumen semanal de desviaciones]
    P5 --> P5B[Causa, acción, responsable, estado]
    P5 --> P5C[Cumplimiento plan de acopio/calles]
```

## 4. Modelo de datos propuesto

Modelo estrella en Excel/Power BI. Campos SAP son ficticios (solo trazabilidad).

```mermaid
erDiagram
    DimFecha ||--o{ FactRecepciones : Fecha
    DimFecha ||--o{ FactConsumos : Fecha
    DimFecha ||--o{ FactProduccion : Fecha
    DimFecha ||--o{ FactMovimientos : Fecha
    DimFecha ||--o{ FactInventario : Fecha
    DimFecha ||--o{ FactCalidad : Fecha
    DimFecha ||--o{ FactMuestreo : Fecha
    DimProveedor ||--o{ FactRecepciones : ProveedorID
    DimProveedor ||--o{ FactCalidad : ProveedorID
    DimTipoTrozo ||--o{ FactRecepciones : TipoTrozoID
    DimTipoTrozo ||--o{ FactConsumos : TipoTrozoID
    DimTipoTrozo ||--o{ FactProduccion : TipoTrozoID
    DimTipoTrozo ||--o{ FactMovimientos : TipoTrozoID
    DimTipoTrozo ||--o{ FactInventario : TipoTrozoID
    DimTipoTrozo ||--o{ FactCalidad : TipoTrozoID
    DimTipoTrozo ||--o{ FactMuestreo : TipoTrozoID
    DimCalle ||--o{ FactRecepciones : CalleID
    DimCalle ||--o{ FactInventario : CalleID
    DimCalle ||--o{ FactMuestreo : CalleID

    DimFecha {
        date Fecha PK
        int Anio
        int Mes
        string NombreMes
        int Semana
    }
    DimProveedor {
        string ProveedorID PK
        string NombreProveedor
    }
    DimTipoTrozo {
        string TipoTrozoID PK
        string Descripcion
        bool ConCorteza
    }
    DimCalle {
        string CalleID PK
        string NombreCalle
        string Sector
        decimal CapacidadM3
        string TipoTrozoAsignado
        decimal OcupacionObjetivoM3
    }
    FactRecepciones {
        string IDRecepcion PK
        date Fecha FK
        string ProveedorID FK
        string TipoTrozoID FK
        string CalleID FK
        decimal VolumenM3
        string DocumentoSAP
        string MaterialSAP
        string Centro
        string Planta
    }
    FactConsumos {
        string IDConsumo PK
        date Fecha FK
        string TipoTrozoID FK
        string Proceso
        decimal VolumenM3
    }
    FactProduccion {
        string IDProduccion PK
        date Fecha FK
        string TipoTrozoID FK
        string Proceso
        decimal VolumenEntradaM3
        decimal VolumenSalidaM3
    }
    FactMovimientos {
        string IDMovimiento PK
        date Fecha FK
        string TipoMovimiento
        string TipoTrozoID FK
        string CalleOrigenID
        string CalleDestinoID
        decimal VolumenM3
        string Estado
        date FechaRetiro
        string DocumentoSAP
    }
    FactInventario {
        date Fecha FK
        string TipoTrozoID FK
        string CalleID FK
        decimal StockSAPM3
        decimal StockSistemaM3
        decimal StockCanchaM3
    }
    FactCalidad {
        string IDInspeccion PK
        date Fecha FK
        string ProveedorID FK
        string TipoTrozoID FK
        string Estado
        decimal VolumenInspeccionadoM3
        decimal VolumenRechazadoM3
        string Observacion
        string EvidenciaFoto
    }
    FactMuestreo {
        string IDMuestreo PK
        date Fecha FK
        string TipoMuestreo
        string CalleID FK
        string TipoTrozoID FK
        string Resultado
        string Observacion
    }
```

**Notas de modelado:**
- `FactInventario` es snapshot por corte (no sumar entre fechas; usar último conteo).
- 3 vías: `StockSAPM3` (SAP PR), `StockSistemaM3` (registro/control interno), `StockCanchaM3` (conteo físico/cancha).
- `TipoMovimiento`: `Devolucion`, `Traspaso`, `RetiroRechazo`, `SalidaOtros`.
- `TipoMuestreo`: `Semanal`, `Mensual`. `Proceso`: `Descortezado`, `Aserradero`.
- `DimTipoTrozo.ConCorteza` es eje principal de análisis.
- Modelo estrella, calendario marcado como tabla de fechas, sin relaciones muchos-a-muchos.

## 5. Preparación y calidad de datos

Antes de crear visualizaciones, revisar:

-   Fechas vacías o con formatos inconsistentes.
-   Identificadores duplicados y documentos SAP faltantes.
-   Volúmenes negativos o fuera de rango.
-   Proveedores/tipos de trozo escritos de distintas maneras.
-   Registros de inventario sin conteo de cancha.
-   Movimientos sin tipo, estado o fecha de retiro (cuando aplica).
-   Unidad consistente (m³) y base coherente para rechazo.
-   Calle asignada vs tipo de trozo planificado.

### Transformaciones con Power Query / Excel

1.  Importar archivos Excel/CSV (o extracto SAP ficticio).
2.  Asignar tipos de datos.
3.  Normalizar textos y claves (trim, mayúsculas, catálogo).
4.  Corregir fechas y semanas ISO/calendario.
5.  Eliminar duplicados por regla de negocio.
6.  Crear columna `ConCorteza` y validar contra catálogo.
7.  Calcular ocupación/cumplimiento de calle.
8.  Documentar transformaciones y reglas de calidad.

### Entregable Excel avanzado (excluyente)

-   Tabla estructurada + validación de datos (listas: tipo trozo, proceso, movimiento).
-   Conciliación SAP vs Sistema vs Cancha con fórmulas (XLOOKUP/ÍNDICE-COINCIDIR, SI.ERROR).
-   Tablas dinámicas por semana/proveedor/con-sin corteza.
-   Formato condicional por umbral de desviación.
-   Power Query en Excel para limpieza y actualización.
-   Hoja “Cierre semanal” lista para exportar/compartir.

No eliminar automáticamente registros dudosos: marcarlos, asignar causa y estado.

## 6. Indicadores y medidas DAX

### Stock vigente (último conteo, snapshot)

```dax
Stock SAP m3 =
VAR UltimaFecha =
    CALCULATE(MAX(FactInventario[Fecha]), ALLSELECTED(DimFecha[Fecha]))
RETURN
CALCULATE(SUM(FactInventario[StockSAPM3]), DimFecha[Fecha] = UltimaFecha)
```

```dax
Stock Sistema m3 =
VAR UltimaFecha =
    CALCULATE(MAX(FactInventario[Fecha]), ALLSELECTED(DimFecha[Fecha]))
RETURN
CALCULATE(SUM(FactInventario[StockSistemaM3]), DimFecha[Fecha] = UltimaFecha)
```

```dax
Stock Cancha m3 =
VAR UltimaFecha =
    CALCULATE(MAX(FactInventario[Fecha]), ALLSELECTED(DimFecha[Fecha]))
RETURN
CALCULATE(SUM(FactInventario[StockCanchaM3]), DimFecha[Fecha] = UltimaFecha)
```

### Cuadratura 3 vías

```dax
Dif SAP vs Cancha m3 = [Stock Cancha m3] - [Stock SAP m3]
```

```dax
Dif Sistema vs Cancha m3 = [Stock Cancha m3] - [Stock Sistema m3]
```

```dax
Desvio SAP vs Cancha % = DIVIDE([Dif SAP vs Cancha m3], [Stock SAP m3], 0)
```

```dax
Alerta Desvio =
IF(ABS([Desvio SAP vs Cancha %]) > 0.02, "Fuera de umbral", "OK")
```

### Recepción, consumo y producción

```dax
Volumen Recibido m3 = SUM(FactRecepciones[VolumenM3])
```

```dax
Volumen Consumido m3 = SUM(FactConsumos[VolumenM3])
```

```dax
Consumo Descortezado m3 =
CALCULATE([Volumen Consumido m3], FactConsumos[Proceso] = "Descortezado")
```

```dax
Consumo Aserradero m3 =
CALCULATE([Volumen Consumido m3], FactConsumos[Proceso] = "Aserradero")
```

```dax
Rendimiento Proceso % =
DIVIDE(
    SUM(FactProduccion[VolumenSalidaM3]),
    SUM(FactProduccion[VolumenEntradaM3]),
    0
)
```

### Salidas y calidad

```dax
Volumen Retiro Rechazo m3 =
CALCULATE(SUM(FactMovimientos[VolumenM3]), FactMovimientos[TipoMovimiento] = "RetiroRechazo")
```

```dax
Volumen Rechazado m3 = SUM(FactCalidad[VolumenRechazadoM3])
```

```dax
Porcentaje Rechazo =
DIVIDE([Volumen Rechazado m3], SUM(FactCalidad[VolumenInspeccionadoM3]), 0)
```

**Precaución:** ajustar la medida de “último conteo” a la granularidad real
(fecha/calle/tipo). No sumar snapshots de inventario entre fechas.

## 7. Reglas de interpretación

```mermaid
flowchart TD
    SAP[Stock SAP m3] --> C[Cuadratura 3 vías]
    SIS[Stock Sistema m3] --> C
    CAN[Stock Cancha m3] --> C
    C --> D1[Dif SAP vs Cancha]
    C --> D2[Dif Sistema vs Cancha]
    D1 --> U{Abs % > umbral}
    D2 --> U
    U -->|Sí| A[Alerta: investigar corte, movimientos, unidad, documento SAP]
    U -->|No| OK[Dentro de tolerancia]
    A --> R[Registrar causa / acción / responsable / fecha compromiso]
    R --> S[Cierre semanal]
```

-   Diferencia positiva: cancha > referencia (SAP/sistema). Negativa: cancha < referencia.
-   Una diferencia no es error por sí sola: revisar fecha de corte, movimientos pendientes, unidad y documentos SAP.
-   Umbral sugerido (ficticio): `> 2%` o `> X m3` requiere investigación y cierre.
-   Rechazo % = volumen rechazado / volumen inspeccionado (base coherente).
-   No contabilizar doble: distinguir consumo, producción, traspaso y retiro rechazo.
-   SGI: toda desviación/retiro debe tener evidencia, responsable y estado.

## 8. Diseño y experiencia de uso

-   Tarjetas KPI (SAP/Sistema/Cancha, desvío, consumo, rendimiento, rechazo).
-   Slicer global: Fecha/semana, Con/Sin corteza, proveedor, tipo trozo, calle, proceso.
-   Comparación 3 vías y tendencia semanal/mensual.
-   Tablas con formato condicional por umbral.
-   Página de detalle/cierre semanal con causa, acción, responsable, estado.
-   Títulos, unidades (m³) y fecha de corte visibles.

Cada visual debe responder una pregunta operacional.

## 9. Plan de ejecución

Plan estimado de dos semanas (2 h/día).

```mermaid
flowchart LR
    A[1. Datos ficticios\nExcel/SAP simulado] --> B[2. Limpieza y ETL\nPower Query/Excel]
    B --> C[3. Modelo estrella\n3 vías + producción]
    C --> D[4. Medidas DAX\nstock vigente/rendimiento]
    D --> E[5. Pág. Existencias]
    E --> F[6. Pág. Consumo/Producción]
    F --> G[7. Pág. Cuadratura 3 vías]
    G --> H[8. Pág. Calidad/Muestreos]
    H --> I[9. Cierre semanal + validación]
    I --> J[10. Excel avanzado + presentación]
```

## 10. Casos prácticos para preparar la entrevista

### Caso A: Diferencia SAP vs cancha
SAP 1.250 m³, sistema 1.240 m³, cancha 1.215 m³. Calcular diferencias/%, identificar si supera umbral, revisar documentos SAP/movimientos pendientes y comunicar cierre.

### Caso B: Aumento de consumo
Comparar semana vs anteriores, separar descortezado/aserradero, con/sin corteza, y cruzar con producción/rendimiento antes de concluir anomalía.

### Caso C: Rechazos y retiro
Proveedor con aumento de rechazo: filtrar recepciones/muestreos, comparar % rechazo, verificar evidencia fotográfica y estado/fecha de retiro de rechazo.

### Caso D: Cierre semanal
Actualizar datos, refrescar modelo, validar umbrales, registrar causa/acción/responsable y distribuir reporte (Power BI/Excel).

## 11. Preparación para defender el proyecto

> Desarrollé un dashboard de control operacional en Power BI y Excel avanzado
> con datos simulados de planta de aserradero. Monitoreé existencias de trozos
> con/sin corteza, cuadré SAP vs sistema vs cancha, analicé consumos y
> producción/rendimiento en descortezado y aserradero, y controlé rechazos,
> muestreos y salidas. Preparé datos con Power Query, modelé en estrella y creé
> medidas DAX (stock vigente por snapshot, desvíos y rendimiento). Incluí un
> cierre semanal de desviaciones con acciones y responsables.

Presentarlo siempre como proyecto personal de práctica, no como experiencia
laboral ni como implementación real.

## 12. Criterios de finalización

-   [ ] Datos ficticios documentados (incluye campos SAP simulados).
-   [ ] Tablas limpias y relacionadas (modelo estrella).
-   [ ] Con/sin corteza disponible en todo el análisis.
-   [ ] Medidas DAX probadas (stock vigente, 3 vías, rendimiento, rechazo).
-   [ ] 5 páginas responden preguntas operacionales.
-   [ ] Filtros y umbrales funcionan.
-   [ ] Cierre semanal con causa/acción/responsable/estado.
-   [ ] Entregable Excel avanzado (dinámicas, validación, conciliación, PQ).
-   [ ] Limitaciones del modelo documentadas.
-   [ ] Presentación en 3 a 5 minutos.

## 13. Recursos oficiales para aprender

-   [Microsoft Learn: Power BI](https://learn.microsoft.com/es-es/training/powerplatform/power-bi)
-   [Microsoft Learn: Power Query](https://learn.microsoft.com/es-es/power-query/)
-   [Microsoft Learn: DAX](https://learn.microsoft.com/es-es/dax/)
-   [Descargar Power BI Desktop](https://powerbi.microsoft.com/es-es/desktop/)

## 14. Control de versiones (Git)

El proyecto puede versionarse en Git. Hoy solo existe este archivo `.md` en la
carpeta `dasboard/` y aún no es repositorio (sin `git init`).

Recomendación para portafolio/entrevista:

1.  Crear repo en la carpeta del proyecto: `git init`, rama `main`, commits
    atómicos y mensajes claros (ej. `Agrega modelo estrella 3 vías`).
2.  Corregir el nombre de la carpeta `dasboard/` a `dashboard/`.
3.  Estructura sugerida:

```text
dashboard/
  README.md                                  # resumen, capturas y cómo ejecutar
  docs/proyecto_dashboard_control_operacional_trozos.md
  data/raw/                                  # Excel/CSV ficticios (sin datos reales)
  data/processed/                            # salidas de Power Query (opcional)
  reports/                                   # .pbix, .xlsx de reporte
  images/                                    # capturas del dashboard
  .gitignore
```

4.  `.gitignore` sugerido: `*.pbix` (si son muy pesados), `*.pbit`, `*.tmp`,
    `*.log`, `.DS_Store`, `Thumbs.db`, archivos temporales, credenciales y
    `*.zip`.
5.  Mantener visible el aviso de “datos ficticios / simulación educativa / no
    CMPC” en el README para evitar interpretaciones erróneas.
6.  No subir datos reales de SAP ni información interna de la planta.
7.  Opcional para entrevista: `LICENSE`, capturas en `images/` y un
    `CHANGELOG.md` breve con la evolución del proyecto.

------------------------------------------------------------------------

**Resultado esperado:** un proyecto demostrable que refuerce Excel avanzado,
Power Query, Power BI y DAX, y permita conversar con seguridad sobre control de
existencias, cuadratura SAP/sistema/cancha, consumo/producción y reportabilidad
operacional.
