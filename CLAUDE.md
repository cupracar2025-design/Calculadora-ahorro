# Calculadora de depósitos bancarios

Objetivo: que cualquiera entienda en 10 segundos cuánto recibirá al acabar un depósito a plazo fijo.

## Normas
- Todo en español y pensado para el móvil: clara, letra grande, botones fáciles de pulsar (mínimo 48 px) y resultado visible sin buscarlo.
- Un solo archivo, `index.html`, sin librerías ni conexiones externas.
- Datos: dinero depositado, interés anual (TIN) y plazo en meses. Sin aportaciones mensuales.
- Todo empieza vacío, con el resultado a 0,00 €.
- Resultado: total al vencimiento, dinero depositado, intereses ganados y gráfico de intereses por meses.
- Cálculo: interés simple, cobrado al final del plazo: dinero × TIN × meses / 12. Redondear al céntimo solo el resultado.
- No guardar datos. No inventar rentabilidades.
- Mantener visible el aviso: no incluye impuestos, comisiones ni inflación.

## Comprobar tras cada cambio
- 10.000 €, 3 % y 12 meses: **10.300,00 €** (intereses 300,00 €). Con 6 meses: **10.150,00 €**.
- 10.000 €, 0 % y 12 meses: **10.000,00 €**, con 0,00 € de intereses.
- Campos vacíos, comas, puntos y valores extremos.
- Pantalla de móvil a 320 y 390 px, sin desplazamiento lateral.
