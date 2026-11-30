# ASI: el encabezado de página que quedó dentro de cuatro textos

Salió buscando las misiones y funciones de `CGSERV`, que es una de las tres áreas que no tienen.

## Qué estaba mal

Las seis áreas de la Agencia de Sistemas de Información citan la **Resolución 118-ASINF/24**.
Cuatro de esas entradas traían pegada, en medio del texto, la frase «Anexo II - Misiones y
Funciones»: es el **encabezado corrido** de la resolución, que se colaba donde la hoja cortaba.

| área | antes | después |
|---|---|---|
| `UAIASINF` | 2.840 | 2.808 |
| `DGISIS` | 868 | 836 |
| `DGTALINF` | 1.252 | 1.220 |
| `DGSEI` | 1.606 | 1.574 |

No era una truncación: el encabezado caía entre dos oraciones y el texto seguía bien de los dos
lados. Se sacó la frase y nada más —se verificó que cada texto arranque igual que antes y que
pierda exactamente los 32 caracteres del encabezado—.

Se midió el alcance antes de tocar: **cuatro entradas de 511**, todas de esta resolución. No hay
pies de GEDO (`IF-…`), números de página ni hojas de firmas en ninguna otra.

## De paso: a `DGAGA` le faltaba la fuente

Al cargarle las misiones y funciones del punto 2.1 del anexo del Decreto 410/26 quedó sin el campo
`fuente`, que tienen las otras 510 entradas. Ahora dice `Decreto 410/2026`. Las 511 entradas
tienen fuente.

## `CGSERV` sigue sin misiones y funciones

No se inventó nada. `CGSERV` «Coordinación General de Servicios» entró al repo en julio por una
guardada del editor viejo (`App: actualizar layout`), no por una importación de un acto, y su texto
no está en ninguna parte del repo. Sus cinco hermanas dentro de la ASI salen todas de la
**Resolución 118-ASINF/24**, así que ahí es donde hay que buscarlo —o en la resolución que la haya
creado después—.

El texto no se pudo traer: esta sesión corre en el entorno `Default`, que no tiene habilitado
`boletinoficial.buenosaires.gob.ar`, y no se puede mover al entorno `Organigrama-GCBA`, que sí lo
tiene, mientras está corriendo.

Quedan tres áreas sin misiones y funciones: `JG` (la raíz), `CGSERV` y `DGSUPERVISIO`.
