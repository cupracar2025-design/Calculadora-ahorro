# Calculadora de depósitos y cuentas remuneradas

Objetivo: que cualquiera entienda en 10 segundos cuánto tendrá con un depósito a plazo fijo o una cuenta remunerada.

## Normas
- Todo en español y pensado para el móvil: clara, letra grande, botones fáciles de pulsar (mínimo 48 px) y resultado visible sin buscarlo.
- Todo en `index.html`, sin librerías ni conexiones externas. Aparte solo va `apple-touch-icon.png`, el icono para la pantalla de inicio del iPhone (cuadrado, sin esquinas redondeadas ni transparencia).
- Datos: depósito o cuenta remunerada, dinero depositado, interés anual (TIN o TAE, a elegir) y plazo en meses (mínimo 1, máximo 120). Sin aportaciones mensuales.
- Todo empieza vacío, con el resultado a 0,00 €.
- Resultado: total al vencimiento, dinero depositado, intereses ganados, TIN, TAE y gráfico de intereses por meses.
- Depósito: interés simple, cobrado al final del plazo: dinero × TIN × meses / 12.
- Cuenta remunerada: interés compuesto mensual: dinero × (1 + TIN / 12)^meses.
- Redondear al céntimo solo el resultado.
- TAE sin comisiones. Depósito: (1 + TIN × meses / 12)^(12 / meses) − 1. Cuenta: (1 + TIN / 12)^12 − 1.
- Retención de Hacienda en Navarra: 19 % de los intereses (artículo 73 del Reglamento del IRPF de Navarra, texto vigente a 1 de enero de 2026). Revisarla cada año. En el depósito se descuenta al final; en la cuenta, cada mes.
- No guardar datos. No inventar rentabilidades.
- Mantener visible el aviso: la cifra grande no incluye impuestos, comisiones ni inflación.

## Comprobar tras cada cambio
- Depósito, 10.000 €, 3 % y 12 meses: **10.300,00 €** (intereses 300,00 €). Con 6 meses: **10.150,00 €**.
- Depósito, 10.000 €, TIN 3 % y 3 meses: 10.075,00 € y TAE 3,03 %. Con TAE 3 % y 6 meses: 10.148,89 € y TIN 2,98 %. A 12 meses, TIN y TAE coinciden.
- Cuenta, 10.000 €, TIN 3 % y 12 meses: **10.304,16 €** y TAE 3,04 %. Con TAE 3 %: 10.300,00 € y TIN 2,96 %.
- Tras retención, 10.000 €, TIN 3 % y 12 meses: **10.243,00 €** en depósito y **10.245,72 €** en cuenta.
- 10.000 €, 0 % y 12 meses: **10.000,00 €**, con 0,00 € de intereses.
- Campos vacíos, comas, puntos y valores extremos.
- Pantalla de móvil a 320 y 390 px, sin desplazamiento lateral.
