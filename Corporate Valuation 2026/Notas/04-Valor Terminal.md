# Valor Terminal

Es el **valor creado** de la empresa **desde que alcanza la madurez hasta el infinito**.

$$
\text{Valor Empresa} = \sum_{J=1}^{J=n} VP_0 (\text{FC periodo extraorinario}) + VT_0
$$

* $g = \text{Tasa Crecimiento Extraordinario}$  
* $g_\text{LP} = \text{Tasa Crecimiento Largo Plazo}$  
* $VT_0$ = Es el valor terminal en el año 0.
* $VP_0$ = Valor presente al periodo 0.
* El valor terminal se calcula con la formula de Gordon Shapiro.

## Modelo Gordon Shapiro

Este model calcula el valor presente de un **flujo que crece a una tasa constante g al infinito**.

$$
VT_n = \frac{FC_n(1+g_\text{lp})}{r-g_\text{lp}}
$$

Donde:
* $VT_n$: Valor Terminal al periodo $n$.
* $FC_N$: Flujo de caja al periodo $n$.
* $g_\text{lp}$: Crecimiento a largo plazo. Se considera estable porque es mas o menos igual o menor al crecimiento de la economía.
* $r$: Tasa de descuento periodo perpetuidad.
* $r > g_\text{LP}$: Caso contrario, los dividendos crecerían a una tasa mayor que la tasa de descuento, por lo que el valor sería infinito.

Como el periodo de crecimiento extraordinario es usualmente **corto**, **el valor terminal representa una parte sustancial del valor total del activo**. Usualmente, entre el **60%** y el **80%**.

La principal limitación del modelo de Gordon Shapiro es que el resultado es **muy sensible** a las estimaciones de r y g.

Si:
$$
g_\text{EBIT}=\text{Tasa de Reinversión} * ROIC
$$

Entonces:
$$
\text{Tasa de Reinversión LP} = \frac{g_\text{LP}}{ROIC_\text{LP}}
$$

## Valor Terminal en funcion al ROIC y g a largo plazo

Recordemos que:
* $FCFF = EBIT(1-t) - \text{Reinversión}$
* $FCFF = EBIT(1-t)(1-\text{Tasa de Reinversión})$
* $VT_n = \frac{FC_n(1+g_\text{lp})}{r-g_\text{lp}}$

Reemplazando:
$$
VT_n = \frac{EBIT_n(1-t)(1-\frac{g_\text{LP}}{ROIC_\text{LP}})(1+g_\text{lp})}{r-g_\text{lp}}
$$

* El **ROIC** va a tender al **WACC** en el largo plazo.
* Carece de sentido considerar un valor terminal cuando se sabe que los activos son finitos.
* Los flujos de caja y tasas de crecimiento deben de estar expresados en los mismos terminos (nominales o reales) y en la misma moneda.
* Términos nominales incluyen el efecto de la inflación.
* Términos reales no incluyen el efecto de la inflacion.

##  