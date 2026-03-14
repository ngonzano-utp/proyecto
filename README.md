# Actividad EVM — Gestión del Valor Ganado

Ejercicios de aplicación práctica de la metodología **EVM (Earned Value Management)** para el control de proyectos de software.

## Compilación

```bash
pdflatex actividad-evm.tex
```

**Formato de salida:** 4 páginas máx. | Interlineado 1,5

---

## Diccionario de datos

### Siglas y variables EVM

| Código | Nombre completo (EN)           | Nombre completo (ES)             | Descripción                                                                 | Unidad | Fórmula |
|--------|--------------------------------|----------------------------------|-----------------------------------------------------------------------------|--------|---------|
| **EVM** | Earned Value Management        | Gestión del Valor Ganado         | Metodología que integra alcance, cronograma y coste del proyecto            | —      | —       |
| **PV**  | Planned Value                  | Valor Planificado                | Trabajo planificado hasta la fecha de medición                              | €      | Suma del coste planificado hasta el periodo |
| **AC**  | Actual Cost                    | Coste Real                       | Coste real incurrido en el trabajo realizado hasta la fecha                  | €      | Suma de costes reales |
| **EV**  | Earned Value                   | Valor Ganado                     | Trabajo realmente completado según el presupuesto                            | €      | BAC × % completo |
| **BAC** | Budget at Completion           | Presupuesto al Finalizar         | Presupuesto total del proyecto al cierre                                     | €      | Constante del proyecto |
| **CV**  | Cost Variance                  | Variación del Coste              | Desviación de coste: EV − AC                                                | €      | EV − AC |
| **CPI** | Cost Performance Index         | Índice de Desempeño del Coste    | Eficiencia del coste: EV / AC                                               | adim.  | EV ÷ AC |
| **SV**  | Schedule Variance              | Variación del Cronograma         | Desviación del cronograma: EV − PV                                          | €      | EV − PV |
| **SPI** | Schedule Performance Index     | Índice de Desempeño del Cronograma | Eficiencia del cronograma: EV / PV                                       | adim.  | EV ÷ PV |
| **EAC** | Estimate at Completion         | Estimación al Finalizar          | Coste estimado al final del proyecto                                        | €      | BAC ÷ CPI |
| **% completo** | Percentage Complete       | Porcentaje Completo              | Avance real del trabajo sobre el total del proyecto                         | %      | Suma de avances por periodo |

### Interpretación de índices

| Índice | Condición | Interpretación                    |
|--------|-----------|-----------------------------------|
| CPI    | > 1       | Bajo coste (eficiente)           |
| CPI    | = 1       | Dentro del presupuesto            |
| CPI    | < 1       | Sobre coste (ineficiente)        |
| SPI    | > 1       | Adelantado respecto al plan      |
| SPI    | = 1       | Según el cronograma              |
| SPI    | < 1       | Retrasado                        |
| CV     | > 0       | Ahorro                           |
| CV     | < 0       | Sobrecoste                       |
| SV     | > 0       | Adelanto                         |
| SV     | < 0       | Retraso                          |

### Datos del proyecto (contexto)

| Campo         | Valor   | Descripción                          |
|---------------|---------|--------------------------------------|
| Duración      | 6 meses | Plazo planificado del proyecto       |
| BAC           | 115 000 € | Presupuesto total aprobado         |

### Tabla: Línea base (PV)

| Columna              | Tipo   | Descripción                                      | Ejemplo |
|----------------------|--------|--------------------------------------------------|---------|
| Concepto             | texto  | Nombre del indicador                             | Coste planificado mensual (PV) |
| M1 … M6              | numérico | Coste planificado en cada mes (€)              | 23 000, 15 000, … |
| Total                | numérico | BAC (suma total del presupuesto)               | 115 000 |
| PV acumulado         | numérico | Suma acumulada de PV hasta cada mes            | 23 000, 38 000, 54 000, … |

### Tabla: Datos reales (AC y avance)

| Columna        | Tipo    | Descripción                                      | Ejemplo |
|----------------|---------|--------------------------------------------------|---------|
| Concepto       | texto   | Nombre del indicador                             | Costo real (AC) |
| M1 … M6        | numérico | Coste real en cada mes (€) o avance (%)        | 21 000, 18 000, … |
| Total          | numérico | AC total acumulado o avance total (%)           | 58 000, 37 |
| Costo real (AC)| numérico | Gasto real en cada periodo (€)                  | 21 000, 18 000, 19 000, … |
| AC acumulado   | numérico | Suma acumulada de AC hasta la fecha de corte   | 21 000, 39 000, 58 000, … |
| Avance real (%)| numérico | Porcentaje de trabajo completado por mes        | 8, 15, 14, … |

### Valores de referencia (Parte A — Mes 3)

| Variable | Valor    |
|----------|----------|
| PV       | 54 000 € |
| AC       | 58 000 € |
| Avance   | 37 %     |
| EV       | 42 550 € |
| CV       | −15 450 € |
| CPI      | 0,734    |
| SV       | −11 450 € |
| SPI      | 0,788    |
| EAC      | 156 812 € |
| Duración estimada | 7,6 meses |

### Valores de referencia (Parte B — Mes 5)

| Variable | Valor    |
|----------|----------|
| PV       | 93 000 € |
| AC       | 99 000 € |
| Avance   | 80 %     |
| EV       | 92 000 € |
| CV       | −7 000 € |
| CPI      | 0,929    |
| SV       | −1 000 € |
| SPI      | 0,989    |
| EAC      | 123 789 € |
| Duración estimada | 6,07 meses |

---

## Estructura del documento

- **Contexto:** Línea base del proyecto (PV)
- **Parte A:** Control en el mes 3 — preguntas y desarrollo
- **Parte B:** Control en el mes 5 — preguntas y desarrollo con comparativa
