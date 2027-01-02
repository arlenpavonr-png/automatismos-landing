# Cotización exprés (prueba de 30 días: 5-ene a 4-feb-2027)

Aprobada por Arlen el 2-ene-2027. Objetivo: que la cotización salga el mismo
día en que el cliente escribe. Sin herramientas nuevas ni costo extra.

## Flujo

1. Cliente escribe al 300. Arlen reenvía al chat GERENTE GENERAL lo que mandó
   el cliente (foto, medidas, audio o texto), apenas pueda. La revisión
   nocturna del PC y el informe de las 7:10 son la red de seguridad, no el
   camino normal.
2. El GERENTE revisa si hay datos suficientes (lista de abajo).
   - **Faltan datos:** devuelve SOLO el mensaje con las preguntas para el
     cliente. Motor y precio quedan pendientes. Nunca se elige motor por la
     foto sola.
   - **Datos completos:** devuelve el borrador (formato de abajo).
3. Arlen revisa, lo pasa a ARPA Suite, genera el PDF y lo envía. Solo cuenta
   como "enviada" cuando el cliente la recibe.
4. Seguimiento de 2 y 7 días por el informe de las 7:10.

## Datos mínimos para cotizar

Se le piden al cliente solo los que falten, en un solo mensaje, máximo 3
preguntas:

- Tipo de puerta (corrediza, batiente, garaje, otra) y foto.
- Medidas aproximadas (ancho x alto) y material (para estimar el peso).
- Municipio o barrio.
- Si quiere solo el equipo (envío) o equipo con instalación.

Lo técnico (espacio lateral, riel, columnas y bisagras en batientes, espacio
superior y resortes en garaje, punto eléctrico, uso en hora pico) lo valida
Arlen con la foto o en la visita. No se vuelve interrogatorio al cliente.
Si hay duda de capacidad, se revisa el manual del modelo exacto (carpeta
"Manuales ARPA" en Drive).

## Formato del borrador para Arlen

```
CLIENTE: [nombre] · [municipio] · [solo equipo / con instalación]
PUERTA: [tipo] · [medidas] · [material / peso estimado]
DATOS QUE FALTAN O DUDAS: [ninguno / lista corta]

OPCIÓN RECOMENDADA: [marca y modelo] – $[precio]
OTRA OPCIÓN: [marca y modelo] – $[precio]
INSTALACIÓN: $[según tabla de CLAUDE.md]
SUGERIDO: fotoceldas / controles extra (no se agregan solos)

MENSAJE PARA EL CLIENTE (en su voz, de usted):
[texto corto listo para pegar; si lleva precio, termina con: "Puede pagar con tarjeta de crédito, a cuotas."]

PARA ARPA SUITE:
[líneas en el formato de la skill de cotización]
```

Reglas: Accessmatic primero si es compatible; PPA solo si Arlen lo pide; no
repuestos; en OBSERVACIONES de ARPA Suite va "Puede pagar con tarjeta de crédito, a cuotas."; sin IVA en el mensaje; precios solo de CLAUDE.md o de Arlen.

## Tablero (columnas al final)

- Hora primer mensaje · Hora cotización enviada.
- Estado: Esperando a Arlen / Esperando datos del cliente / Revisión técnica /
  Lista para cotizar / Enviada.
- Alerta: más de 24 h sin pasar a "Enviada" sale primero en el informe de las 7:10.

## Medición

Días 7 (12-ene), 14 (19-ene) y 30 (4-feb): horas promedio del primer mensaje
a la enviada, cuántas pasaron de 24 h y en qué estado se quedaron, y cierres.
La página no se cambia durante la prueba, para saber qué produjo la mejora.

## Reglas que salieron de la prueba con 10 escenarios (2-ene-2027)

- **Solo equipo (envío):** igual se piden foto y medidas antes de vender,
  aunque el cliente ya sepa el modelo (por el retracto de 5 días). Envío por
  Coordinadora, lo paga el cliente; 100 % por transferencia antes de
  despachar. Garantía: 2 años en el equipo; la mano de obra la responde quien
  instala.
- **Visita técnica:** solo en Medellín ($80.000, se descuenta si toma la
  instalación). Fuera de Medellín se cotiza con fotos y medidas; no prometer
  visita.
- **Descuentos y fechas de instalación:** nunca en el borrador; los decide
  Arlen.
- **PPA:** el borrador lo marca "decide Arlen" y ofrece la opción Accessmatic
  compatible.
- **Puertas muy pesadas o uso intensivo** (más de lo que aguantan los kits
  publicados): no se propone motor; pasa a "Revisión técnica" con Arlen.
- **Repuestos y motores instalados por otros:** no se venden ni se reparan;
  se ofrece el cambio por equipo completo.
