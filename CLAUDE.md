# Calculadora de depósitos y cuentas remuneradas

Objetivo: que cualquiera entienda en 10 segundos cuánto tendrá con un depósito a plazo fijo o una cuenta remunerada, y qué oferta le conviene más.

## Normas
- Todo en español y pensado para el iPhone: clara, letra grande (Arial), zonas de toque de al menos 48 px y resultado siempre visible (completo arriba, reducido al bajar).
- Todo en `index.html`, sin librerías ni conexiones externas. Aparte solo van `apple-touch-icon.png`, el icono para la pantalla de inicio del iPhone (cuadrado, sin esquinas redondeadas ni transparencia), `ofertas.json` y la carpeta `logos/`.
- Todo empieza vacío, salvo la retención (19 %). Las cifras se escriben con el teclado: sin botones − y +.
- Colores, los del icono: marino #042C53 (tarjeta principal, barra y texto), azul claro #4D94FF (botones, siempre con letra marino, nunca blanca) y blanco. Fondo #EDF3FC. Para letra azul sobre fondo claro, #1459C7, que se lee mejor. Verde solo para la ganancia, rojo solo para errores, gris azulado para lo secundario. Modo claro y oscuro.
- No guardar datos. En la calculadora los tipos los pone el usuario; las ofertas reales van solo en el menú «Ofertas bancos».
- No añadir gráficos, inflación, aportaciones mensuales, comisiones, registro ni publicidad.
- No cambiar fórmulas ni quitar funciones sin preguntar.
- Mantener los avisos: el total descuenta la retención, pero no el impuesto final, comisiones ni inflación; cálculo orientativo.

## Menú «Ofertas bancos»
- Las ofertas están en `ofertas.json`; la app lo lee al abrirse, al volver a ella y cada vez que se abre el menú. Todas en una sola lista, de mayor a menor TAE, sin publicidad ni recomendaciones.
- El botón del menú muestra cuántas ofertas hay, la TAE más alta y los logotipos de los cinco primeros bancos de la lista. Se calcula solo: no escribir nada a mano.
- Solo se muestran las ofertas que llegan a `minimo` (2 % TAE) y no han caducado. Los demás bancos siguen en el archivo: hay que revisarlos también, y volverán a salir solos cuando mejoren.
- Solo cifras leídas en la web o los documentos oficiales de cada banco, nunca en comparadores. Si no se pueden comprobar, decirlo en `condiciones`.
- `comprobado` es el día en que se revisaron todas las webs: no cambiarlo sin revisarlas. `hasta` es el último día de la oferta (AAAA-MM-DD); si no se publica, no ponerlo. `fin` es el último día en que se cobra ese interés. Pasado cualquiera de los dos, la oferta deja de salir. `nuevos`: solo clientes nuevos.
- En cada revisión se analizan todos los bancos y todas sus ofertas, y cada oferta que se muestra lleva `porque` (por qué destaca, en una frase), `pros` y `contras`, breves y sacados de la web del banco: límites, requisitos, qué pasa al cancelar y garantía. Si una oferta cambia, revisar también las frases que la comparan con las demás.
- «Llevar a la calculadora» pasa la oferta al comparador (máximo tres). Usa `calculo`: `nombre` (24 letras como mucho), `producto` (`deposito` o `cuenta`), `cobro` (0 al vencimiento, 1, 3, 6 o 12 meses), `dura` (meses) o `hasta` (fecha), `despues` (TAE posterior, solo si el banco la publica; si no, se cuenta un 0 % y se avisa), `minimo`, `maximo`, `exceso` y `nota` (avisos). Revisarlo en cada revisión. Letra pequeña, si la hay: `acaba` (mes desde el que ya no paga nada), `maximoDespues` (límite tras la promoción), `resto` (TAE de lo que pasa del máximo), `escalas` (otro interés con más dinero). La cancelación anticipada no entra en el cálculo: va siempre en `contras`. Contrastar el resultado con el ejemplo que publica cada banco. Si el cálculo engañaría, poner `sinCalculo` con el motivo en su lugar.
- El enlace lleva a la página del producto. Los logotipos son los oficiales; sin logotipo se muestran las iniciales con `color`.

## Revisión de ofertas
Se hace sola el día 2 de cada mes y también cuando la pide el usuario con el botón «Actualizar ofertas con Claude» del menú. La mensual solo prepara una petición si cambia alguna oferta, y avisa si una con el 3 % TAE o más caduca en los próximos 35 días. Sin novedades, no avisa ni cambia nada.
1. Partir de la última versión de `main`. Abrir la web oficial de **todos** los bancos de `ofertas.json`, también los que no se muestran, y mirar todos sus depósitos y cuentas, no solo los ya apuntados. Buscar también bancos nuevos con buenas ofertas y proponerlos sin añadirlos.
2. Actualizar cada oferta: TAE, TIN, fecha límite para contratar, condiciones, por qué destaca, pros y contras. Quitar las que ya no existan.
3. Si una web no deja entrar, no forzar el bloqueo: volver a probar más tarde, buscar otra página o documento PDF oficial del mismo banco y, si no, pedir al usuario una captura. Un buscador limitado a la web del banco sirve solo de pista, porque puede dar cifras antiguas. Si sigue sin confirmarse o la cifra es dudosa, no inventar nada ni usar comparadores: dejar el dato anterior, escribir en `condiciones` de qué fecha es y decírselo al usuario.
4. Cambiar `comprobado` a la fecha de la revisión. Comprobar que el menú se abre, que está ordenado y que los enlaces funcionan.
5. Preparar una petición para que el usuario la acepte: no publicar directamente. Resumir en una tabla qué sube, qué baja, qué entra, qué sale, qué caduca pronto y qué no se pudo comprobar.

## Cálculo
- Mes a mes: interés = saldo remunerado × TIN / 12. Plazo de 1 a 120 meses.
- Cuenta: los intereses netos se suman al saldo en cada pago (mensual, trimestral o anual). Si el plazo acaba a mitad de periodo, se paga lo acumulado.
- Depósito: interés simple, sin reinversión. Cobro al vencimiento, mensual, trimestral o anual, solo si encaja con el plazo.
- Las ofertas de «Ofertas bancos» con fecha final cuentan los días que quedan desde hoy. Un depósito con un plazo menor que su duración se calcula en proporción, sin penalización, y se avisa.
- «Cómo se calcula» muestra cada tramo con su TIN y sus intereses brutos cuando el interés cambia o hay saldo máximo. La suma es siempre el total bruto.
- La retención se descuenta en cada pago. Es editable; 19 % por defecto (Navarra, artículo 73 del Reglamento del IRPF, vigente a 1 de enero de 2026). Revisarla cada año.
- m = meses entre pagos (en un depósito al vencimiento, el plazo). TAE = (1 + TIN × m / 12)^(12 / m) − 1. TIN = ((1 + TAE)^(m / 12) − 1) × 12 / m.
- Con promoción o saldo máximo se muestra la TAE media. Cuenta: (saldo final sin retención / capital)^(12 / meses) − 1. Depósito con varios cobros: tasa que iguala lo depositado y lo cobrado.
- Redondear solo al mostrar. Siempre: dinero + brutos − retención = total.
- Comparador: dos o tres ofertas con el mismo dinero, plazo y retención, ordenadas por ganancia neta. Avisar de los empates.

## Comprobar tras cada cambio (retención 19 %)
| Caso | Bruto | Retención | Neto | Final | TAE |
|---|---|---|---|---|---|
| Cuenta, 8.000 €, TIN 3 %, 12 meses, mensual | 242,69 | 46,11 | 196,58 | 8.196,58 | 3,04 % |
| Cuenta, 8.000 €, TAE 3 % (TIN 2,96 %), 12 meses, mensual | 239,38 | 45,48 | 193,90 | 8.193,90 | 3,00 % |
| Depósito, 8.000 €, TIN 3 %, 6 meses, al vencimiento | 120,00 | 22,80 | 97,20 | 8.097,20 | 3,02 % |
| Depósito, 8.000 €, TIN 3 %, 24 meses, al vencimiento | 480,00 | 91,20 | 388,80 | 8.388,80 | 2,96 % |
| Cuenta, 8.000 €, TIN 3 % 3 meses y 1 % después, 12 meses, mensual | 120,65 | 22,92 | 97,73 | 8.097,73 | media 1,51 % |
| Cuenta, 30.000 €, TIN 3 %, máximo 20.000 €, 12 meses, mensual | 600,00 | 114,00 | 486,00 | 30.486,00 | media 2,00 % |

- Campos vacíos, negativos, comas, puntos y valores extremos.
- Móvil a 320, 390 y 430 px, en claro y oscuro, sin textos cortados ni desplazamiento lateral.
