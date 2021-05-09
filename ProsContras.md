## Pros

| Pro| Detalle|
| ------ | -------------------- |
| 1| Cypress es una herramienta que ya tiene un build in para manejo del DOM y permite hacer pruebas fáciles en una UI |
| 2| Con Cypress se cuenta con herramientas para registro de pruebas, screenshots y videos que permiten efectuar una mejor revisión de casos |
| 3| |
| 4| |


## Contras

| Contra| Detalle|
| ------ | -------------------- |
| 1| En cypress no sé maneja bien el redireccionamiento, causando sobre ajustes en el desarrollo de las pruebas|
| 2| La búsqueda de elementos con identificadores CSS que dependen del despliegue de la interfaz, aunque es una ventaja, en momentos en que realizan pruebas locales, dichos elementos pueden cambiar de identificador por nuevos elementos agregados durante la misma pruebas o en ejecuciones previas, haciendo que los objetivos sean imprecisos en pruebas subsecuentes y arrojen fallos no previstos en el desarrollo de la prueba.|
| 3| Por su tipología (caja negra), depende en gran medida de una exploración previa manual que brinde indicaciones del recorrido a seguir, así como de elementos disponibles y características propias, lo que convierte un trabajo automatizado rápido en uno no tan rápido cuando se desconoce completamente el objetivo a probar |
| 4| Su curva de aprendizaje relativamente baja no deja de ser una situación a destacar en contra en situaciones como el presente curso en donde el muy corto tiempo para explorarla, entenderla, configurarla y desplegarla no juega para nada a favor |
| 5| Hay funciones como scrollTo(), con serios inconvenientes enumerados por la comunidad e identificadas en este curso durante pruebas previas (y que corresponden a desactualizaciones de Cypress), hacen que a pesar de contar con un buen diseño y desarrollo de escenarios, arrojen fallos en ejecución.
