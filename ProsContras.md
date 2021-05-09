## Pros Cypress

| Pro| Detalle|
| ------ | -------------------- |
| 1| Cypress es una herramienta que ya tiene un build in para manejo del DOM y permite hacer pruebas fáciles en una UI |
| 2| Con Cypress se cuenta con herramientas para registro de pruebas, screenshots y videos que permiten efectuar una mejor revisión de casos |
| 3| La herramienta cuenta con muchos buenos ejemplos en su pagina para el uso de ellos|
| 4| La documentacion menciona muchos tipos de posibles integracion para sistemas de CI/CD |
| 5| Es una herramienta que se encuentra en uso en companias de gran renombre y donde las usan constantemente para sus deployments a produccion|


## Contras Cypress

| Contra| Detalle|
| ------ | -------------------- |
| 1| En cypress no sé maneja bien el redireccionamiento, causando sobre ajustes en el desarrollo de las pruebas|
| 2| La búsqueda de elementos con identificadores CSS que dependen del despliegue de la interfaz, aunque es una ventaja, en momentos en que realizan pruebas locales, dichos elementos pueden cambiar de identificador por nuevos elementos agregados durante la misma pruebas o en ejecuciones previas, haciendo que los objetivos sean imprecisos en pruebas subsecuentes y arrojen fallos no previstos en el desarrollo de la prueba.|
| 3| Por su tipología (caja negra), depende en gran medida de una exploración previa manual que brinde indicaciones del recorrido a seguir, así como de elementos disponibles y características propias, lo que convierte un trabajo automatizado rápido en uno no tan rápido cuando se desconoce completamente el objetivo a probar |
| 4| Su curva de aprendizaje relativamente baja no deja de ser una situación a destacar en contra en situaciones como el presente curso en donde el muy corto tiempo para explorarla, entenderla, configurarla y desplegarla no juega para nada a favor |
| 5| Hay funciones como scrollTo(), con serios inconvenientes enumerados por la comunidad e identificadas en este curso durante pruebas previas (y que corresponden a desactualizaciones de Cypress), hacen que a pesar de contar con un buen diseño y desarrollo de escenarios, arrojen fallos en ejecución.
| 3| La ejecucion de pruebas E2E vs sistemas que no estan en un ambiente estable (en este caso GHOST, por estar en un servidor local) no es recomendable ya que se tiene como finalidad probar la integracion con otros sistemas o servicios |
| 3| La ejecucion de pruebas E2E vs sistemas que no estan en un ambiente estable (en este caso GHOST, por estar en un servidor local) no es recomendable ya que se tiene como finalidad probar la integracion con otros sistemas o servicios |


## Contras KRAKEN

| Contras| Detalle|
| ------ | -------------------- |
| 1| En KRAKEN no sé maneja bien el tiempo de interaccion con los objectos del sistema bajo pruebas y la ejecucion es demasiado lenta|
| 2| La documentacion y ejemplos en el sitio web de la herramienta son raquiticamente inutiles e imposible de entender para la ejecucion de pruebas en un proyecto de la vida real. |
| 3| La ejecucion de pruebas E2E vs sistemas que no estan en un ambiente estable (en este caso GHOST, por estar en un servidor local) no es recomendable ya que se tiene como finalidad probar la integracion con otros sistemas o servicios |
| 4| Los ejemplos descritos no ayudan a la manipulacion de mas pruebas o acciones en el sistema bajo pruebas|
| 5| Los feature files no son nada entendibles para el uso de estos con los stakeholder del proyecto, como los son bussiness analyst y product owners|
| 6| Una herramienta que no cuenta con la suficiente documentacion para solo instalar y hacer uso de ella, seria imposible entender como se puede usar esta como parte de un ambiente Continous Integration para hacer Continous Testing |
