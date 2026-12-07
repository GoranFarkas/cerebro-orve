# Disponibilidad ORVE — resumen para el cerebro

**Verificado en el CRM en vivo:** lunes 7 de diciembre de 2026 — corrida del domingo 6 de diciembre 23:55 al lunes 7 de diciembre 00:41, hora de Mérida (UTC-6).

**Fuente:** https://crm.grupoorve.mx/projects — sesión de Igor Febles Magaña, solo lectura.
**Precios:** "Precio de Lista" tal como lo muestra el CRM, con "$". El CRM no etiqueta la moneda.
**Actualización:** diaria, cada medianoche (hora de Mérida). Este archivo se reescribe en cada corrida. El detalle lote por lote de los Disponibles está en `disponibilidad.json` (mismo repo).

## Totales
| Proyecto | Disponibles | Total de unidades |
|---|---:|---:|
| Ciudad Central Mérida (CCM) | 435 | 7,157 |
| Ciudad Central Progreso (CCP) | 525 | 5,335 |
| XO'OK | 14 | 205* |
| Ukana Mérida | 15** | — |
| Ukana Playa del Carmen | 3 | 41*** |
| Kenúa | 15 | 133*** |
| Tulum Ha | 4 | 20 |
| NUVA II | 0 | 26 |
| Rosenda | 15 | 16*** |
| **Total** | **1,026** | — |

- CCM por etapa:
  - Etapa 1: 20
  - Etapa 2: 9
  - Etapa 4: 20
  - Etapa 5: 8
  - Etapa 6 — Bugambilia: 21
  - Etapa 7 — Marsala: 33
  - Etapa 8 — Coral: 10
  - Etapa 9 — Ámbar: 61
  - Etapa 10 — Perla: 42
  - Etapa 11 — Aurora: 69
  - Etapa 12 — Ágata: 141
  - Etapa 1 – Habitacional (Par Uno Residencial, casas): 1
- Etapa 3: NO VERIFICADA.

## Cambios contra la última verificación

- **Gran total (tablas de stages):** 1,025 → **1,026 disponibles** (+1).
- **CCM:** 434 → **435** (+1).
  - **Ágata (Etapa 12):** 140 → **141 Disponibles**; Apartado 9 → **8**; Vendido 11. El lote **142 pasó de Apartado a Disponible** (133.0 m², $684,950.00) — identificado comparando la lista de Disponibles de hoy con la del 6 dic. Ahora 15 lotes a $678,300.00, 63 a $684,950.00, 28 a $716,142.00 y 2 a $723,163.00. El **Lote 112 sigue Reservado** (140.42 m², $723,163.00); quedan Disponibles a ese precio los lotes **114 y 113**. El **Lote 133 sigue Disponible en 217.27 m², $1,118,940.50**, igual que el 4, 5 y 6 dic. Los lotes **69 y 68 se verificaron hoy con sus valores reales** (69: 221.35 m², $1,139,952.50; 68: 205.54 m², $1,058,531.00) — esta vez el CRM no los devolvió aplanados. Los no disponibles quedan en 19: 8 Reservado (141, 135, 112, 70, 56, 55, 54, 53) y 11 Vendido (154, 145, 144, 143, 139, 134, 119, 80, 61, 57, 40).
  - Las demás etapas de CCM sin cambios en Disponibles ni en detalle.
  - Corrección de errata: el encabezado de la sección Etapa 6 — Bugambilia decía 20 Disponibles; son **21** (9+4+8). La tabla de resumen y el total de CCM ya decían 21; el total no cambia por esto.
- **CCP:** 525 sin cambio.
  - **San Bruno Privada 2:** sin cambio (298 Disponibles, 26 Reservados, misma lista que el 6 dic). Los lotes 115, 114 y 104 se verificaron hoy con sus valores reales (115: 200.66 m², $993,267.00; 114: 206.87 m², $1,024,006.50; 104: 211.62 m², $1,047,519.00) — esta vez el CRM no los devolvió aplanados. Los lotes 103 y 1 también se verificaron con los valores del documento (103: 215.98 m², $1,069,101.00; 1: 163.67 m², $810,166.50). No cotizar un lote individual de Privada 2 sin reconfirmarlo en el CRM ese día.
  - **San Bruno Privada 1:** sin cambio (7 lotes, mismo listado que en las corridas anteriores salvo la del 18 nov).
  - Las demás zonas de CCP sin cambios en Disponibles ni en detalle.
- **Splits de encabezado que cambiaron sin afectar Disponibles:** Ukana Mérida Torre 3 Segundo Nivel (0/1/20 → 0/0/21; Primer Nivel 0/0/20 y Planta Baja 0/0/21, total 22 en los tres). Los Disponibles siguen en 0.
- **Tarjetas de proyecto CCM y CCP:** se releyeron en esta corrida y coinciden con las sumas por stage (CCM 435 / 7,157; CCP 525 / 5,335).
- **Kenúa:** 15 Disponibles sin cambio. El depto **360** (Torre 5, Segundo Nivel) sigue en Modelo A, 57.3 m², $2,578,500.00 — decimoséptima corrida seguida con ese dato.
- **XO'OK, Ukana Mérida, Ukana Playa del Carmen, Tulum Ha, NUVA II y Rosenda:** sin cambio en Disponibles ni en detalle.
  - **Ukana Mérida, estacionamientos Torre 2 (venta):** los 9 cajones Disponibles (2002–2010) verificados de nuevo en la tabla del stage; el 2010 sigue mostrando $NaN y el 2001 Vendido también muestra $NaN. (La página de detalle no se abrió en esta corrida; se verificó por última vez el 6 dic.)
  - **Rosenda:** la tarjeta sigue en 22/37; las tablas verificadas suman 15 Disponibles de 16 unidades.
- **Etapa 3 (CCM):** sigue sin poderse verificar — 18ª corrida consecutiva con ERROR 500 en /projects/1/phases/3/stages (reintentado 3 veces en esta corrida, 7 dic); la lista de etapas ya ni muestra la Etapa 3 (salta de Etapa 2 a Etapa 4); la página /projects/1/phases/4/stages ("Privadas de Etapa 3") carga pero su tabla está vacía, aunque el plano muestra Celeste, Cielo, Boreal y Aqua.
- **Nota sobre esta corrida:** la sesión del CRM había expirado; se inició sesión con la cuenta guardada de Igor (igor.febles@gmail.com). La verificación fue del domingo 6 dic 23:55 al lunes 7 dic 00:41 (hora de Mérida). Los valores de este documento son los verificados en vivo en esta corrida.



## Advertencias — leer antes de cotizar

- **Etapa 3 (CCM) NO VERIFICADA:** 18ª corrida consecutiva con ERROR 500 en /projects/1/phases/3/stages. No citar ningún lote de Etapa 3.
- **San Bruno Privada 2 (CCP):** los valores individuales cambian entre corridas. No cotizar un lote individual sin reconfirmarlo en el CRM ese día.
- **Ágata y Aurora:** los estatus y precios de lotes individuales cambian entre corridas. Reconfirmar el día de cotizar.
- **Ukana Mérida, estacionamientos Torre 2:** el cajón 2010 muestra literalmente "$NaN" y el 2001 (Vendido) también. No es un precio real. Confirmar con Lino antes de cotizar un estacionamiento.
- **Los conteos del encabezado del CRM casi nunca suman el total.** Las cifras de este resumen son por stage/tabla (verificadas), no las tarjetas de proyecto (que a menudo duplican).
- **Foto instantánea:** cambios posteriores en el CRM no están reflejados. Antes de publicar o cotizar, reconfirmar precio y disponibilidad ese día en el CRM.
