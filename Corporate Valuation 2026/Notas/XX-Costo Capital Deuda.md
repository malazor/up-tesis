# Costo Capital Deuda Empresa no Listada

1. Supongo que la deuda es un bono bullet con la madurez promedio de las deudas de la empresa tomado al costo de capital de la deuda.

2. Identifico toda deuda precisando su **fecha de vencimiento**, **saldo por pagar**, **peso respecto a la deuda total**, **días hasta el vencimiento** y un **promedio ponderado**.

$$
\text{Promedio Ponderado Días} = \text{Peso} * \text{Días hasta el vencimiento}
$$
3. Hay que tambien identificar el **valor en libre de la deuda**, **promedio días** y **promedio en años**. Donde:

$$
\text{Valor Libro Deuda} = \sum_{i=1}^{n} \text{Saldo por pagar deuda i}
$$
$$
\text{Promedio días} = \sum_{i=1}^{n} \text{Promedio ponderado días deuda i}
$$
$$
\text{Promedio en años} = \frac{\text{Promedio días}}{365}
$$

4. Una vez obtenidos estos datos hay que identificar los siguientes datos:
* Principal  = Valor en libros de la deuda.
* Cupón = Gastos fiancieros del ultimo año.
* Duracion Promedio años = Promedio en años.
* Tasa anual = La que indique el BCRP.

5. El valor de mercado de la deuda es el **valor presente de los cupones** adicionado al **valor presente de la deuda**.

