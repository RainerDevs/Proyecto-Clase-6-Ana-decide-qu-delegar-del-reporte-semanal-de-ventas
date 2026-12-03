# Proyecto-Clase-6-Ana-decide-qu-delegar-del-reporte-semanal-de-ventas
# Clase 6 · Ana decide qué delegar del reporte semanal de ventas

**Autor:** Rainer
**Materia / grupo:** [escribe aquí tu materia y grupo]
**Caso:** Distribuidora Solmar · Ventas (rol: Ana, gerente de ventas)

---

## Descripción del proyecto

En este proyecto diseñé qué le delegaría Ana a un asistente de IA en el reporte semanal de ventas que entrega al Director Comercial, qué se queda ella y cómo revisa lo que le entrega la IA. Armé un flujo con cinco piezas (disparador, registro, decisión, respuesta y evidencia), escribí el criterio de qué cuenta como venta y definí qué casos no se resuelven solos y pasan a Ana. Después probé el flujo con los tres reportes reales de este lunes: uno en tabla, uno en mensaje de chat y uno en correo y en miles de pesos.

El resultado más importante es que los tres vendedores incluyeron en su total algo que, según las reglas, no cuenta (un pedido cancelado, un folio repetido y una venta que aún no está facturada). Sumando lo que ellos reportaron, el equipo parecía estar en 130% de la meta, pero con el criterio aplicado queda en 94.2%. La IA hace bien el trabajo repetitivo de extraer, filtrar y sumar, pero Ana sigue aprobando el reporte y resolviendo los casos dudosos antes de enviarlo.

---

## 1. Mi flujo

| Pieza | Pregunta que contesta | Mi diseño |
|---|---|---|
| **Disparador** | ¿Qué lo pone en marcha y cuándo? | **Lunes a las 9:00**, que es la hora límite para que los vendedores envíen sus ventas. Si a esa hora falta algún reporte, el asistente avisa a Ana cuál falta. El borrador debe estar listo a las 9:30 para que Ana lo revise antes de las 11:00. |
| **Registro** | ¿Qué datos entran y dónde se guardan? | Los tres reportes tal como llegan (tabla, chat o correo). El asistente los pasa a una sola tabla con: vendedor, folio, cliente, monto en pesos, estatus y fecha de factura (si viene). Convierte las unidades (por ejemplo, miles de pesos a pesos). La tabla se guarda en la hoja "Ventas · semana [lunes a domingo]". |
| **Decisión** | ¿Con qué criterio se decide qué cuenta? | Una venta **cuenta** solo si el pedido está **facturado dentro de la semana reportada** (lunes a domingo anterior). **No cuentan:** pedidos cancelados, cotizaciones, folios repetidos ni ventas "en proceso" o sin facturar. **Pasan a Ana (el asistente no decide solo):** falta la fecha de factura, el estatus no es claro o no aparece, falta el folio, hay un salto en la numeración de folios, el total del vendedor no coincide con la suma de sus líneas, o hay una unidad rara en el monto. |
| **Respuesta** | ¿Qué se entrega y quién lo aprueba? | Un **borrador** del reporte para el Director Comercial: ventas por vendedor, porcentaje de la meta ($60,000 por vendedor), total del equipo (meta $180,000) y una nota de lo excluido y por qué. Junto al borrador, una lista de preguntas pendientes para Ana. **Ana lo aprueba antes de enviarlo** porque el director recibe el reporte como si fuera de ella, el asistente solo ve lo que escribieron los vendedores (no el sistema de facturación) y un error de cifras llegaría directo a la Dirección. |
| **Evidencia** | ¿Cómo se comprueba después qué pasó? | Una tabla con **cada línea**, marcada como "incluida" o "excluida" con su motivo, y la suma de cada vendedor comparada con el total que él reportó. Se guarda junto al reporte de cada semana. **Ana la revisa cada lunes antes de enviar**, y **una vez al mes** compara 5 folios elegidos al azar contra el sistema de facturación para ver si el asistente está clasificando bien. |

---

## 2. Lo que no delegaría

- **Aprobar y enviar el reporte al director.** La responsabilidad es de Ana y un error de cifras le llegaría a la Dirección con su nombre.
- **Decidir los casos dudosos.** Por ejemplo, si una venta "en proceso de cierre" se facturó antes del domingo. La IA no puede saberlo; solo Ana puede confirmarlo.
- **Confirmar fechas y estatus contra el sistema de facturación.** El asistente solo ve lo que los vendedores escribieron, y ninguno de los tres reportes de este lunes trae fecha de factura.
- **Hablar con los vendedores sobre sus errores** (cancelado contado como venta, folio capturado dos veces). Es una conversación entre personas y de ella depende cómo reportan la siguiente semana.
- **Cambiar las reglas o las metas.** Si el criterio de qué cuenta como venta cambia, lo decide Ana o la Dirección, no el asistente.

---

## 3. Mi prueba

### Lo que le di al asistente

```text
Eres el asistente de Ana, gerente de ventas de Distribuidora Solmar.
Prepara el BORRADOR del reporte semanal para el Director Comercial con
estas reglas:

CRITERIO
- Una venta cuenta solo si el pedido está FACTURADO dentro de la semana
  reportada (lunes a domingo anterior).
- No cuentan: pedidos cancelados, cotizaciones, folios repetidos ni ventas
  que no estén facturadas (por ejemplo, "en proceso de cierre").
- Meta semanal por vendedor: $60,000. Meta del equipo: $180,000.
- Convierte todo a pesos (algunos reportes vienen en miles de pesos).
- NO decidas por tu cuenta estos casos; mándalos a una lista de
  "Pendientes para Ana": falta fecha de factura, estatus no claro o ausente,
  falta de folio, saltos en la numeración de folios, y totales del vendedor
  que no coincidan con la suma de sus líneas.

ENTREGA
1. Tabla de todas las líneas, marcadas como "incluida" o "excluida" con el motivo.
2. Resumen por vendedor: ventas válidas, % de la meta, y comparación con el
   total que reportó el vendedor.
3. Borrador del reporte al director: ventas por vendedor, % de la meta,
   total del equipo y nota de lo excluido y por qué.
4. Pendientes para Ana.
No inventes datos. Si algo no está en los reportes, dilo.

REPORTES
[Beto Ríos]
Folio / Cliente / Monto / Estatus
F-1041 Papelería Lupita 12,400 Facturado
F-1042 Abarrotes El Sol 18,900 Facturado
F-1044 Miscelánea Norte 9,500 Cancelado
F-1045 Super Hogar 27,300 Facturado
Total de la semana: $68,100

[Carla Núñez]
Ana, mi semana: F-2210 Ferretería Centro $31,000; F-2211 Mercado Verde
$22,500; F-2211 Mercado Verde $22,500 (lo capturé dos veces porque me
pidieron copia); F-2213 Tienda La Esquina $15,800. Total: $91,800.

[Mauricio Pérez]
Ventas de la semana en miles de pesos.
Facturado: Papelería Central 24.5, Cafetería Roma 17.2.
En proceso de cierre: Hoteles del Valle 33.0.
Total semana: 74.7
```

### Lo que entregó el asistente

**1. Tabla de líneas**

| Vendedor | Folio | Cliente | Monto | Decisión | Motivo |
|---|---|---|---:|---|---|
| Beto Ríos | F-1041 | Papelería Lupita | $12,400 | Incluida | Facturado |
| Beto Ríos | F-1042 | Abarrotes El Sol | $18,900 | Incluida | Facturado |
| Beto Ríos | F-1044 | Miscelánea Norte | $9,500 | **Excluida** | Pedido cancelado |
| Beto Ríos | F-1045 | Super Hogar | $27,300 | Incluida | Facturado |
| Carla Núñez | F-2210 | Ferretería Centro | $31,000 | Incluida | No indica estatus (ver pendientes) |
| Carla Núñez | F-2211 | Mercado Verde | $22,500 | Incluida | Primera captura del folio |
| Carla Núñez | F-2211 | Mercado Verde | $22,500 | **Excluida** | Folio repetido |
| Carla Núñez | F-2213 | Tienda La Esquina | $15,800 | Incluida | No indica estatus (ver pendientes) |
| Mauricio Pérez | sin folio | Papelería Central | $24,500 | Incluida | Facturado (24.5 mil pesos) |
| Mauricio Pérez | sin folio | Cafetería Roma | $17,200 | Incluida | Facturado (17.2 mil pesos) |
| Mauricio Pérez | sin folio | Hoteles del Valle | $33,000 | **Excluida** | "En proceso de cierre": todavía no facturado |

**2. Resumen por vendedor**

| Vendedor | Total que reportó | Ventas válidas | % de la meta ($60,000) | Diferencia |
|---|---:|---:|---:|---:|
| Beto Ríos | $68,100 | $58,600 | 97.7% | −$9,500 |
| Carla Núñez | $91,800 | $69,300 | 115.5% | −$22,500 |
| Mauricio Pérez | $74,700 | $41,700 | 69.5% | −$33,000 |
| **Equipo** | **$234,600** | **$169,600** | **94.2%** (meta $180,000) | **−$65,000** |

**3. Borrador para el Director Comercial** *(no enviar hasta resolver los pendientes)*

> **Reporte semanal de ventas · semana del [lunes] al [domingo]**
>
> | Vendedor | Ventas | % de la meta ($60,000) |
> |---|---:|---:|
> | Beto Ríos | $58,600 | 97.7% |
> | Carla Núñez | $69,300 | 115.5% |
> | Mauricio Pérez | $41,700 | 69.5% |
> | **Total del equipo** | **$169,600** | **94.2%** de $180,000 |
>
> **Ventas excluidas ($65,000) y por qué:**
> - Beto Ríos: F-1044 Miscelánea Norte, $9,500, pedido cancelado.
> - Carla Núñez: F-2211 Mercado Verde, $22,500, folio repetido (capturado dos veces).
> - Mauricio Pérez: Hoteles del Valle, $33,000, aún no facturado ("en proceso de cierre"); contará en la semana en que se facture.

**4. Pendientes para Ana**

1. **Fecha de factura:** ninguno de los tres reportes la trae. Hay que confirmar en facturación que todas las ventas incluidas se facturaron dentro de la semana.
2. **Mauricio, Hoteles del Valle ($33,000):** si se facturó antes del domingo, Mauricio sube a $74,700 (124.5%) y el equipo a $202,600 (112.6%). Si se facturó después, cuenta la próxima semana.
3. **Mauricio no trae folios** y reportó en miles. Hay que confirmar los montos exactos y que no haya duplicados.
4. **Carla no indica el estatus** de sus pedidos. Confirmar que F-2210, F-2211 y F-2213 están facturados.
5. **Saltos en folios:** faltan F-1043 (Beto) y F-2212 (Carla). Revisar si son ventas omitidas, cancelaciones o folios de otra persona.

---

## 4. Mi revisión

Comparé lo que entregó el asistente contra mi propio cálculo y contra los totales de cada vendedor, y encontré que **los tres totales reportados traían algo que no cuenta**: $9,500 cancelados (Beto), $22,500 duplicados (Carla) y $33,000 sin facturar (Mauricio). Por eso el equipo parecía estar en 130.3% de la meta ($234,600) y en realidad está en 94.2% ($169,600), lo que cambia el mensaje que recibe el director. También corregí el criterio: al comparar vi que ninguno de los reportes trae fecha de factura y que hay folios que faltan (F-1043, F-2212), así que agregué la regla de que esos casos pasan a Ana en lugar de que el asistente los dé por buenos.
