# Calculadora de depósitos bancarios

Objetivo: que cualquiera entienda en 10 segundos cuánto recibirá al acabar un depósito a plazo fijo.

## Normas
- Todo en español y pensado para el móvil: clara, letra grande, botones fáciles de pulsar (mínimo 48 px) y resultado visible sin buscarlo.
- Todo en `index.html`, sin librerías ni conexiones externas. Aparte solo va `apple-touch-icon.png`, el icono para la pantalla de inicio del iPhone (cuadrado, sin esquinas redondeadas ni transparencia).
- Datos: dinero depositado, interés anual (TIN o TAE, a elegir) y plazo en meses. Sin aportaciones mensuales.
- Todo empieza vacío, con el resultado a 0,00 €.
- Resultado: total al vencimiento, dinero depositado, intereses ganados, TIN, TAE y gráfico de intereses por meses.
- Cálculo: interés simple, cobrado al final del plazo: dinero × TIN × meses / 12. Redondear al céntimo solo el resultado.
- Equivalencia, sin comisiones y con cobro al final: TAE = (1 + TIN × meses / 12)^(12 / meses) − 1.
- No guardar datos. No inventar rentabilidades.
- Mantener visible el aviso: no incluye impuestos, comisiones ni inflación.

## Comprobar tras cada cambio
- 10.000 €, 3 % y 12 meses: **10.300,00 €** (intereses 300,00 €). Con 6 meses: **10.150,00 €**.
- 10.000 €, TIN 3 % y 3 meses: 10.075,00 € y TAE 3,03 %. Con TAE 3 % y 6 meses: 10.148,89 € y TIN 2,98 %. A 12 meses, TIN y TAE coinciden.
- 10.000 €, 0 % y 12 meses: **10.000,00 €**, con 0,00 € de intereses.
- Campos vacíos, comas, puntos y valores extremos.
- Pantalla de móvil a 320 y 390 px, sin desplazamiento lateral.
