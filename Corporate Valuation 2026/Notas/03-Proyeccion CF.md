# Proyección de Flujos de Caja

Existen 3 métodos para estimar el crecimiento de una empresa. Usar estimaciones de **analistas especializados**, usar **tasas de crecimiento historicas** y **fundamentos económicos**. 

## Estimaciones de analistas
Las estimaciones de analistas sirven para **empresas listadas** y para estimar resultados en el **corto plazo** (siguiente trismestre). La proyección a largo plazo es limitada.

## Estimaciones en base al crecimiento histórico
No se puede estimar el futuro mirando sólo al pasado. En el pasado ocurren eventos extraodrinarios que distorsionan la data.

### Analisis Prospectivo
Hay que entender como y en función a que crecen las empresas.

## Fundamentos economicos de crecimiento

El **crecimiento de las utilidades** dependen del rendimiento de las **nuevas inversiones**. Si una empresa no invierte, es dificil que cresca en el largo plazo.

### Crecimiento Utilidad Operativa

$$
g_\text{EBIT}=\text{Tasa de reinversión} * ROIC
$$

Donde:
$$
\text{Tasa de reinversión} = \frac{CAPEX - depreciación + \text{variación capital de trabajo}}{NOPAT}
$$

$$
ROIC = \frac{NOPAT}{\text{VL Deuda} + \text{VL Patrimonio} - Efectivo}
$$

$$
\text{Net Operating Profit After Taxes (NOPAT)} = EBIT(1-t)
$$

### Crecimiento Utilidad Neta

$$
g_\text{EPS}= \text{Retention Ratio}*\text{ROE}
$$

Donde:
* $\text{Retention Ratio}$: Tasa de reinversión.
* $\text{ROE}$: Rendimiento del capital invertido.

> **Importante**
> * La utilidad neta incluye el efecto de la **deuda** y rendimiento de los **activos no operativos**.
> * El crecimiento por si solo no crea valor. Las empresa sólo crean valor cuando su **ROIC es mayor a su WACC**.

## Ciclo de vida y el flujo de caja de una empresa

Con el fin de pronosticar los **flujos de caja futuros** de una empresa, es necesario saber en que fase del ciclo de vida se encuentra. Las fases son:
* **Fase de crecimiento**: Las que crecen a tasas mucho mayores que las de largo plazo y que demorarán en llegar a la madurez. Por ejemplo start ups y empresas innovadoras.
* **Fase de transición**: Son aquellas que crecen a tasas un poco mayor que la de largo plazo y que no demorarán mucho en llegar a la madurez.
* **Fase de madurez**: Son aquellas que crecen a tasas cercanas a las de largo plazo. 

### Concepto de madurez
La empresa ya **agotó la mayoría de oportunidades de crecimiento extraordinario**. En estos casos la empresa crece a una tasa similar a la de la economía.

Es común que la empresa **reparta mas dividendos** que empresas en fases anteriores, debido a que existe pocas oportunidades de reinversión dado que el crecimiento es acotado.

### Duración del periodo extraordinario
En una valoración típica los flujos de proyectan año a año durante el periodo de crecimiento extraordinario (número de años que le toma llegar a la madurez). Luego se estima el valor terminal.

La duración del periodo extraordinario tambien depende de la situacion de cada empresa:
* Madurez de la industria.
* Fase del ciclo de vida en donde se encuentra.
* Mercados en los que participan.
* Market share actual y potencial.
* Posicion competitiva. Si es sostenible, el periodo de crecimiento puede ser mayor.

Una empresa puede acelerar o prolongar su periodo extraordinario. Una fase de M&A puede afectar.


## Proyeccion de Flujo de Caja Libre

```mermaid
flowchart LR
    %% Nodos circulares principales
    A(("Ingresos"))
    B(("Egresos"))
    C(("Inversiones"))
    D(("Flujo de<br/>caja"))

    %% Nodos de operadores (sin fondo)
    OP1["➖"]
    OP2["➖"]
    OP3["🟰"]

    %% Conexiones sin punta de flecha
    A --- OP1 --- B --- OP2 --- C --- OP3 --- D

    %% Estilos para imitar los círculos azules
    classDef circulo fill:#4472C4,stroke:#2F528F,stroke-width:1px,color:#FFFFFF,font-size:14px;
    classDef operador fill:transparent,stroke:transparent,color:#8EAADB,font-size:24px;

    class A,B,C,D circulo;
    class OP1,OP2,OP3 operador;

    %% Ocultar las líneas grises conectoras
    linkStyle default stroke:transparent,stroke-width:0px;

```
### Procedimiento
Es necesario estimar los **flujo de caja del pasado** para tener una base para proyectar los del **futuro**. Ello requiere reordenar las cuentas que presentan las empresas en sus EEFF.
```mermaid
flowchart LR
    %% Columna 1: Punto de partida
    V(("💰<br/><b>Ventas</b>"))

    %% Columna 2: Utilidad Bruta
    UB["📊<br/><b>Utilidad<br/>Bruta</b>"]

    %% Columna 3: Utilidad Operativa
    UO["⚙️<br/><b>Utilidad<br/>Operativa</b>"]

    %% Columna 4: FCFF (Destacado)
    FCFF(("🏢<br/><b>FCFF</b><br/><i>Flujo para<br/>la Firma</i>"))

    %% Columna 5: FCFE (Meta Final)
    FCFE(("💎<br/><b>FCFE</b><br/><i>Flujo para el<br/>Accionista</i>"))

    %% Conexiones con los ajustes como etiquetas
    V -- "- Costo de ventas" --> UB
    UB -- "- Gastos operativos" --> UO
    UO -- "- Impuestos<br/>+ Depreciación/amort.<br/>- CAPEX (inversiones)<br/>± Var. capital de trabajo" --> FCFF
    FCFF -- "- Intereses<br/>+ Escudo fiscal<br/>± Financiamiento neto" --> FCFE

    %% Estilos tipo infografía
    classDef inicio fill:#4472C4,stroke:#2F528F,stroke-width:2px,color:#FFFFFF,font-size:14px;
    classDef paso fill:#EDF2F8,stroke:#4472C4,stroke-width:2px,color:#1F3864,font-size:13px;
    classDef fcff fill:#FCE4D6,stroke:#ED7D31,stroke-width:3px,color:#833C0C,font-size:14px;
    classDef fcfe fill:#C6E0B4,stroke:#548235,stroke-width:3px,color:#274E13,font-size:14px;

    class V inicio;
    class UB,UO paso;
    class FCFF fcff;
    class FCFE fcfe;

```


## Free Cash Flow to the firm (FCFF)
Flujo de caja generado por las operaciones de la empresa sin tomar en cuenta cómo se financia.

$$
FCFF = EBIT - TAX + DEPRECIACION - CAPEX +- \text{Variacion Capital Trabajo}
$$

$$
FCFF = NOPAD - \text{Inversion Neta} +- \text{Variacion Capital Trabajo}
$$
Donde:
* NOPAD: EBIT*(1-t)
* $Inversion Neta$: Inversion a Largo Plazo.
* $\text{Variacion Capital Trabajo}$: Inversion a Corto Plazo.

$$
FCFF = NOPAD - \text{Reinversión}
$$
Donde:
$$\text{Tasa de Reinversión} = \frac{CAPEX - Depreciación +- \text{Variacion Capital Trabajo}}{NOPAT}$$

### Variacion de capital de trabajo
Se utiliza el concepto de **non cash working capital**.
$$
\text{Non-cash working capital}= \text{Activo Corriente menos Cash} - \text{Pasivo Corriente menos deuda}
$$
Incluye solo **partidas operativas.**

* Capital de trabajo. Non csh working capita. Activo Corriente sin cash - Pasivo Corriente sin deuda. Ver valoracion Leche Gloria.

## Free Cash Flow to Equity (FCFE)
Flujo de caja disponible para los accionistas, despues de considerar el efecto financiamiento. Para obtener el FCFE se puede hacer de dos maneras, partiendo de la **utilidad neta** o del **Free Cash Flow to the Firm**.

$$
FCFE = \text{Utilidad Neta} + \text{Depreciaciones} - \text{Inversiones} +- \text{Capital de Trabajo} +- \text{Financiamiento Neto}
$$

$$
FCFE = FCFF - \text{Intereses} + \text{Escudo Fiscal Intereses} +- \text{Financiamiento Neto}
$$

Donde:
$$\mathbf{\text{Financiamiento Neto} = \text{Nueva Deuda Emitida} - \text{Amortización del Principal de Deuda}}$$

## Proyeccion Flujo de Caja Futuros.

### Ingrresos.

Entre los enfoques para proyectar ingresos tenemos:
* Top-Down o Bottom up. A partir de una **variable marcoeconomica** como PBI o cuota de mercado se estiman los ingresos en funcion a esa variable.
* Bottom.up. Se empieza por proyectar por **líneas de productos, locales o segmentos**. Luego se van agregando hasta alcanzar los ingresos totales de la empresa.
* Híbrido. Para de empresas con varias lineas de productos, se aplica el enfoque topdown para algunas y bottom - up para otras.

### PBI Nominal vs PBI Real
Las cifras de crecimiento generalmente se presentan en términos reales y los flujos de caja en terminos nominales. Para convertir de Real a Nominar aplicar la siguiente formula:

$$
\text{Tasa de Crecimiento PBI}_\text{Nominal} = (1 + \text{Tasa de Crecimiento PBI}_\text{Real}) * (1 + \text{Tasa de Inflación})
$$

### Egresos y Márgenes
Es usual proyectar margenes. El util utilizar la relacion entre venta por indicadores de desempeño financiero (EBITDA, EBIT, Utilidad Neta). Hay que hacer un **benchmark**.

### Tasa Impositiva
Hay que utilizar la tasa impositiva marginal en el largo plazo. (Mas x% en el Perú).

### Proyección de Inversiones

$$
\text{Inversion Neta} = \text{Inversion} - \text{Depreciación}
$$

Hacer benchmark con otras empresas del sector. Y evaluar las siguientes relaciones:
* Tasa de Reinversion.
* Inversion Neta /Ventas.
* Inversion Neta /NOPAD.
* Ventas / VL PAtrimonio + VL Deuda - cash