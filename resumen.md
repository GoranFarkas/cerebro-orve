# Disponibilidad ORVE — resumen para el cerebro

**Verificado en el CRM en vivo:** viernes 4 de diciembre de 2026 — corrida del jueves 3 de diciembre 23:55 al viernes 4 de diciembre 00:57, hora de Mérida (UTC-6).

**Fuente:** https://crm.grupoorve.mx/projects — sesión de Igor Febles Magaña, solo lectura.
**Precios:** "Precio de Lista" tal como lo muestra el CRM, con "$". El CRM no etiqueta la moneda.
**Actualización:** diaria, cada medianoche (hora de Mérida). Este archivo se reescribe en cada corrida. El detalle lote por lote de los Disponibles está en `disponibilidad.json` (mismo repo).

## Totales
| Proyecto | Disponibles | Total de unidades |
|---|---:|---:|
| Ciudad Central Mérida (CCM) | 437 | 7,157 |
| Ciudad Central Progreso (CCP) | 529 | 5,335 |
| XO'OK | 14 | 205* |
| Ukana Mérida | 15** | — |
| Ukana Playa del Carmen | 3 | 41*** |
| Kenúa | 15 | 133*** |
| Tulum Ha | 4 | 20 |
| NUVA II | 0 | 26 |
| Rosenda | 15 | 16*** |
| **Total** | **1,032** | — |

- CCM por etapa:
  - Etapa 1: 20
  - Etapa 2: 9
  - Etapa 4: 20
  - Etapa 5: 8
  - Etapa 6 — Bugambilia: 20
  - Etapa 7 — Marsala: 33
  - Etapa 8 — Coral: 10
  - Etapa 9 — Ámbar: 61
  - Etapa 10 — Perla: 42
  - Etapa 11 — Aurora: 69
  - Etapa 12 — Ágata: 143
  - Etapa 1 – Habitacional (Par Uno Residencial, casas): 2
- Etapa 3: NO VERIFICADA.
- Ágata: Lote 112 sigue Disponible: 140.42 m², $723,163. Lotes 113, 114 son idénticos a 112 (140.42 m², $723,163, Disponibles).

## Cambios contra la última verificación

- **Gran total (tablas de stages):** 1,035 → **1,032 disponibles** (−3).
- **CCM:** 438 → **437** (−1).
  - **Ágata (Etapa 12):** 144 → **143 Disponibles**; Apartado 5 → **6**; Vendido 11. El lote **122** pasó de Disponible a Apartado. El lote **133 cambió de datos en el CRM entre corridas**: el 3 dic mostraba 133.0 m² (19.0 × 7.0), $678,300.00; hoy muestra 217.27 m² (19.0 × 13.67), $1,118,940.50 — los mismos datos del 2 dic; no cotizarlo sin reconfirmarlo. Ahora 15 lotes a $678,300.00, 64 a $684,950.00, 28 a $716,142.00 y 3 a $723,163.00, más el 133 aparte. El **Lote 112 sigue Disponible a $723,163, 140.42 m²**. Los no disponibles quedan en 17: 6 Reservado (142, 141, 122, 70, 56, 55) y 11 Vendido (154, 145, 144, 143, 139, 134, 119, 80, 61, 57, 40).
  - **Tarjeta Etapa 1:** total 1,011 → **994**; las tarjetas de fase de CCM ahora suman 437 / 7,157; la tarjeta del proyecto muestra 438 / 10,796.
  - Las demás etapas de CCM sin cambios en Disponibles ni en detalle.
- **CCP:** 531 → **529** (−2).
  - **San Bruno Privada 2:** Disponibles 303 → **302**; Apartado 21 → **22**; Vendido 16. El lote **132** pasó de Disponible a Reservado (confirmado en la tabla sin filtro y en la re-verificación puntual 01:29–01:35). El lote **124** sigue Disponible (133.0 m², $632,282.00) y el **137** sigue Reservado. La primera pasada de esta corrida leyó mal la página 2 (aplanó ~33 lotes a 133.0 m² / $632,282.00, dio valores equivocados para 216, 214 y 209, duplicó el 172 como Disponible y Reservado, y leyó medidas con frente 24.0); la re-verificación puntual confirmó lote por lote que los valores individuales son los mismos del 3 dic y que el 172 solo es Reservado. El resumen de esa misma re-verificación para la página 1 (lote 340 en 201.28 m², $996,336.00) y la página 3 (lotes 26 y 25 a $658,350.00) contradice la primera pasada, el documento del 3 dic y su propia afirmación de que las páginas 1 y 4 se releyeron idénticas — esos valores NO se adoptaron; ver caveats. No cotizar un lote individual de Privada 2 sin reconfirmarlo en el CRM ese día.
  - **Santa Clara Privada 02:** Disponibles 43 → **42**; Apartado 2 → **3**. El lote **165** (230.23 m², $1,139,638.50) pasó de Disponible a Apartado.
  - **Sisal Privada 1:** ahora se lee el split del encabezado 0/2/175, total 177 (antes solo el total).
  - Las demás zonas de CCP sin cambios en Disponibles ni en detalle.
- **Kenúa:** 15 Disponibles sin cambio. El depto **360** (Torre 5, Segundo Nivel) sigue en Modelo A, 57.3 m², $2,578,500.00 — decimocuarta corrida seguida con ese dato.
- **XO'OK, Ukana Mérida, Ukana Playa del Carmen, Tulum Ha, NUVA II y Rosenda:** sin cambio en Disponibles ni en detalle.
  - **Ukana Mérida, estacionamientos Torre 2 (venta):** los 9 cajones Disponibles (2002–2010) verificados de nuevo; el 2010 sigue mostrando $NaN y el 2001 Vendido también muestra $NaN.
  - **Rosenda:** la tarjeta sigue en 22/37; las tablas verificadas suman 15 Disponibles de 16 unidades.
- **Etapa 3 (CCM):** sigue sin poderse verificar — 15ª corrida consecutiva con ERROR 500 en /projects/1/phases/3/stages (re-testeado 4 dic); la lista de etapas ya ni muestra la Etapa 3 (salta de Etapa 2 a Etapa 4); la página /projects/1/phases/4/stages ("Privadas de Etapa 3") carga pero su tabla está vacía, aunque el plano muestra Celeste, Cielo, Boreal y Aqua.
- **Nota sobre esta corrida:** la verificación fue del jueves 3 dic 23:55 al viernes 4 dic 00:57 (hora de Mérida); la re-verificación puntual de San Bruno Privada 2 fue 01:29–01:35. Los valores de este documento son los verificados en vivo en esta corrida.



## Advertencias — leer antes de cotizar

- **Etapa 3 (CCM) NO VERIFICADA:** 15ª corrida consecutiva con ERROR 500 en /projects/1/phases/3/stages. No citar ningún lote de Etapa 3.
- **San Bruno Privada 2 (CCP):** los valores individuales cambian entre corridas. No cotizar un lote individual sin reconfirmarlo en el CRM ese día.
- **Ágata y Aurora:** los estatus y precios de lotes individuales cambian entre corridas. Reconfirmar el día de cotizar.
- **Ukana Mérida, estacionamientos Torre 2:** el cajón 2010 muestra literalmente "$NaN" y el 2001 (Vendido) también. No es un precio real. Confirmar con Lino antes de cotizar un estacionamiento.
- **Los conteos del encabezado del CRM casi nunca suman el total.** Las cifras de este resumen son por stage/tabla (verificadas), no las tarjetas de proyecto (que a menudo duplican).
- **Foto instantánea:** cambios posteriores en el CRM no están reflejados. Antes de publicar o cotizar, reconfirmar precio y disponibilidad ese día en el CRM.
